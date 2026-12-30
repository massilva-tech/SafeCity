# SafeCity
**SafeCity** est une application de signalement et de sécurité urbaine. Les citoyens signalent des problèmes dans leur ville (éclairage, déchets, eau, gaz, sécurité, route), et une **détection par IA** repère automatiquement certains incidents à partir de la caméra d'un téléphone.

> Principe : **l'IA propose, un agent vérifie, l'administration décide.**

## Fonctionnalités

- **Carte** des alertes (OpenStreetMap) avec filtres par catégorie
- **Signalement citoyen** : photo, catégorie, description et position GPS
- **Confirmation** par les voisins (« je vois aussi ce problème »)
- **Détection par IA** avec la caméra du téléphone
- **Circuit de traitement** : vérification, puis mobilisation d'un service d'intervention
- **Notifications** et suivi de chaque alerte
- **Trois rôles** : citoyen, service d'authenticité, administrateur
- **Statistiques**, dont le taux de faux positifs de l'IA

## Cycle de vie d'une alerte

```
nouveau (à vérifier) ──► valide ──► enCours ──► resolu
        │   service d'authenticité   administrateur
        └──► rejete (faux positif, doublon…, avec un motif obligatoire)
```

Les droits sont appliqués **par le serveur**, pas seulement par l'application. Le détail est dans [`safecity_backend/README.md`](safecity_backend/README.md).

## Détection par IA

```
Application Flutter ──(HTTP POST, JSON)──► API FastAPI ──► YOLOv8-pose + règles ──► alerte « Nouveau »
     caméra du téléphone                    /ingest/phone
```

1. Le téléphone envoie une image environ toutes les **1,5 seconde**, avec sa position GPS.
2. **YOLOv8-pose** repère les personnes et les points de leur corps.
3. Des règles analysent les postures et les mouvements.
4. Sont détectés : **chute, personne au sol, bagarre possible, agression possible, attroupement, mouvement de foule suspect**.
5. Une alerte n'est créée que si la **confiance atteint 60 %**, et après confirmation sur **2 images** (sauf pour une chute).
6. Une détection proche (moins de **150 m**) d'une alerte existante est regroupée avec elle.

La détection s'appuie sur le modèle **YOLOv8-pose**, complété par des règles d'analyse propres au projet (postures, mouvements, regroupement des détections). Les alertes sont des **suspicions** : la décision finale reste humaine, ce qui limite les fausses alertes.

## Technologies

| Partie | Outil |
|---|---|
| Application | Flutter (Dart), `provider`, `go_router`, `flutter_map`, `camera`, `geolocator` |
| Serveur | Python, FastAPI, Uvicorn |
| IA | YOLOv8-pose (Ultralytics, PyTorch) |
| Base de données | SQLite en local, Firebase Firestore en option (production) |
| Authentification | Jetons JWT, mots de passe hachés (scrypt) |
| Carte | OpenStreetMap |

## Structure du projet

```
SafeCity/
├── safecity_backend/   # API FastAPI, détection IA (app/detector.py), tests
└── safecity_run/       # Application Flutter
```

## Installation

### Prérequis

- Python 3.12 ou 3.13
- Flutter SDK (vérifier avec `flutter doctor`)
- Pour un téléphone : un appareil Android sur le **même Wi-Fi** que le PC

### 1. Lancer le serveur

```bash
cd safecity_backend
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS
pip install -r requirements.txt   # long : PyTorch est lourd
python seed.py                    # comptes et alertes de démonstration
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Documentation interactive de l'API : <http://localhost:8000/docs>

> Le modèle `yolov8s-pose.pt` est fourni dans le dossier. S'il manque, il est téléchargé au premier lancement.

### 2. Lancer l'application

Dans un second terminal :

```bash
cd safecity_run
flutter pub get
flutter run -d windows --dart-define=API_URL=http://127.0.0.1:8000
```

| Appareil | Valeur de `API_URL` |
|---|---|
| Windows, navigateur | `http://127.0.0.1:8000` |
| Émulateur Android | `http://10.0.2.2:8000` (valeur par défaut) |
| Vrai téléphone | `http://<IPv4 du PC>:8000` (commande `ipconfig`) |

L'adresse du serveur peut aussi être changée sur l'écran de connexion (bouton « modifier »).

### Comptes de démonstration

Créés par `seed.py`. **Mots de passe de démo uniquement, à changer en production.**

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Citoyen | citoyen@safecity.dz | Citoyen123 |
| Service d'authenticité | verif@safecity.dz | Verif123 |
| Administrateur | admin@safecity.dz | Admin123 |

## Tester la détection

**Avec un téléphone :** compte citoyen → onglet **Détection** → autoriser la caméra → **Démarrer**. Puis compte authenticité → **Alertes IA** → confirmer, et compte administrateur → mobiliser un service.

**Sur PC, sans caméra :** simule le téléphone avec la page de test de l'API.

1. Ouvre <http://127.0.0.1:8000/docs>.
2. `POST /auth/login` avec un compte de démo, copie le `token`, puis clique sur **Authorize**.
3. Ouvre `POST /ingest/phone` → **Try it out** → champ `frame` : une photo ; renseigne la latitude et la longitude.
4. Personne **debout** : `"detected": false`.
5. Personne **allongée** (vue de côté, corps entier), envoyée **deux fois** à moins de 20 secondes d'écart : `"detected": true`.

Pour créer une nouvelle alerte pendant les tests, change la latitude (sinon elle est regroupée avec la précédente).

### Tests automatiques

```bash
cd safecity_backend
pip install -r requirements-dev.txt
python -m pytest -q
```

## Évolutions prévues

- Modèle entraîné sur des vidéos d'incidents
- Analyse d'un flux vidéo continu
- Hébergement en ligne avec HTTPS (le mode Firestore est déjà prévu)
- Notifications en temps réel
