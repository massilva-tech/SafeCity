# safecity

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Détection IA (caméra du téléphone)

Bouton **Détection** dans la barre du bas (tous les rôles) : le téléphone filme, envoie une image toutes les ~1,5 s au
backend (`POST /ingest/phone`) qui l'analyse avec YOLOv8-pose (chute, personne au sol, bagarre, agression, attroupement,
mouvement de foule). Si un incident est détecté, l'alerte part au **service d'authenticité** (onglet « Alertes IA »), qui la
confirme ou la rejette ; l'**administrateur** choisit ensuite le service d'intervention.

- Après avoir récupéré ce dossier : `flutter pub get` (le plugin `camera` a été ajouté).
- Le backend doit tourner avec le module IA (voir `safecity_backend/README.md`, section « Détection IA »).
- Les caméras de surveillance fixes ont été retirées de l'application (écran, carte, onglet admin, `camera_screen.dart`).
