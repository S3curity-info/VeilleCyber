<p align="center">
  <img src="assets/veillecyber.png" alt="Logo VeilleCyber - S3curity.info" width="150">
</p>

<h1 align="center">VeilleCyber</h1>

<p align="center"><strong>Le signal, sans le bruit</strong></p>

<p align="center">Application portable de veille cybersécurité et technologique pour Windows</p>

<p align="center">Développée par <a href="https://github.com/S3curity-info">PhOeNiX v8.3 (S3curity.info)</a></p>

<p align="center">
  <a href="https://github.com/S3curity-info/VeilleCyber/releases/latest"><img src="https://img.shields.io/badge/Télécharger-VeilleCyber-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Télécharger VeilleCyber pour Windows"></a>
  <a href="https://s3curity.info/wp/reprends-le-controle-de-ta-veille/"><img src="https://img.shields.io/badge/Site_officiel-S3curity.info-E50914?style=for-the-badge" alt="Présentation officielle de VeilleCyber"></a>
</p>

VeilleCyber est un outil de veille portable qui rassemble les publications de vos sources dans un tableau de bord personnalisable : actualité cyber, alertes officielles, CVE, recherche technique, systèmes et réseaux, tech et IA.

L'objectif : consulter vos sources, sélectionner les sujets qui vous intéressent et retrouver les publications utiles, sans multiplier les onglets pour vérifier chaque site.

**Ce dépôt distribue l'application compilée et sa documentation. Le code source du projet n'y est pas publié.**

## Télécharger

Ouvrez la rubrique **Releases** de ce dépôt et téléchargez :

**`VeilleCyber-Windows-x64-portable-1.0.0.zip`**

Une seule archive contient les deux modes d'ouverture. Le fichier `SHA256SUMS.txt`, joint à la même release, permet de vérifier l'intégrité du téléchargement.

Les liens automatiques **Source code (zip)** et **Source code (tar.gz)** proposés par GitHub correspondent au contenu de ce dépôt de présentation. Ils ne contiennent pas l'application : choisissez le ZIP VeilleCyber indiqué ci-dessus.

## Deux façons de l'utiliser

| Fichier | Ouverture |
| --- | --- |
| `VeilleCyber.exe` | Une fenêtre dédiée à l'application |
| `VeilleCyber-Web.exe` | L'interface dans votre navigateur par défaut |

Les deux modes utilisent le même moteur local et partagent les mêmes données lorsqu'ils sont lancés depuis le même dossier. Le mode navigateur s'ouvre sur votre ordinateur ; il ne s'agit pas d'un service hébergé en ligne.

## Ce que vous pouvez faire

- **Centraliser vos sources** : 56 sources dans le catalogue fourni, dont 55 actives par défaut ; ajout, modification et désactivation dans les paramètres.
- **Suivre les CVE** : consulter des publications récentes issues de RedPacket Security et de la NVD, puis ouvrir les fiches d'origine.
- **Combiner les filtres** : sélectionner plusieurs thématiques et plusieurs sources, avec un filtre par période.
- **Repérer vos sujets** : rechercher un titre, un produit ou un identifiant CVE, et définir vos expressions de veille.
- **Organiser votre lecture** : retrouver les non lus, enregistrer des favoris et marquer les publications comme lues.
- **Personnaliser l'affichage** : thèmes clair et sombre et taille du texte réglable.
- **Conserver votre espace** : sauvegarde complète, restauration et transfert de vos abonnements au format OPML.

## Premier lancement

1. Décompressez l'archive dans un dossier où vous pouvez enregistrer des fichiers.
2. Gardez les deux exécutables, `_internal` et les autres éléments de la livraison ensemble.
3. Lancez `VeilleCyber.exe` ou `VeilleCyber-Web.exe`.
4. Laissez la première collecte alimenter le tableau de bord, puis adaptez les sources à vos besoins.

**Windows x64. Aucune installation de Python n'est nécessaire.** Une connexion Internet est nécessaire pour collecter les nouveautés et consulter les sites d'origine. Les titres déjà collectés restent consultables hors connexion ; les articles complets sont hébergés par leurs éditeurs.

## Choisir les publications affichées

Sélectionnez une ou plusieurs thématiques et une ou plusieurs sources. Un second clic retire un élément de votre sélection. **Tout afficher** remet à zéro uniquement la liste concernée ; **Réinitialiser** retire l'ensemble des filtres.

Les choix d'une même liste s'additionnent, puis les deux listes se combinent : vous pouvez par exemple afficher **Actualité cyber + CVE**, uniquement pour les sources sélectionnées.

Dans **Paramètres > Technologies**, saisissez une expression par ligne, puis enregistrez. Activez ensuite **Technologies suivies** dans le tableau de bord pour ne conserver que les titres contenant au moins une expression. La recherche ignore les majuscules et minuscules ; les synonymes doivent être ajoutés séparément. La liste accepte jusqu'à 100 expressions.

**VeilleCyber collecte les flux que vous choisissez. Il n'effectue pas de classement sémantique automatique de chaque article.** Une source généraliste peut donc proposer des sujets éloignés de la cybersécurité. Adaptez vos abonnements et vos filtres à votre veille.

La rubrique CVE est une aide à la veille : elle ne constitue pas un inventaire exhaustif en temps réel et ne détermine pas si votre équipement est vulnérable. VeilleCyber ne scanne pas votre ordinateur ou votre réseau.

## Données et arrêt

Sans compte ni télémétrie intégrée, l'application conserve votre espace dans son dossier :

| Dossier | Contenu |
| --- | --- |
| `data/` | Sources, articles, états de lecture, favoris et préférences |
| `backups/` | Sauvegardes locales |
| `logs/` | Journaux de fonctionnement |

L'application contacte les sources sélectionnées pour récupérer les flux. Lorsque vous ouvrez un article, vous consultez le site de son éditeur.

Utilisez **Quitter** pour arrêter le moteur. En mode navigateur, **fermer seulement l'onglet ne stoppe pas la collecte**. Attendez la confirmation d'arrêt avant de déplacer le dossier ou de retirer un support amovible.

Avant une mise à jour, arrêtez l'outil et créez une sauvegarde complète. Conservez vos dossiers personnels pour retrouver votre veille. Pour transmettre l'outil, utilisez l'archive de distribution ou **Exporter une copie à partager**, sans joindre vos données personnelles.

## Version 1.0.0

Cette distribution inclut les deux modes de lancement, les sélections multiples, la recherche de sources, les aides intégrées et le correctif du catalogue ZDNet concernant les dates de publication.

Lors d'une mise à jour avec conservation de `data/`, une source déjà enregistrée conserve sa configuration. Consultez `docs/CORRECTIF_DATES_ZDNET.txt` dans l'archive pour adapter un ancien abonnement ZDNet. Le remplacement du programme seul ne répare pas rétroactivement les dates déjà enregistrées.

## Retours et évolutions

Vous pouvez utiliser les **Issues**, si elles sont activées sur ce dépôt, pour signaler un problème ou proposer une amélioration. Précisez votre version de Windows, le mode utilisé et les étapes permettant de reproduire le problème. Ne joignez pas votre dossier `data/`, vos sauvegardes ou un fichier de session.

Les retours pourront orienter les évolutions du catalogue et de l'interface. Aucune fonctionnalité future ni date de sortie n'est annoncée ici.

## Créateur et composants

Créé par **PhOeNiX**.

- Site : [S3curity.info](https://s3curity.info)
- YouTube : [PhOeNiX v8.3](https://www.youtube.com/@phoenixv8.3)

© 2026 PhOeNiX. Tous droits réservés sur les éléments du projet, sous réserve des droits et licences des composants tiers.

Les composants tiers conservent leurs licences respectives. Le fichier **NOTICE.txt** et le dossier **licenses/** font partie de la livraison ; conservez-les avec l'application. Le dossier **docs/** fournit la documentation et les informations de validation.
