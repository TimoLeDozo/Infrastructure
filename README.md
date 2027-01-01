<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banniere-sombre.svg"><img src="assets/banniere-clair.svg" alt="Infrastructure. Rien n'entre, ne reste ou ne change sans une mesure." width="100%"></picture>

# Infrastructure

Infrastructure montre aux équipes qui exploitent des agents comment vérifier qu’une tâche planifiée a produit le résultat attendu.

Un lanceur masquait la sortie de 18 tâches. Le registre conserve désormais le résultat et la preuve de chaque exécution. Une sonde doit échouer quand on casse volontairement ce qu’elle surveille.

## Relevé de <!-- mesure:mois -->décembre 2026<!-- /mesure -->

| Mesure | Valeur |
|---|---|
| Outils indexés par le routeur (scripts, CLI, compétences, agents, serveurs MCP) | <!-- mesure:outils -->1127<!-- /mesure --> |
| Sondes de santé, chacune capable d'échouer | <!-- mesure:sondes -->222<!-- /mesure --> |
| Fichiers de tests automatisés | <!-- mesure:tests -->1072<!-- /mesure --> |
| Jours de veille technique ingérés et arbitrés | <!-- mesure:veille -->133<!-- /mesure --> |
| Décisions tracées, avec option par défaut et échéance | <!-- mesure:decisions -->1776<!-- /mesure --> |

Dernier relevé le <!-- mesure:maj -->31/12/2026<!-- /mesure -->. Activité du dépôt privé, en commits par mois : <!-- mesure:rythme -->10 en juillet, 52 en août, 220 en septembre, 60 en octobre, 749 en novembre, 1089 en décembre<!-- /mesure -->.

## Du besoin à la commande

Une équipe qui accumule les scripts finit par réécrire des outils qu’elle possède déjà. Le routeur prend une demande en français et renvoie une liste classée avec la syntaxe exacte de chaque commande. Pour vérifier le classement, un banc rejoue des requêtes étalons et compare le rang obtenu au rang attendu. Une régression fait échouer le banc.

```mermaid
flowchart TD
    V["Outil repéré en veille"] --> S{"Inspection du clone isolé"}
    S -->|Rouge| X["Refus motivé"]
    S -->|Orange| H["Relecture humaine"]
    S -->|Vert et reçu| R["Index du routeur"]
    R --> J["Registre des exécutions"]
    J --> P{"Résultat attendu observé ?"}
    P -->|Non| C["Correctif en copie jetable"]
    C -->|Tests et relecture| R
```

Le planificateur sait qu’il a lancé une tâche. Pour savoir ce qu’elle a produit, l’opérateur consulte un registre distinct qui conserve la sortie et sa preuve. Avant d’admettre une nouvelle sonde, on provoque la panne qu’elle doit détecter. Si la suite reste verte, la sonde est refusée.

## Comment un outil entre dans le parc

Le sas inspecte une copie isolée du dépôt tiers avant son installation. Il relève notamment les commandes lancées à l’installation, les accès aux identifiants, les images non épinglées et les failles connues. Un résultat orange soumet les lignes concernées à l’opérateur. Un résultat rouge écarte le candidat avec son motif. Pour un serveur MCP, un environnement d’exécution ou un conteneur, l’installation exige une décision humaine, avec une recommandation et un chemin de retour.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/sas-sombre.svg"><img src="assets/sas-clair.svg" alt="584 examens de code : 100 verts, 401 orange, 83 rouges." width="100%"></picture>

<sub>Rapports conservés au 1er janvier 2027. Un même dépôt peut être examiné plusieurs fois.</sub>

La même grille évalue un module maison et un logiciel tiers. Elle tient compte de l’usage observé, de la fiabilité des tests et des sondes, du résultat de l’inspection et de la valeur du module face aux solutions disponibles. Un outil écrit sur place ne reçoit aucun crédit de sécurité avant sa relecture.

| Ce que montre le relevé | Ce que l’opérateur en fait |
|---|---|
| Un module maison ne compte ni test ni usage | Sa note plafonne à 9 sur 20. Il rejoint les modules à reprendre. |
| Le sas cite un exemple de clé ou un installateur officiel | La grille distingue ces mentions des opérations qui touchent réellement le poste. |
| Un autre outil sert mieux le même besoin | Le candidat repasse par le sas. S’il gagne la comparaison, il remplace le titulaire. |

## Comment un changement arrive en service

Chaque jour, un agent relit les sessions des quatre derniers jours après masquage des secrets. Il relève un défaut, cite sa preuve et propose une correction. Un défaut du code maison donne lieu à un correctif dans un arbre de travail jetable. Il entre après les tests et la relecture d’une autre IA. Ce qui touche la sécurité, l’argent ou un envoi attend une personne. Une solution tierce repérée pendant la relecture reprend le parcours d’inspection.

| Changement | Condition d’application |
|---|---|
| Index documentaire ou dépendance de développement | Le traitement de nuit peut appliquer la mise à jour si les tests passent. |
| Image de conteneur, dépendance d’exécution, serveur MCP ou modèle | Le rapport est automatique. Une personne vérifie le retour arrière et applique le changement. |
| Agent en service, secret ou hôte distant en production | L’intervention reste humaine. |

Le rapport conserve la mesure avant et après changement. Épingler une image par son empreinte fixe la version examinée. Son approbation exige encore une analyse de l’image et un inventaire logiciel.

## Ce qui se passe quand un contrôle échoue

Un document externe traverse une sentinelle avant d’atteindre un modèle. Si la sentinelle ne répond pas, le document part en quarantaine. Le contenu accepté reste entre des marqueurs qui le distinguent des instructions de l’agent. Les mêmes marqueurs sont neutralisés à l’intérieur du document.

Les services communiquent par un réseau privé. Une garde soumet les suppressions à un geste humain. Avant un commit, un scanner recherche les secrets dans les fichiers versionnés. Chaque dérogation porte une date pour que l’opérateur puisse retrouver la raison de l’exception.

Pour la reprise, une copie synchronisée et une sauvegarde répondent à des incidents différents. La première propage aussi une suppression accidentelle. La sauvegarde chiffrée permet de revenir en arrière, et un miroir Git conserve l’historique qui lui a été poussé. L’exercice de restauration vérifie ce que l’opérateur récupère dans le délai prévu.

## Limites

Le dépôt exploité reste privé. Cette vitrine publie le journal et les règles de décision. Le routeur, les sondes, les configurations et les scripts de déploiement restent dans l’installation privée. Le banc public sur données synthétiques reste à construire.

[Consulter le journal](JOURNAL.md) · [Voir comment MoltBot Hub utilise ces outils](https://github.com/TimoLeDozo/MoltBot-Hub)

---

Par [Timothé Cagin](https://github.com/TimoLeDozo) · [ICARUS](https://icarus-ia.fr)
