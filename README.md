# Bonjour, je suis Victor 👋

**Développeur fullstack en reconversion, orientation DevOps**

- 🎯 Je recherche une **alternance de 12 mois**, démarrage en **janvier, février, avril ou mai 2027**
- 📍 Lyon, **full remote** ou mobilité France entière
- 🎹 Ancien pianiste concertiste international

---

## Mon parcours

Pendant quinze ans, j'ai été pianiste concertiste : plus de 500 concerts en France et à l'international, cinq albums, plusieurs distinctions internationales.

Ce métier m'a appris trois choses qui servent tous les jours en développement : travailler seul pendant des mois sur un objectif lointain, livrer à la date prévue quoi qu'il arrive, et rester lucide sous pression.

Je me forme aujourd'hui chez **Ada Tech School** (Lyon) et je prépare le titre **Concepteur développeur d'applications, RNCP niveau 6 (Bac+3/4)**, à valider en alternance, démarrage en janvier, février, avril ou mai 2027.

---

## Ce sur quoi je travaille en ce moment

Quatre chantiers en parallèle, chacun sur un axe différent.

**Concevoir** : [financepilot](https://github.com/victormetral/financepilot), mon projet du titre RNCP. Refonte complète en repartant du besoin : utilisateurs interrogés, 38 user stories priorisées, modèle de données en trois niveaux, architecture décidée et écrite avant le code.

**Exploiter** : [orchestra](https://github.com/victormetral/orchestra), ma plateforme de production personnelle, plus la spé DevOps / Opérations et Sécurité. Un VPS Debian que j'administre et que j'ai durci, conteneurs, reverse proxy, supervision, et le passage à l'infrastructure as code en cours. Une demi-heure par jour, une pull request par séance.

**Élargir** : [Conservatoire polyglotte](https://github.com/victormetral/polyglotte), où j'apprends TypeScript, PHP, Java et Python en parallèle, notion par notion, pour raisonner en concepts plutôt qu'en syntaxe.

**Automatiser** : [ai-support-agent](https://github.com/victormetral/ai-support-agent) et mes chaînes [n8n](https://github.com/victormetral/n8n-ai-lead-intake), où je construis des agents qui décident selon des règles écrites et rendent la main à un humain quand il le faut.

---

## Mes projets

<details>
<summary>🧭 [financepilot](https://github.com/victormetral/financepilot) : projet du titre RNCP 6</summary>

<br>

`TypeScript` · `NestJS` · `PostgreSQL` · `Prisma` · `Angular`

Application de finances personnelles : voir tous ses comptes au même endroit, **sans connecter sa banque**. Les données entrent par saisie manuelle ou import de relevés PDF lus dans le navigateur.

Ce dépôt documente la démarche autant que le code : 38 user stories estimées et priorisées, modèle de données conçu avant les tables, et un [ADR](https://github.com/victormetral/financepilot/blob/main/docs/adr/0001-architecture-de-base.md) qui compare quatre architectures avant d'en retenir une, client-serveur avec un back en couches, avec les conséquences assumées.

La sécurité y est traitée comme un référentiel, pas comme une intention. L'OWASP ASVS 5.0 passé une par une sur ses 232 exigences : vingt faites, cent dix-sept décidées, le reste placé dans le plan, six écartées avec leur justification écrite, et le numéro d'exigence cité dans la décision d'architecture qui lui correspond. Dans le code, Argon2id, un jeton opaque révocable côté serveur plutôt qu'un JWT, la vérification des mots de passe compromis, un délai croissant après cinq échecs, et un 404 plutôt qu'un 403 sur la donnée d'autrui. Dans la chaîne de livraison, CodeQL, des images scannées par Trivy et publiées signées avec leur SBOM, gitleaks en pre-commit et des commits signés.

> Conception terminée, socle technique et chaîne de livraison en place, premières fonctionnalités en cours. Le code qui tourne est dans v0 ci-dessous.

</details>

<details>
<summary>🏦 [financepilot-v0](https://github.com/victormetral/financepilot-v0) : la première version, fonctionnelle</summary>

<br>

`React` · `Node.js` · `Express` · `PostgreSQL` · `Docker`

Comptes, transactions, budgets, objectifs d'épargne et transactions récurrentes. Génération idempotente des échéances, sans tâche planifiée. **59 tests unitaires et 5 scripts d'intégration** exécutés à chaque envoi de code.

Sécurité applicative : cookie `httpOnly`, helmet, CORS restreint, limitation de requêtes, requêtes paramétrées.

</details>

<details>
<summary>🎼 [orchestra](https://github.com/victormetral/orchestra) : plateforme de production personnelle</summary>

<br>

`Debian` · `Docker` · `Docker Compose` · `Nginx` · `Ansible` · `Uptime Kuma` · `Linux`

Mes autres projets montrent que je sais **construire** des applications. Celui-ci montre que je sais les **faire tourner** : déployer, superviser, sécuriser, et réparer quand ça casse.

Un VPS Debian 13 en service, que j'administre et que j'ai durci : clés SSH seules, pare-feu, mises à jour et redémarrage automatiques, domaine et DNS en propre, et un runbook qui permet de reconstruire le serveur sans aide. Les gestes de ce runbook passent en Ansible sur un labo Debian, pour que l'installation du serveur devienne du code.

Trajectoire en sept phases, du local au cloud. Chaque choix structurant est consigné dans un ADR, chaque séance donne une branche et une pull request.

</details>

<details>
<summary>🤖 [ai-support-agent](https://github.com/victormetral/ai-support-agent) : un agent qui décide avant de rédiger</summary>

<br>

`Python` · `FastAPI` · `API Claude` · `Docker`

Un agent de support client pour une boutique en ligne : il trie le message, décide quoi en faire, et rédige à partir des seules règles du marchand. Politique de décision écrite règle par règle, refus, escalade ou validation humaine, défenses contre l'injection de consignes, et interdiction d'écrire un chiffre qui ne vient pas d'une source citée. Lecture seule sur l'API de commandes, avec vérification que l'expéditeur est bien le client. Six ADR, tests pytest, intégration continue.

Côté chaînes : [n8n-ai-lead-intake](https://github.com/victormetral/n8n-ai-lead-intake), entrée de prospects qualifiée en JSON strict, fiche CRM créée, approbation dans Slack avant tout envoi, relance automatique. Et [n8n-health-check](https://github.com/victormetral/n8n-health-check), une revue de sécurité et de sauvegarde pour un n8n auto-hébergé.

</details>

<details>
<summary>🏺 [PotterPilot](https://github.com/yocswar/lovelace-ceramique) : suivi de production en équipe</summary>

<br>

`PHP 8` · `PostgreSQL` · `React` · `Docker`

Application de suivi de production pour ateliers de céramique, projet d'équipe à six. J'y ai construit le backend en MVC : classes de modèle, de vue et de contrôleur sous namespaces, PDO injecté par constructeur, transactions pour qu'une commande ne reste jamais à moitié créée en base. J'ai écrit les routes de l'API et le front React qui les consomme.

**Mon rôle : la base de données et le tableau de suivi.** Le modèle relationnel et ses contraintes, les neuf étapes de l'atelier, un jeu de 30 commandes. La page d'accueil en Kanban, le passage d'une pièce à l'étape suivante, la recréation d'une pièce perdue. Puis les tests unitaires du back, et les tests du front sur la connexion, la création de commande et l'ajout de pièce.

[Mes 7 pull requests sur le dépôt](https://github.com/yocswar/lovelace-ceramique/pulls?q=is%3Apr+author%3Avictormetral)

</details>

<details>
<summary>🐳 [defi-dockerfile](https://github.com/victormetral/defi-dockerfile) : conteneurisation et sécurité</summary>

<br>

`Docker` · `Node.js`

Conteneuriser une application sans la connaître à l'avance. Le [rapport](https://github.com/victormetral/defi-dockerfile/blob/main/RAPPORT.md) détaille l'enquête préalable, version du runtime, fichiers réellement nécessaires, dépendances d'exécution, puis chaque choix et les alternatives écartées.

Résultat : image sans dépendance inutile, aucun secret embarqué, application lancée avec un utilisateur non privilégié.

Voir aussi [defi-livraison-securisee](https://github.com/victormetral/defi-livraison-securisee) : secrets sortis du code, audit de dépendances bloquant en CI, image analysée par Trivy et publiée seulement si l'analyse passe. Et [defi-reseau-rapport](https://github.com/victormetral/defi-reseau-rapport) : six défis réseau documentés, de l'adressage aux ports exposés.

</details>

<details>
<summary>🎹 [Conservatoire polyglotte](https://github.com/victormetral/polyglotte) : un concept, quatre langages</summary>

<br>

`TypeScript` · `PHP` · `Java` · `Python` · `Symfony` · `Spring Boot` · `FastAPI` · `Linux`

Chaque notion est travaillée dans les quatre langages à la suite, avec une étude React et un exercice Linux. L'idée : voir ce qui est un vrai concept et ce qui n'est qu'une particularité de syntaxe. Six séances livrées et taguées, et une pièce maîtresse : la même API construite quatre fois, en Express, Symfony, Spring Boot et FastAPI, sur une seule base PostgreSQL.

</details>

<details>
<summary>🗺️ [devparis-radar-react](https://github.com/victormetral/devparis-radar-react) : démo en ligne</summary>

<br>

`React` · `Vite` · `Leaflet`

Exploration des lieux tech de Paris via l'API OpenData : recherche, filtres, pagination, carte interactive. Tests Vitest, accessibilité ARIA.

👉 **[Voir la démo](https://devparis-radar-react.netlify.app)**

</details>

---

**Autres projets de formation** : [todo-app](https://github.com/victormetral/todo-app) (application conteneurisée avec pipeline CI/CD), [adapi](https://github.com/victormetral/adapi) (API REST documentée avec Swagger), [adatabase](https://github.com/victormetral/adatabase) (base de données relationnelle modélisée en Merise).

---

## Compétences

**Je les utilise aujourd'hui**

- **Frontend** : TypeScript, React, Angular, JavaScript ES6+, Vite, HTML5, CSS3, responsive
- **Backend** : Node.js, NestJS, Express, PHP 8, API REST, authentification JWT, architecture en couches, Swagger
- **Données** : PostgreSQL, Prisma, SQL sans ORM, modélisation relationnelle (Merise, UML), migrations réversibles
- **Conteneurs et CI/CD** : Docker, Docker Compose, GitHub Actions, GitHub Container Registry, Linux, reverse proxy, supervision
- **IA** : API Claude, agents de décision, sorties JSON structurées, recherche BM25, garde-fous contre l'injection de consignes, n8n
- **Tests** : Vitest, Jest, Playwright, pytest, scripts d'intégration bash
- **Sécurité applicative** : OWASP ASVS 5.0 appliqué exigence par exigence, Argon2id, jeton opaque révocable côté serveur, vérification des mots de passe compromis, cookie httpOnly Secure SameSite strict, CORS restreint, limitation de requêtes, requêtes paramétrées
- **Méthode** : Git, pull requests, ADR, user stories, sprints

**Je les apprends en ce moment**

Java et Python.

**Mes prochaines étapes** : cloud, Kubernetes, et la sécurité des infrastructures. L'infrastructure as code commence maintenant, avec Ansible sur mon labo Debian.

---

## Ce que je cherche

Une alternance où je code vraiment, avec du monde autour de moi :

- une **équipe technique structurée** et un **tuteur disponible**
- des **revues de code**, c'est ce qui me fera progresser le plus vite
- du **full remote** ou de l'hybride, partout en France

Une équipe qui m'apprend sa technologie m'intéresse autant qu'une équipe qui utilise déjà la mienne.

**Le cadre pratique**

- **Rythme** : 4 jours en entreprise, le vendredi en formation à distance
- **Contrat** : professionnalisation, 12 mois
- **Démarrage** : janvier, février, avril ou mai 2027

---

## Les questions qu'on me pose

<details>
<summary><b>Pourquoi le développement, et pourquoi maintenant ?</b></summary>

<br>

Quinze ans de scène m'ont appris à travailler des mois sur quelque chose qui n'est pas encore bon, et à entendre ce qui ne va pas sans le prendre pour moi. Le développement demande la même chose, avec une différence qui compte : ce que j'écris, d'autres s'en servent, et ça se vérifie. J'y reviens maintenant parce que c'est maintenant que je peux construire une deuxième carrière longue.

</details>

<details>
<summary><b>Comment se passera ton alternance ?</b></summary>

<br>

Un contrat de professionnalisation de douze mois pour le titre Concepteur développeur d'applications, à Ada Tech School. Quatre jours par semaine en entreprise, le vendredi en formation à distance. Démarrage en janvier, février, avril ou mai 2027, je m'adapte au calendrier de l'entreprise. À la suite, le parcours peut se prolonger par deux ans d'Expert en architecture et développement logiciel, ou déboucher sur un poste classique.

</details>

<details>
<summary><b>Comment travailles-tu en équipe ?</b></summary>

<br>

Sur PotterPilot, projet à six, j'ai ouvert sept pull requests, toutes relues avant fusion. Demander une modification sans braquer, en recevoir sans se braquer : j'ai joué quinze ans en trio, on y passe des heures à se dire que ce n'est pas encore juste et personne ne le prend pour soi. C'est le même geste.

</details>

<details>
<summary><b>Tu développes avec une IA : qu'est-ce que tu fais toi-même ?</b></summary>

<br>

Je travaille avec un agent, et je signe mes commits. Les décisions sont à moi : la conception, le modèle de données pensé avant les tables, seize décisions d'architecture écrites et datées, la revue de chaque pull request avant fusion. L'agent prend la configuration, le code répétitif et une relecture de plus. Ce que je ne laisse pas passer, c'est une ligne que je ne saurais pas défendre.

Et je construis des agents, pas seulement avec eux : voir ai-support-agent plus haut, avec sa politique de décision écrite règle par règle et l'interdiction d'écrire un chiffre absent des sources.

</details>

<details>
<summary><b>Quelle entreprise cherches-tu ?</b></summary>

<br>

Une équipe où quelqu'un relit mon code et me dit pourquoi. Je suis à Lyon et je déménage là où l'alternance sera, le télétravail total me va. Hors Île-de-France pour un poste sur site.

</details>

---

## Me contacter

- 📧 victor.metral@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/victor-metral-dev)

---

<details>
<summary><b>🇬🇧 English version</b></summary>

<br>

## Hi, I'm Victor 👋

**Career-changing fullstack developer, DevOps oriented**

- 🎯 Looking for a **12-month apprenticeship** in France, starting **in January, February, April or May 2027**
- 📍 Based in Lyon, **fully remote** or open to relocation within France
- 🎹 Former international concert pianist

### Background

For fifteen years I was a concert pianist: over 500 concerts in France and abroad, five albums, several international awards.

That career taught me three things I use every day as a developer: working alone for months toward a distant goal, delivering on the agreed date no matter what, and staying clear-headed under pressure.

I'm now training at **Ada Tech School** (Lyon), preparing a French RNCP level 6 qualification (equivalent to a Bachelor's degree) in application design and development, to be completed through an apprenticeship starting in January, February, April or May 2027.

### What I'm working on

Four parallel tracks, each on a different axis.

**Designing** : [financepilot](https://github.com/victormetral/financepilot), my qualification project. A full rewrite starting from user needs: interviews, 38 prioritised user stories, a three-level data model, and the architecture decided and written down before any code.

**Operating** : [orchestra](https://github.com/victormetral/orchestra), my personal production platform, alongside a DevOps / Operations & Security specialisation. A Debian VPS I administer and have hardened, containers, reverse proxy, monitoring, and a move to infrastructure as code under way. Half an hour a day, one pull request per session.

**Broadening** : [Conservatoire polyglotte](https://github.com/victormetral/polyglotte), learning TypeScript, PHP, Java and Python in parallel, concept by concept.

**Automating** : [ai-support-agent](https://github.com/victormetral/ai-support-agent) and my [n8n](https://github.com/victormetral/n8n-ai-lead-intake) pipelines, where I build agents that decide from written rules and hand back to a human when they should.

### Projects

- **[financepilot](https://github.com/victormetral/financepilot)** : personal finance app, **no bank connection**: manual entry or PDF statement import parsed in the browser. The repository documents the method as much as the code: 38 estimated user stories, a data model designed before the tables, and an [ADR](https://github.com/victormetral/financepilot/blob/main/docs/adr/0001-architecture-de-base.md) comparing four architectures before settling on a layered client-server design. TypeScript, NestJS, PostgreSQL, Prisma, Angular. *Design complete, technical foundation and delivery pipeline in place, first features under way.*
- **[financepilot-v0](https://github.com/victormetral/financepilot-v0)** : the first, working version. Accounts, transactions, budgets, savings goals and recurring transactions with idempotent scheduling. **59 unit tests and 5 integration scripts** running on every push. React, Node.js, Express, PostgreSQL, Docker.
- **[orchestra](https://github.com/victormetral/orchestra)** : personal production platform. My other projects show I can *build* applications; this one shows I can *run* them. A Debian 13 VPS in service, hardened, with its own domain and DNS, and a runbook now being turned into Ansible. Seven phases from local to cloud, every structural choice recorded as an ADR.
- **[ai-support-agent](https://github.com/victormetral/ai-support-agent)** : a customer support agent that triages, decides and only then drafts, from the merchant's own rules alone. A written decision policy, refuse, escalate or ask for human approval, prompt-injection guardrails, and no figure that is not in a cited source. Read-only order lookup with identity checking. Six ADRs, pytest, CI. See also [n8n-ai-lead-intake](https://github.com/victormetral/n8n-ai-lead-intake): inbound leads qualified as strict JSON, a CRM record, Slack approval before anything is sent.
- **[PotterPilot](https://github.com/yocswar/lovelace-ceramique)** : production tracking for ceramics workshops, a six-person team project. I built the PHP backend in MVC: namespaced model, view and controller classes, PDO injected through the constructor, transactions so an order is never half-created. I wrote the API routes and the React front end that consumes them.
- **[defi-dockerfile](https://github.com/victormetral/defi-dockerfile)** : containerising an unfamiliar application. The [report](https://github.com/victormetral/defi-dockerfile/blob/main/RAPPORT.md) covers the investigation, each decision and the rejected alternatives. No unnecessary dependencies, no embedded secrets, non-root execution. See also [defi-livraison-securisee](https://github.com/victormetral/defi-livraison-securisee): secrets taken out of the code, a blocking dependency audit in CI, an image scanned by Trivy and published only if the scan passes. And [defi-reseau-rapport](https://github.com/victormetral/defi-reseau-rapport): six documented networking challenges.
- **[Conservatoire polyglotte](https://github.com/victormetral/polyglotte)** : one concept, four languages, plus a React étude and a Linux exercise each time. Six sessions shipped and tagged, and the same API built four times, in Express, Symfony, Spring Boot and FastAPI, on a single PostgreSQL database.
- **[devparis-radar-react](https://github.com/victormetral/devparis-radar-react)** : Paris tech venues explorer built on OpenData: search, filters, pagination, interactive map. Vitest tests, ARIA accessibility. [Live demo](https://devparis-radar-react.netlify.app)

*Other training projects*: [todo-app](https://github.com/victormetral/todo-app) (containerised app with a CI/CD pipeline), [adapi](https://github.com/victormetral/adapi) (REST API documented with Swagger), [adatabase](https://github.com/victormetral/adatabase) (relational database modelled with Merise).

### Skills

**Using today**

- **Frontend** : TypeScript, React, Angular, JavaScript ES6+, Vite, HTML5, CSS3, responsive
- **Backend** : Node.js, NestJS, Express, PHP 8, REST APIs, JWT authentication, layered architecture, Swagger
- **Data** : PostgreSQL, Prisma, raw SQL, relational modelling, reversible migrations
- **Containers and CI/CD** : Docker, Docker Compose, GitHub Actions, GitHub Container Registry, Linux, reverse proxy, monitoring
- **AI** : Claude API, decision-making agents, structured JSON output, BM25 retrieval, prompt-injection guardrails, n8n
- **Testing** : Vitest, Jest, Playwright, pytest, bash integration scripts
- **Application security** : OWASP ASVS 5.0 applied requirement by requirement, Argon2id, server-side revocable opaque token, breached-password checks, httpOnly Secure SameSite strict cookies, restricted CORS, rate limiting, parameterised queries
- **Method** : Git, pull requests, ADRs, user stories, sprints

**Learning right now** : Java and Python.

**Next** : cloud, Kubernetes, and infrastructure security. Infrastructure as code starts now, with Ansible on my Debian lab.

### What I'm looking for

An apprenticeship where I actually write code, surrounded by people I can learn from:

- a **structured technical team** and an **available mentor**
- **code reviews**, the fastest way for me to improve
- **fully remote** or hybrid, anywhere in France

A team that teaches me its own stack interests me as much as one already using mine.

**Practical details**

- **Schedule** : 4 days in the company, Fridays at school, remote
- **Contract** : 12-month French apprenticeship (*contrat de professionnalisation*)
- **Start** : January, February, April or May 2027

### Get in touch

- 📧 victor.metral@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/victor-metral-dev)

</details>
