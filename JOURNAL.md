# Journal

Les étapes datées du dépôt privé, publiées sans topologie. Commits du dépôt privé : <!-- mesure:rythme -->10 en juillet, 52 en août, 220 en septembre, 60 en octobre, 749 en novembre, 208 en décembre<!-- /mesure -->.

| Date | Ce qui a changé |
|---|---|
| 10/12/2026 | L'outil de pilotage qui présente l'état des terminaux par projet affiche désormais en tête le dernier démarrage de Windows et les sessions de travail interrompues. |
| 09/12/2026 | Collecte Instagram plus robuste : un profil qui ne répond pas est sauté sans bloquer le lot, et trois échecs de suite déclenchent un blocage. La sonde de quotas reprend la dernière mesure (30 min) quand l'API d'usage répond par une erreur 429. |
| 08/12/2026 | File de décisions filtrée pour n'afficher que les tâches bloquantes, limitées à 5 par jour, avec quatre règles promues. Fusion d'une branche de 5 fichiers, tests verts, et recherche allégée des fichiers temporaires, du cache de veille et des binaires. |
| 07/12/2026 | Fiabilisation de l'outillage IA : les lanceurs imposent explicitement le modèle Opus, la porte de quota (garde-fou d'usage) refuse réellement les dépassements, l'ingestion RAG nocturne continue sur batterie et la reprise programmée après limite d'usage se termine sans erreur. |
| 06/12/2026 | Le répartiteur de terminaux respecte désormais un plafond de 4 agents simultanés et n'en ouvre plus au-delà. La détection des frictions (pannes récurrentes d'outils) ne prend plus une recherche vide ni un verdict négatif pour une panne. |
| 03/12/2026 | Le conseil technique devient consultatif : un avis sur les décisions techniques est désormais produit avec une fiche sourcée. La mise à jour du 3 décembre de Claude Code a été intégrée à la configuration des agents. |
| 02/12/2026 | Dix fusions de branches de travail ont été validées, neuf avec tests verts, dont des sondes de surveillance ajoutées ou durcies. Décisions du 02/12 appliquées : deux outils retirés du serveur Dell, plancher de 1 500 EUR rendu bloquant, chef de quart bornant les consignes du vérificateur. |
| 01/12/2026 | Le harnais d'agents a été remis à jour (cinq moteurs audités, règles obsolètes retirées), la sauvegarde nocturne lève désormais les verrous périmés avant vérification, et un cache ramène une génération de notes de 25 minutes à 134 secondes. |
| 30/11/2026 | Le correctif du 27/11 a fait cesser trois mesures faussées dans la mise à jour automatique de l'assistant, après relecture et fusion. Le serveur de code interne sur une machine dédiée accepte désormais les dépôts de branches de travail des agents. |
| 29/11/2026 | Le relais range désormais à part les cartes datées et ne pousse plus une carte « Le JJ/MM » avant son jour. Les secrets, l'analyse Skool et le chef de quart gagnent en fiabilité, avec une reprise unique en cas de panne. La sonde de contrôle à sept jours est OK. |
| 28/11/2026 | Des sauvegardes de nuit et des caches de sondes échouaient sous Windows (nom réservé NUL, droits privés des dossiers temporaires), ce qui est corrigé. Le hook pre-push, la bascule des tâches et le job de nuit sont réparés, et la sonde J+7 d'Upscayl est validée. |
| 27/11/2026 | Quatre sondes sont réparties sur le poste de travail (Dell) : une panne d'accès ne rougit plus tout le parc, un repli par l'API Ollama garde l'inventaire lisible, et la sonde de sauvegarde mesure l'objectif de point de reprise (RPO) sur les propres instantanés du poste. Les cascades de moteurs de tickets (Gemini, Codex, local, Claude) sont désormais définies. |
| 26/11/2026 | Le répartiteur de tickets lance six sessions en parallèle avec une garde mémoire de 8 Go, choisit le moteur selon les quotas et détourne Codex avant sa limite. Le CLAUDE.md d'Infrastructure passe de 41 962 à 8 955 caractères, et le registre des machines est unifié. |
| 25/11/2026 | Le scanner de sécurité SkillSpector, qui contrôle les compétences installables de l'IA, a fait relire 27 compétences de plus par un juge automatique, soit 154 au total. Les publications vers GitHub retentent après une erreur 500 et poussent un commit resté en retard. |
| 24/11/2026 | Les scanners de sécurité du sas d'entrée ignorent désormais les liens symboliques d'un clone, et la purge des branches crée par défaut une sauvegarde datée du jour. Deux branches de travail d'agents IA ont aussi été fusionnées (7 fichiers) avec des tests verts. |
| 23/11/2026 | Les sondes de nuit nomment la cause d'un échec au lieu d'un simple rouge. Une sonde signale les routines de sécurité non inscrites, l'audit échoue si la boîte à outils manque, et un 204 sans corps de GitHub n'est plus une panne réseau. |
| 22/11/2026 | Un modèle auto-hébergé résume un long fichier en une commande, sans consommer de quota (20 Ko de journal en 10 s). Sa sortie est plafonnée à 16 384 jetons depuis qu'une génération sans limite l'a bloqué 2 h 40. |
| 21/11/2026 | Le banc de test vérifie qu'un processus tué entraîne la fin de son processus petit-enfant, durée relevée. Les sauvegardes Restic attendent un verrou concurrent et lèvent les verrous périmés avant la rétention. Une ouverture Instagram hors délai est retentée une fois, puis bloque proprement. |
| 20/11/2026 | Une sonde de supervision rend désormais « inconnu » et non « en panne » quand un outil reste muet au-delà du délai. La reprise automatique de Claude après une limite d'usage vise la première minute disponible et évite les doublons. |
| 19/11/2026 | Les sessions Claude reprennent seules la même conversation après une limite d'usage, et une garde protège la copie principale du dépôt git. Les tests de la dernière fusion donnent 4991 réussites et 17 échecs propres à l'environnement de travail isolé. |
| 17/11/2026 | Veille technologique automatisée : le juge des fiches traite 60 fiches par passage au lieu de 10, ne rejuge plus celles déjà tranchées par règle, et une règle écarte les sources stériles avant lui. |
| 16/11/2026 | Deux changements issus de branches nocturnes sont repris, le dossier temporaire racine est exclu de l'instantané quotidien, la vérification à 7 jours d'une extension d'agent de cadrage d'objectifs est passée, et la mise à jour du 15/11 a tourné avec le modèle Opus de secours. |
| 15/11/2026 | Sonde de non-usage à 30 jours : mise en réserve proposée pour un serveur MCP (connecteur d'outils d'IA) inutilisé. Routine d'auto-amélioration claude-update exécutée le 15 novembre, avec repli sur le modèle Opus. |
| 13/11/2026 | Huit branches nocturnes d'agents IA fusionnées automatiquement après tests verts, et un refus du garde-fou de pré-commit ne laisse plus la branche indexée dans l'arbre de travail. Tests de la forge Git auto-hébergée : 11 échecs corrigés, 130 verts. |
| 12/11/2026 | Trois lots fusionnés, dont le routage des jobs et le sas de scanners de sécurité, écrits par un agent IA et relus par un second. Script prêt pour Forgejo (forge Git auto-hébergée), limité à pousser les branches d'agents. |
| 11/11/2026 | Cinq ruptures corrigées dans la chaîne de mise à jour automatique du système de veille, après audit. Le modèle de synthèse vocale Kokoro-82M est admis comme challenger, soit candidat comparé au modèle en place. |
| 10/11/2026 | Recherche documentaire du projet Hub : objectif atteint sur une branche d'essai, MRR (qualité du classement) de 0,861. Le routeur d'outils propose le radar de veille dès trois liens dans un message, et la sonde de la file de décisions humaines suit le vrai lanceur. |
| 09/11/2026 | Le tableau de bord de pilotage de l'infrastructure s'affiche désormais en 16 secondes au lieu de 4 min 40, et les quotas d'usage ainsi que les sondes de santé y sont de nouveau lisibles. |
| 25/10/2026 | Relecture critique des sessions quatre fois par semaine par le juge. Note sur 20 des 244 modules, maison et tiers sur la même grille. Sas d'entrée gradué. Missions confiées à l'exécutant en une commande, avec reçu mesuré |
| 16/10/2026 | Travail de nuit v2. Garde anti-suppression commune au pilote et à l'exécutant, qui refuse aussi quand elle tombe en panne |
| 02/10/2026 | Supervision de disponibilité sur la station GPU, images compilées pour ARM64 |
| 29/09/2026 | Décisions arbitrées par un banc d'options, file de décisions appliquée chaque jour |
| 27/09/2026 | Objectifs de service relus fiche par fiche : 118 annoncés, 12 réels, le reste retiré |
| 12/09/2026 | Veille qui recoupe compétences, plugins, serveurs MCP et hooks déjà en place |
| 11/09/2026 | Pont entre le pilote et l'exécutant, ménage des extensions |
| 07/09/2026 | Première publication de cette vitrine |
| 05/09/2026 | Profils GPU jour et nuit, atelier isolé pour le travail de nuit |
| 02/09/2026 | Miroirs git nus : l'historique existe hors du poste de travail |
