# 📜 CHEAT SHEET : Code Review TypeScript
## 💡 Focus FinTech, Performance & NestJS (Spécial Interview Swile)

---

## 🛡️ 1. Sécurité & Spécificités FinTech

### 💉 Injections SQL
* **À repérer :** Concaténation ou interpolation directe de variables dans des requêtes SQL brutes (via des backticks \`...\` et `${variable}`).
* **Le Risque :** Un attaquant modifie la structure de la requête et exfiltre ou détruit des données.
* **La Correction :** Exiger des **requêtes paramétrées** (`$1`, `$2` ou `?` selon le dialecte SQL) ou utiliser l'API sécurisée d'un QueryBuilder/Repository.

### 🔄 Idempotence (Flux Kafka & Webhooks)
* **À repérer :** Une fonction qui consomme un événement (`order.created`, webhook Stripe) et applique un traitement critique (débit, crédit, inventaire) sans vérifier si l'ID de l'événement a déjà été traité.
* **Le Risque :** Les systèmes de messages distribuent souvent les événements "au moins une fois" (*At-least-once*). En cas de retry réseau, l'action est exécutée deux fois (ex: double débit).
* **La Correction :** Implémenter une table d'idempotence (`processed_events`) avec une contrainte d'unicité sur l'ID de l'événement pour court-circuiter les doublons.

### 💸 Précision Numérique (Le drame du Float)
* **À repérer :** Des opérations arithmétiques sur des montants financiers utilisant les opérateurs de base (`+`, `-`, `*`) sur des types `number` décimaux.
* **Le Risque :** En JavaScript/TypeScript, tous les `number` sont des flottants 64-bit (IEEE 754). Ils génèrent des erreurs d'arrondi natives (ex: `0.1 + 0.2 // = 0.30000000000000004`).
* **La Correction :** Travailler exclusivement en **centimes** (entiers) ou utiliser des bibliothèques de précision mathématique comme `dinero.js` ou `big.js`.

### 🕵️‍♂️ Données Personnelles (PII) dans les Logs
* **À repérer :** Des adresses e-mail, numéros de carte, ou mots de passe passés directement dans des `console.log` ou des services de logging.
* **Le Risque :** Fuite de données sensibles dans les outils de monitoring (Datadog, Kibana), non-conformité RGPD.
* **La Correction :** Nettoyer le payload ou utiliser uniquement l'ID technique (ex: `userId`) pour le traçage.

---

## ⚡ 2. Asynchronisme & Performance (Node.js Event Loop)

### 🐌 Await Séquentiel dans les Boucles (N+1 Queries)
* **À repérer :** Une boucle (`for...of`, `for`) qui contient un `await` effectuant un appel asynchrone (I/O, DB, API) à chaque itération.
* **Le Risque :** Les opérations s'exécutent l'une après l'autre, bloquant le traitement global et multipliant les allers-retours avec la base de données (goulot d'étranglement).
* **La Correction :** Exécuter une mise à jour ou une requête groupée (Batch Update/Insert), ou paralléliser de manière contrôlée avec un gestionnaire de concurrence (ex: `p-limit`).

### 💥 Effondrement Global via `Promise.all`
* **À repérer :** Un `await Promise.all(promises)` utilisé pour traiter en parallèle un lot d'opérations critiques indépendantes.
* **Le Risque :** `Promise.all` applique une stratégie de "fail-fast". Si une seule promesse échoue, toute la chaîne s'effondre immédiatement. Les autres opérations déjà lancées continuent en tâche de fond mais leurs résultats ou erreurs deviennent impossibles à intercepter proprement.
* **La Correction :** Utiliser `Promise.allSettled()` pour obtenir le statut individuel de chaque promesse (succès ou échec) et traiter le lot de manière résiliente.

### 🔒 Absence de Verrouillage Distribué (Cron & Multi-instances)
* **À repérer :** Un décorateur `@Cron()` ou un scheduler configuré directement dans le code de l'application sans logique externe.
* **Le Risque :** Dans un environnement cloud (Kubernetes), l'application tourne sur plusieurs instances (pods). Au déclenchement du Cron, tous les pods lancent le job en même temps, provoquant des doublons massifs (ex: double génération de factures).
* **La Correction :** Mettre en place un verrou distribué (via Redis `SET NX` ou un mécanisme d'advisory lock au niveau de la DB) pour s'assurer qu'un seul pod exécute le traitement.

---

## 🛡️ 3. Robustesse TypeScript & NestJS

### 🎭 Le fléau de `any` et des Casts abusifs (`as Type`)
* **À repérer :** L'utilisation du type `any` ou le forçage de type avec le mot-clé `as`.
* **Le Risque :** Masquage des erreurs à la compilation. `as` dit simplement au compilateur de se taire, mais ne convertit rien à l'exécution. Si les données réelles diffèrent, l'application plante silencieusement.
* **La Correction :** Typer strictement avec des interfaces ou utiliser `unknown` combiné avec des utilitaires de parsing/validation (ex: `Zod`, fonctions de conversion natives).

### 📥 Absence de validation aux frontières (DTO)
* **À repérer :** Une classe Data Transfer Object (DTO) utilisée dans les paramètres d'un contrôleur (`@Body() dto: MyDto`) sans aucun décorateur de propriété.
* **Le Risque :** TypeScript disparaît à la compilation. Sans validation à l'exécution, un utilisateur peut envoyer un payload malformé ou malveillant (ex: `quantity: -500` pour truquer un inventaire).
* **La Correction :** Utiliser les décorateurs de la librairie `class-validator` (ex: `@IsInt()`, `@Min(1)`, `@IsString()`) pour rejeter automatiquement les requêtes invalides à l'entrée.

### 🦕 Mutation d'objets par référence (Piège de la Date)
* **À repérer :** Des modifications directes sur des objets partagés ou natifs comme l'objet `Date` (ex: `myDate.setDate(...)` ou `Object.assign()`).
* **Le Risque :** En JS/TS, les objets et les dates sont passés par référence. Modifier une date à l'intérieur d'une boucle modifie la variable d'origine pour toutes les itérations futures (effet de bord catastrophique).
* **La Correction :** Favoriser l'immuabilité en instanciant un nouvel objet à chaque modification (ex: `const nextDate = new Date(currentDate)`).

---

## 🧠 4. La Check-list Mentale du Reviewer Senior

| Étape de l'analyse | Point de contrôle clé | Ce qu'il faut chercher à l'écran |
| :--- | :--- | :--- |
| **1. Flux Financiers** | **Intégrité & Concurrence** | Une lecture suivie d'une écriture en DB sans transaction ni verrou pessimiste (`FOR UPDATE`). |
| **2. Robustesse** | **Gestion des pannes** | Un bloc asynchrone sans `try/catch` qui peut faire crasher le worker ou perdre un offset Kafka. |
| **3. Standards NestJS** | **Observabilité** | L'utilisation de `console.log()` à remplacer impérativement par le service `Logger` injecté. |
| **4. Alignement PR** | **Tests Automatisés** | L'absence de fichiers `.spec.ts` associés aux modifications de logique métier. |