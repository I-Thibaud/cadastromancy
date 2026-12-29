# CADASTROMANCY

Import et mise à jour, dans PostgreSQL/PostGIS, du cadastre non nominatif Etalab et des Documents de Filiation Informatisés (DFI — DGFiP), avec reconstitution de la généalogie des parcelles, spatiale et relationnelle.

**Version** : 2.0.0 — Auteur : Thibaud IDOUX

![Aperçu de CADASTROMANCY](assets/demo.gif)

## 1. Objectifs

- Maintenir à jour les couches **parcelles** et **bâtiments** du cadastre non nominatif Etalab pour les communes suivies.
- Charger les **DFI** pour reconstituer l’historique des parcelles : divisions, assemblages, remaniements et lotissements.
- Reconstruire, lorsque les données le permettent, la **géométrie des parcelles mères** à partir des parcelles filles.
- Fournir une **frise de filiation HTML** par parcelle, exploitable dans QGIS ou un portail cartographique.

## 2. Prérequis

- PostgreSQL 12+ avec l’extension **PostGIS activée dans la base cible**.
- Un utilisateur PostgreSQL autorisé à créer et modifier le schéma, les tables, les vues et les fonctions du projet, ainsi qu’à vider et alimenter les tables cadastre.
- Un accès réseau à `cadastre.data.gouv.fr` pour la mise à jour du cadastre.
- Pour les DFI, une archive ZIP téléchargée depuis le [portail des DFI](https://data.economie.gouv.fr/explore/dataset/documents-de-filiation-informatises-dfi-des-parcelles).
- Windows pour l’exécutable compilé. Sous Linux ou macOS, utiliser Python.
- Python 3.8+ uniquement pour l’installation depuis les sources.

## 3. Installation et lancement

### Option A — Exécutable Windows, recommandée

Aucune installation de Python n’est requise.

1. Télécharger la dernière version depuis la page **Releases** du dépôt.
2. Extraire le ZIP en conservant tout le dossier `CADASTROMANCY/`, notamment `_internal/`, qui ne doit pas être supprimé ni déplacé séparément.
3. Lancer `CADASTROMANCY.exe`.
4. Cliquer sur **Éditer la configuration (.env)**. Si le fichier n’existe pas, accepter sa création à partir du modèle, puis renseigner les paramètres décrits à la section 4.
5. Revenir à l’interface et suivre la section 5.

### Option B — Python, pour modifier le code

1. Cloner le dépôt et ouvrir un terminal à sa racine.
2. Installer les dépendances :

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Copier `config/.env.example` vers `config/.env`, puis renseigner ce dernier.
4. Lancer le diagnostic statique :

   ```bash
   python check_project.py
   ```

   Ce contrôle vérifie notamment la syntaxe, les dépendances et la présence de la configuration. Il ne teste ni la connexion PostgreSQL ni les traitements métier.

5. Lancer l’application :

   ```bash
   python cadastromancy_app.py
   ```

L’initialisation des objets SQL est automatique au lancement, sous réserve des droits PostgreSQL. **PostGIS doit déjà être activé** : l’application ne crée pas cette extension.

## 4. Configuration

Toute la configuration passe par `config/.env`, qui ne doit jamais être versionné ni partagé.

| Mode | Emplacement |
|---|---|
| Exécutable | `CADASTROMANCY/config/.env`, à côté de `CADASTROMANCY.exe` |
| Python | `config/.env`, à la racine du dépôt |

Exemple de contenu :

```ini
DB_USER=votre_utilisateur
DB_PASSWORD=votre_mot_de_passe
DB_HOST=localhost
DB_PORT=5432
DB_NAME=votre_bdd
DB_SCHEMA=ref_cadastre_nn
DEPARTEMENT=29
CODES_COMMUNE=017,040,076,084
```

| Variable | Rôle |
|---|---|
| `DB_USER` / `DB_PASSWORD` | Identifiants PostgreSQL |
| `DB_HOST` / `DB_PORT` | Adresse et port du serveur |
| `DB_NAME` | Base de données cible |
| `DB_SCHEMA` | Schéma dans lequel les objets du projet sont créés |
| `DEPARTEMENT` | Code département sur deux caractères, par exemple `29` |
| `CODES_COMMUNE` | Codes des communes sur trois caractères, séparés par des virgules |

Conserver les zéros initiaux des codes des communes : saisir `017`, et non `17`. Les codes INSEE complets et le code département DFI sont dérivés automatiquement.

## 5. Utilisation

1. Vérifier la configuration avec **Éditer la configuration (.env)**.
2. Pour mettre à jour uniquement le cadastre, laisser le champ **Fichier ZIP** vide.
3. Pour traiter aussi les DFI, télécharger l’archive sur le portail DGFiP, cliquer sur **Parcourir…** et sélectionner le ZIP.
4. Cliquer sur **Lancer la mise à jour** et suivre les messages ainsi que la console.

Si le millésime du cadastre est déjà enregistré, son téléchargement est ignoré. Les DFI sont insérés sans doublon grâce à la contrainte d’unicité prévue. En cas d’alerte sur le format DFI, vérifier le fichier avant d’accepter de continuer.

Les styles QGIS fournis dans `style_qgis/` peuvent être importés dans QGIS pour les couches concernées.

## 6. Limites connues

- **Un seul département par configuration.** Ne pas enchaîner plusieurs départements dans le même schéma en attendant un cumul : le code actuel remplace les tables cadastre lors d’une mise à jour et partage le suivi du millésime. Voir les précautions dans la documentation technique.
- Le format DFI peut évoluer entre deux millésimes DGFiP. Une alerte demande alors une vérification manuelle.
- La reconstruction des géométries mères peut rester partielle si des parcelles filles sont absentes ; le champ `geometrie_partielle` le signale.
- Le nom du géomètre est volontairement écarté du chargement pour préserver l’anonymisation.
- Aucun test automatisé unitaire ou d’intégration n’est fourni. `check_project.py` est un diagnostic, pas une suite de tests.

## 7. Documentation technique et sécurité

Les spécifications, l’architecture, le détail des traitements SQL et DFI, la compilation Windows et le dépannage sont dans **[docs/technique.md](docs/technique.md)**.

Ne jamais versionner `config/.env` ni le dossier `dist/`. Conserver les identifiants hors des sauvegardes et espaces partagés, et publier la distribution via les **Releases** du dépôt.

Programme réalisé en partie à l’aide de l’IA.
