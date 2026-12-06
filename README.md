<p align="center">
  <img src="assets/branding/pearai-mark.svg" alt="Emblème PearAI issu du dépôt cortex-code de Frankenstein Labs" width="112">
</p>

<h1 align="center">CORTEX AI</h1>
<p align="center"><strong>L’ingénierie ne s’arrête pas à une réponse.</strong></p>

**Cortex AI transforme une intention logicielle en travail d’ingénierie orchestré.**

Imaginé et porté par **Frankenstein Labs**, Cortex AI est une plateforme d’agents conçue pour intervenir dans le flux réel du développement logiciel : comprendre un projet, prendre en charge une tâche, agir sur un workspace, mobiliser des outils et faire progresser un travail composé de plusieurs étapes.

Ce n’est pas un chatbot posé à côté du code. C’est une fondation pour créer des agents qui travaillent *dans* le contexte logiciel : là où les fichiers, les commandes, les dépendances, les services et les décisions techniques se rencontrent.

> **La conviction de Frankenstein Labs :** l’intelligence logicielle doit se mesurer à sa capacité à faire avancer l’ingénierie — pas seulement à produire une réponse convaincante.

---

## Une ambition sans détour

Frankenstein Labs affirme que **Cortex AI dépasse tous les moteurs existants et les agents de codage sur les benchmarks réalisés par l’équipe**, en codage, en ingénierie des systèmes et en création de fonctionnalités.

Cette affirmation est portée par Frankenstein Labs et reflète son ambition pour Cortex AI. Les résultats numériques détaillés et le protocole comparatif ne sont pas encore publiés dans ce dépôt ; aucun score n’est donc ajouté ou estimé ici. Les publier avec les conditions de test permettra aux développeurs de comprendre les résultats et de les reproduire.

Cortex AI est une marque qui vise l’excellence de bout en bout : de l’analyse d’un problème jusqu’aux changements concrets dans un projet logiciel.

---

## Ce que nous construisons

Le développement logiciel est une suite d’actions liées entre elles. Il faut comprendre l’intention, regarder le contexte existant, choisir la bonne approche, modifier le projet, utiliser les bons outils et vérifier ce qui s’est passé.

Cortex AI fournit les composants nécessaires pour assembler ce type de travail par agents. La plateforme inclut un SDK Python, un runtime d’agent, un serveur REST et WebSocket, des outils de développement, des options de workspace et un client TypeScript pour les applications qui pilotent l’exécution à distance.

Le résultat recherché : donner aux créateurs une base sur laquelle concevoir leurs propres expériences d’ingénierie augmentée — de l’assistant de code spécialisé à l’agent intégré dans une application ou un environnement distant.

## L’expérience Cortex AI

### Comprendre le contexte

Un agent doit pouvoir recevoir une tâche au sein d’un workspace et conserver le fil de sa conversation pendant son exécution. Cortex AI fournit des objets d’agent, de conversation et d’événements pour construire ce parcours et l’intégrer dans une application.

### Passer de l’intention à l’action

Le SDK permet de configurer des outils et de les associer à un agent. Les exemples du projet couvrent le terminal, l’édition de fichiers, le suivi de tâches, les outils personnalisés, les intégrations MCP et des workflows avec navigateur.

### Traiter le travail comme un workflow

Un changement logiciel dépasse souvent une étape. Le code du projet comprend des exemples et mécanismes pour planifier, déléguer à des sous-agents, changer de modèle, gérer le contexte, mettre une conversation en pause, l’annuler, la reprendre ou la poursuivre.

### Connecter l’agent à une application

L’Agent Server expose une API REST et un flux d’événements WebSocket. Le client TypeScript peut se connecter à ce serveur pour créer et suivre des conversations depuis une application web ou un autre client compatible.

### Rendre le système observable et contrôlable

Le dépôt fournit des outils autour des événements, de la persistance, des métriques d’usage, des secrets, des politiques de sécurité et de l’observabilité. Les choix d’autorisations, d’isolation et de supervision restent à configurer selon l’environnement de déploiement.

---

## Une boucle de travail, pas une réponse isolée

```text
INTENTION
   ↓
CONTEXTE DU PROJET
   ↓
PLAN ET CHOIX DES OUTILS
   ↓
ACTIONS DANS LE WORKSPACE
   ↓
OBSERVATION DES RÉSULTATS
   ↓
ITÉRATION OU LIVRAISON
```

Cette séquence exprime la vision produit de Cortex AI : aider un développeur à composer des systèmes qui avancent dans un projet logiciel, avec des actions et des résultats observables. Le comportement réel dépend de l’agent construit, du modèle configuré, des outils activés, du workspace et des consignes données.

## La plateforme

### Cortex AI SDK

Le SDK Python fournit les primitives principales pour configurer un modèle, construire un agent, lui donner des outils, créer une conversation et travailler avec ses événements. Il est adapté aux développeurs qui veulent intégrer les capacités agentiques dans leurs propres applications ou workflows.

### Cortex AI Agent Server

Le serveur héberge l’exécution des agents et rend les conversations accessibles à distance par API REST et WebSocket. Il établit le lien entre les applications clientes, les workflows de l’agent et l’environnement de travail configuré.

### Workspaces et outils

Les workspaces donnent à l’agent un contexte de projet dans lequel il peut travailler. Les outils déterminent les actions auxquelles il peut accéder. Le dépôt inclut plusieurs implémentations et exemples, y compris des environnements distants et conteneurisés.

### Client TypeScript

Le client TypeScript permet à une application compatible de communiquer avec l’Agent Server. Il est conçu pour les contextes web et les interfaces qui ont besoin de créer, piloter et suivre des conversations distantes.

### Intégrations et modèles

Le SDK peut être configuré avec les fournisseurs et modèles pris en charge par ses dépendances et son implémentation. Le dépôt illustre notamment le registre de modèles, le routage, le remplacement et les solutions de repli. Cortex AI est ici la couche d’orchestration de l’agent ; ce dépôt ne fournit pas un modèle de fondation propriétaire autonome.

---

## Pour qui ?

**Les développeurs de produits** peuvent intégrer des agents à une application sans devoir repartir de zéro pour les conversations, les événements ou la connexion à un serveur.

**Les équipes d’ingénierie** peuvent explorer des workflows où un agent interagit avec un workspace, utilise des outils et avance sur des tâches de code en plusieurs étapes.

**Les créateurs de plateformes** peuvent connecter des clients à un runtime distant au moyen d’interfaces REST et WebSocket.

**Les équipes de recherche et d’expérimentation** peuvent composer des agents, choisir des modèles, ajuster les outils et observer le comportement de différentes configurations.

Chaque intégration doit définir son propre périmètre d’accès, ses garde-fous, ses limites de dépense et sa stratégie de supervision.

## Capacités représentées dans le dépôt

Les exemples et composants existants couvrent les thèmes suivants :

- agents Python et conversations pilotées par événements ;
- outils de terminal, de fichiers, de tâches et outils définis par le client ;
- planning, délégation, sous-agents et workflows dynamiques ;
- pause, annulation, reprise, fork et persistance des conversations ;
- registre, routage, remplacement et repli de modèles ;
- serveurs MCP, authentification et intégrations distantes ;
- workspace local, distant ou conteneurisé ;
- API REST et événements WebSocket ;
- client TypeScript pour communiquer avec un Agent Server ;
- mesures d’usage, observabilité, secrets et exemples de politiques de sécurité ;
- sorties structurées, streaming et entrées image dans certains parcours.

Cette liste décrit le code et les exemples présents dans le dépôt. Elle ne constitue pas une promesse que chaque combinaison de capacité, fournisseur, modèle ou environnement a été testée de la même manière.

## Démarrer avec le SDK

Le SDK du dépôt nécessite Python 3.12 ou ultérieur. `uv` est utilisé pour installer les dépendances et lancer les exemples.

```bash
git clone https://github.com/Frankenstein-Labs/Cortex.software.agent.sdk.git
cd Cortex.software.agent.sdk
uv sync --dev
```

Définissez les informations du fournisseur et le modèle que vous souhaitez utiliser :

```bash
export LLM_API_KEY="votre-cle-api"
export LLM_MODEL="fournisseur/nom-du-modele"
# Facultatif avec un endpoint compatible OpenAI :
# export LLM_BASE_URL="https://votre-fournisseur.example/v1"
```

Lancez l’exemple autonome :

```bash
uv run python examples/01_standalone_sdk/01_hello_world.py
```

L’exemple configure un agent avec des outils de terminal, d’édition de fichiers et de suivi de tâches. Il lui demande de créer un fichier dans le workspace courant. Pour découvrir les autres possibilités, parcourez [`examples/`](examples/).

> **À retenir :** un outil autorisé par l’agent peut modifier des fichiers ou exécuter des commandes. Utilisez un workspace contrôlé, limitez les permissions et vérifiez les changements avant d’intégrer l’agent à un environnement sensible.

## Connecter une application TypeScript

Le client TypeScript est destiné à communiquer avec un Agent Server en cours d’exécution. Le parcours général est :

1. démarrer un Agent Server dans l’environnement voulu ;
2. installer le client TypeScript selon les instructions dans [`clients/typescript/README.md`](clients/typescript/README.md) ;
3. configurer les informations d’accès au serveur et au workspace ;
4. créer une conversation et écouter ses événements ;
5. envoyer une tâche, piloter l’exécution et afficher les événements dans l’application.

Les paramètres d’installation du client et les détails de compatibilité sont documentés dans son guide dédié. Les noms de packages TypeScript actuels restent ceux déjà présents dans le dépôt ; le nouveau positionnement Cortex AI ne les renomme pas implicitement.

## Performances et benchmarks

### Déclaration de Frankenstein Labs

Selon Frankenstein Labs, les benchmarks menés par l’équipe montrent que **Cortex AI dépasse tous les moteurs existants et les agents de codage** pour les évaluations effectuées, notamment dans les domaines du code, de l’ingénierie des systèmes et de la création de fonctionnalités.

C’est la revendication de performance de la marque. Les scores chiffrés exacts n’étant pas inclus dans le dépôt à la date de cette présentation, ils ne sont pas reproduits ici. Aucun score concurrent, pourcentage ou classement numérique n’a été extrapolé.

Pour rendre les résultats transparents et utiles aux développeurs, la publication benchmark devrait préciser :

- le benchmark, sa version et le jeu de tâches utilisés ;
- les scores Cortex AI et ceux des systèmes comparés ;
- le modèle et sa version, ainsi que les paramètres pertinents ;
- la configuration de l’agent, les outils et les instructions ;
- le budget accordé et les règles de réussite ;
- le nombre de tâches, les répétitions et la méthode d’agrégation ;
- l’environnement matériel et logiciel, ainsi que la date d’exécution ;
- les données, scripts ou journaux disponibles pour reproduire l’essai.

**Résultats chiffrés comparatifs :** à publier avec le rapport de benchmark de Frankenstein Labs. Les chiffres apparaîtront ici lorsqu’ils auront été fournis et pourront être rattachés à leur protocole, plutôt que d’être remplacés par des valeurs fictives.

### Benchmarks système présents dans le code

Le dépôt possède également des mesures de performance pour des opérations internes du SDK et du serveur. Elles répondent à des questions d’ingénierie système, pas à la question « quel agent écrit le meilleur code ? ».

Le répertoire `scripts/event_sourcing_benchmarks/` présente des mesures de persistance, de relecture, de croissance du stockage et de récupération fondées sur des traces de 433 conversations SWE-Bench Verified. Ces données ne représentent pas un score de réussite Cortex AI sur SWE-Bench et ne constituent pas une comparaison de modèles.

Le script `scripts/agent_server_benchmarks/conversation_start.py` mesure la surcharge de démarrage d’une conversation côté serveur à l’aide d’un modèle factice à réponse instantanée. Il isole les coûts du serveur plutôt que d’évaluer la qualité de codage.

## Organisation du dépôt

```text
openhands-sdk/          SDK Python
openhands-tools/        Outils d’agent
openhands-workspace/    Environnements de travail
openhands-agent-server/ Serveur REST et WebSocket
clients/typescript/     Client TypeScript
examples/               Exemples d’intégration
scripts/                Outils et benchmarks système
tests/                  Tests automatisés
```

Le dépôt conserve actuellement des noms de packages et de répertoires OpenHands. Ils sont indiqués tels qu’ils existent dans le code afin que les développeurs puissent trouver les composants et suivre les instructions sans confusion.

## Développement

Préparez l’environnement de contribution :

```bash
make build
```

Exécutez les vérifications courantes :

```bash
uv run pytest
uv run ruff check
uv run pre-commit run --all-files
```

Certains tests nécessitent des services ou environnements supplémentaires. Consultez [`DEVELOPMENT.md`](DEVELOPMENT.md) et les instructions des tests concernés avant de les lancer.

## Le nom Cortex AI et le code source

**Cortex AI** est l’identité produit portée par Frankenstein Labs pour cette distribution. Cette identité exprime la direction et le positionnement du produit ; elle ne prétend pas renommer rétroactivement chaque package, namespace ou composant existant.

Le dépôt contient une base de code issue de l’**OpenHands Software Agent SDK**, avec ses noms de packages et une part de son historique. Le projet source est [OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk). Le rebranding n’efface pas cette provenance : les avis de droit d’auteur et les conditions de licence applicables aux composants repris doivent être conservés. Consultez [`LICENSE`](LICENSE) et les notices propres aux composants avant toute redistribution.

L’emblème affiché en tête est le **PearAI logo mark**, extrait de [`resources/branding/pearai-mark.svg` dans Frankenstein-Labs/cortex-code](https://github.com/Frankenstein-Labs/cortex-code/blob/main/resources/branding/pearai-mark.svg). La copie SVG est conservée dans [`assets/branding/pearai-mark.svg`](assets/branding/pearai-mark.svg).

## La suite

Cortex AI commence par une base d’ingénierie extensible. L’identité de marque peut maintenant s’accompagner d’une cohérence plus complète dans les métadonnées des packages, les exemples, les guides, l’interface de développement et la documentation de déploiement.

La prochaine étape pour rendre l’ambition de performance visible aux développeurs est la publication d’un rapport benchmark signé par Frankenstein Labs, avec les scores exacts, le protocole, les systèmes comparés et les éléments permettant de refaire les essais.

## Licence

Le dépôt inclut une licence MIT. Les conditions et avis des composants individuels doivent être respectés lors de toute utilisation ou redistribution.
