# CADASTROMANCY — Spécifications et mode opératoire technique

Ce document complète le [README](../README.md). Il décrit l’architecture réelle du dépôt, les traitements appliqués à PostgreSQL/PostGIS et les opérations de maintenance. Version documentée : 2.0.0.

## 1. Architecture du dépôt

```text
CADASTROMANCY/
├── cadastromancy_app.py      # Configuration, connexions et orchestration des traitements
├── postgres_setup.py         # Création des objets SQL et fonctions PL/pgSQL
├── ui_cadastromancy.py       # Interface tkinter et appel à main()
├── check_project.py          # Diagnostic statique du projet
├── build_exe.py              # Compilation Windows et génération de la distribution
├── version.py                # Métadonnées de version
├── requirements.txt          # Dépendances Python
├── assets/
│   ├── cadastromancy.ico
│   ├── cadastromancy.svg
│   └── demo.gif
├── config/
│   ├── .env.example          # Modèle versionné
│   └── .env                  # Configuration locale, ignorée par Git
├── docs/
│   └── technique.md
└── style_qgis/
    ├── dfi.qml
    └── vw_parcelle_filiation.qml
```

La distribution générée par `build_exe.py` est placée dans `dist/CADASTROMANCY/` :

```text
dist/CADASTROMANCY/
├── CADASTROMANCY.exe
├── _internal/                 # Dépendances Python et DLL, indispensables
├── installer.bat              # Raccourci facultatif
├── config/
│   └── .env.example
├── README_COMPILATION.txt
└── manifest_distribution.json
```

Les dossiers `dist/` et `build/` sont ignorés par Git.

## 2. Rôle des composants

| Composant | Rôle |
|---|---|
| `cadastromancy_app.py` | Charge la configuration, teste la connexion, initialise le schéma, met à jour le cadastre et orchestre le chargement DFI. |
| `postgres_setup.py` | Crée les tables, vues, contraintes, index et fonctions SQL nécessaires. |
| `ui_cadastromancy.py` | Affiche la fenêtre tkinter, édite le `.env`, sélectionne le ZIP DFI et appelle `main(txt_dfi)`. |
| `check_project.py` | Contrôle la structure, la syntaxe Python, certaines dépendances, les imports et la présence de la configuration. |
| `build_exe.py` | Génère l’exécutable Windows avec PyInstaller en mode `--onedir` et les fichiers de distribution. |
| `version.py` | Fournit le numéro de version et les métadonnées réutilisés par la compilation. |

`check_project.py` ne teste pas la connexion à PostgreSQL, les privilèges, PostGIS, les téléchargements ou les traitements SQL. Il ne remplace pas une recette sur une base de test.

## 3. Chemins et configuration

### Emplacement du projet

- En script Python, le dossier du projet est celui qui contient `cadastromancy_app.py`.
- Avec l’exe PyInstaller, le dossier du projet est celui qui contient `CADASTROMANCY.exe`.
- Dans les deux cas, la configuration attendue est `config/.env` sous ce dossier.

### Variables obligatoires

`DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_SCHEMA`, `DEPARTEMENT` et `CODES_COMMUNE`.

Pour `DEPARTEMENT=29` et `CODES_COMMUNE=017,040` :

- le code département DFI dérivé est `290` ;
- les codes des communes conservés sont `017` et `040` ;
- les codes INSEE utilisés pour filtrer le cadastre sont `29017` et `29040`.

### Fichiers temporaires

Les téléchargements et fichiers DFI intermédiaires sont placés dans :

```text
<répertoire temporaire système>/cadastromancy_telechargement/
```

Sous Windows, il s’agit généralement d’un sous-dossier de `%TEMP%`. Ce répertoire n’est pas vidé automatiquement. Il ne faut pas le confondre avec un éventuel dossier `telechargement/` présent à la racine du dépôt.

## 4. Mode opératoire d’installation

1. Créer ou choisir la base PostgreSQL cible.
2. Activer PostGIS dans cette base si ce n’est pas déjà fait. Cette opération peut nécessiter un administrateur PostgreSQL :

   ```sql
   CREATE EXTENSION IF NOT EXISTS postgis;
   ```

3. Copier [`config/.env.example`](../config/.env.example) vers `config/.env` et renseigner toutes les variables obligatoires.
4. Vérifier que l’utilisateur PostgreSQL peut créer les objets du schéma et modifier les données. Une sauvegarde de la base est recommandée avant une première utilisation en production.
5. Lancer l’exe ou `python cadastromancy_app.py`.
6. Contrôler les messages de la console et les tables créées dans le schéma configuré.
7. Importer si nécessaire les styles `.qml` fournis dans `style_qgis/` dans QGIS.

## 5. Objets PostgreSQL/PostGIS

### Schéma de base

- table `date_maj` : suivi du millésime cadastre ;
- tables `parcelles` et `batiments` ;
- vues matérialisées `mvw_parcelles` et `mvw_batiments`.

### Schéma DFI et filiation

- table `dfi` : documents et lots de filiation ;
- table `dfi_lien` : liens entre lots DFI et parcelles ;
- vue `vw_parcelles_filiation` : parcelles enrichies du HTML de filiation ;
- contrainte `dfi_unique` sur `(dep, code_commune, prefixe_section, id_dfi, n_lot_dfi, type)` ;
- fonctions `dfi_preparer_liens()`, `dfi_typer_statut()`, `dfi_assembler_parcelles(boolean)` et `dfi_html_filiation(text)`.

L’initialisation est tentée au lancement. Selon l’objet, le code utilise `IF NOT EXISTS` ou `CREATE OR REPLACE`. Cette automatisation ne dispense ni des privilèges PostgreSQL ni de l’activation préalable de PostGIS.

## 6. Détail des traitements

### 6.1 Cadastre non nominatif Etalab

1. La page `https://cadastre.data.gouv.fr/data/etalab-cadastre/` est analysée pour détecter les dates de millésime dans les liens. La date maximale est retenue.
2. La table `date_maj` du schéma configuré est consultée pour savoir si ce millésime est déjà enregistré.
3. Si une mise à jour est nécessaire, les fichiers suivants sont téléchargés depuis le répertoire `latest` :
   - `cadastre-<dep>-batiments.json.gz` ;
   - `cadastre-<dep>-parcelles.json.gz`.
4. Chaque archive gzip est décompressée dans le répertoire temporaire.
5. Le GeoJSON est lu avec GeoPandas, puis filtré sur les codes INSEE dérivés de `DEPARTEMENT` et `CODES_COMMUNE`.
6. Les géométries sont reprojetées en Lambert 93 (`EPSG:2154`).
7. La table cible est vidée avec `TRUNCATE ... RESTART IDENTITY`, puis les nouvelles données sont ajoutées.
8. La vue matérialisée correspondante est actualisée avec `REFRESH MATERIALIZED VIEW`.
9. Si les deux téléchargements ont abouti, le millésime est enregistré dans `date_maj`.

**Conséquence importante :** une mise à jour remplace le contenu des tables `parcelles` et `batiments` du schéma configuré. Une sauvegarde est recommandée avant exploitation en production.

### 6.2 Documents de Filiation Informatisés

1. L’utilisateur sélectionne une archive ZIP locale ; aucune URL DFI n’est appelée par le traitement.
2. Le code recherche dans l’archive un fichier dont le nom contient `dep<code_dfi>`, par exemple `dep290`.
3. Les cas d’un ZIP imbriqué, d’un fichier gzip ou d’un fichier texte sont pris en compte pour obtenir le fichier DFI brut.
4. Un échantillon des premières lignes est contrôlé. En cas de format inattendu, une boîte de dialogue demande confirmation avant de poursuivre.
5. Le fichier brut, lu en `latin-1`, est normalisé en UTF-8. Les parcelles variables sont regroupées dans une dernière colonne.
6. Le fichier nettoyé contient **11 colonnes** : 10 colonnes de métadonnées et la colonne `parcelles`.
7. Les lignes sont filtrées sur le département DFI et les codes des communes configurés.
8. Les colonnes `geometre` et `xnumx` sont lues pour respecter le format, puis écartées avant insertion. Les espaces des listes de parcelles sont supprimés et les listes vides deviennent `NULL`.
9. L’insertion est effectuée par lots de 1 000 lignes avec `INSERT ... ON CONFLICT DO NOTHING`, en utilisant la contrainte `dfi_unique`.
10. Les traitements SQL enchaînent ensuite :
    - `dfi_preparer_liens()` : reconstruction de la table des liens ;
    - `dfi_typer_statut()` : qualification des filiations ;
    - `dfi_assembler_parcelles(false)` : reconstruction des géométries mères, y compris le marquage des géométries partielles.

Structure attendue après normalisation :

```text
dep;code_commune;prefixe_section;id_dfi;nature_dfi;date_valide_dfi;geometre;xnumx;n_lot_dfi;type;parcelles
```

### 6.3 Limitation multi-département

Une configuration `.env` correspond à un département. **Le code actuel ne prend pas en charge le cumul de plusieurs départements dans un même schéma.**

Changer `DEPARTEMENT` puis relancer dans le même schéma ne constitue pas une procédure de cumul :

- les tables cadastre sont vidées (`TRUNCATE`) lors d’une mise à jour ;
- le suivi `date_maj` est partagé dans le schéma ;
- les données DFI et cadastre peuvent donc ne plus représenter le même territoire.

Pour conserver plusieurs territoires, il faut actuellement prévoir des bases ou schémas distincts et valider cette organisation sur une base de test. Un vrai multi-département dans un même schéma nécessite une évolution du code, notamment du suivi des millésimes et de la stratégie de remplacement des tables.

## 7. Compilation Windows

Dans l’environnement Python utilisé pour le projet :

```bash
python -m pip install -r requirements.txt
python build_exe.py
```

`build_exe.py` vérifie PyInstaller et l’installe si nécessaire. Le résultat est généré dans `dist/CADASTROMANCY/` en mode `--onedir` : il faut distribuer le dossier complet, pas seulement le fichier exe.

Points d’attention :

- Les dépendances chargées dynamiquement par GeoPandas ou ses moteurs spatiaux doivent être embarquées explicitement avec `--collect-all=...` dans `build_exe.py` et déclarées dans `requirements.txt`.
- Le script exclut `fiona` pour éviter d’embarquer deux moteurs GDAL concurrents avec `pyogrio`.
- Toute nouvelle dépendance native doit être testée dans l’exe, pas seulement en script Python.
- `installer.bat` est facultatif. Son contrôle de présence de `psql` peut bloquer inutilement si PostgreSQL est distant : l’application elle-même n’utilise pas `psql`.
- Ne pas versionner `dist/` ; publier le ZIP de distribution via les Releases.

## 8. Dépannage

| Symptôme | Piste de résolution |
|---|---|
| `config/.env` introuvable | Vérifier son emplacement : dans `config/` à côté de l’exe, ou dans `config/` à la racine du dépôt en Python. Contrôler aussi les variables obligatoires. |
| Erreur de connexion PostgreSQL | Vérifier `DB_HOST`, `DB_PORT`, `DB_NAME`, les identifiants, le pare-feu et le démarrage du serveur. `check_project.py` ne teste pas cette connexion. |
| Erreur liée à `geometry` ou PostGIS | Vérifier que PostGIS est activé dans la base cible et que l’utilisateur peut créer les objets spatiaux. |
| `ModuleNotFoundError` dans l’exe | Installer le paquet dans l’environnement de compilation, l’ajouter à `requirements.txt` et, si nécessaire, à `build_exe.py` avec `--collect-all`. |
| DLL GDAL, GEOS, PROJ ou psycopg2 introuvable | Rester en `--onedir`, vérifier l’antivirus et éviter la coexistence de plusieurs moteurs GDAL, notamment `fiona` et `pyogrio`. |
| Le script fonctionne mais pas l’exe sur la même machine | Vérifier avec `python -c "import sys; print(sys.executable)"` que l’installation des paquets, les tests et la compilation utilisent le même interpréteur. |
| Alerte de format DFI | Examiner les premières lignes du fichier brut et comparer leur structure à la section 6.2. Ne pas continuer sans avoir validé le format. |
| Les données ne correspondent plus au territoire attendu | Vérifier `DEPARTEMENT`, `CODES_COMMUNE`, `DB_SCHEMA` et la limitation multi-département de la section 6.3. |

## 9. Sécurité et recette

- Ne jamais versionner ou partager `config/.env` : il contient les identifiants PostgreSQL en clair.
- Ne pas placer ce fichier dans des sauvegardes publiques ou des espaces partagés.
- Ne pas versionner `dist/`, `build/` ou les fichiers générés par PyInstaller.
- Tester toute évolution sur une base jetable ou une sauvegarde restaurée, car les traitements modifient les tables et peuvent les vider (`TRUNCATE`).
- Aucun test automatisé unitaire ou d’intégration n’est fourni. Une recette doit vérifier au minimum la connexion, la création des objets, le filtrage communal, le chargement DFI et la reconstruction des géométries.
