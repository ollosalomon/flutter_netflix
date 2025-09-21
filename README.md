# Flutter Netflix

Il s'agit d'une application simple inspirée de Netflix, avec un logo, une animation de lancement, et une page d'accueil basique.

## Fonctionnalités principales

- Écran de lancement avec animation Lottie personnalisée (animation Netflix).
- Page d'accueil simple affichant un titre.
- Intégration d'un logo dans les assets.

## Capture d'écran / Animation

L'application démarre avec une animation Lottie située dans `assets/lotties/netflix.json` qui s'affiche pendant quelques secondes avant d'accéder à la page d'accueil.

## Installation

### Prérequis

- Installer Flutter SDK : [https://flutter.dev/docs/get-started/install](https://flutter.dev/docs/get-started/install)
- Avoir un éditeur de code compatible (ex : Visual Studio Code, Android Studio)
- Un émulateur ou un appareil physique pour exécuter l'application

### Installation des dépendances

Dans le terminal, à la racine du projet, exécutez :

```bash
flutter pub get
```

### Lancement de l'application

Pour lancer l'application sur un émulateur ou un appareil connecté, utilisez :

```bash
flutter run
```

## Structure du projet

- `lib/main.dart` : Point d'entrée de l'application.
- `lib/pages/loading_page.dart` : Page de lancement avec animation Lottie.
- `lib/pages/home_page.dart` : Page d'accueil simple.
- `assets/` : Contient les images, logos et animations Lottie utilisées dans l'application.

## Technologies utilisées

- Flutter
- Dart
- Lottie pour Flutter (animation)

## Contribution

Ce projet est en cours de développement. Toute contribution est la bienvenue, n'hésitez pas à proposer des améliorations ou des fonctionnalités.

## Licence

Ce projet est libre d'utilisation. Vous pouvez le modifier et le distribuer selon vos besoins.

## Ressources utiles

- Documentation Flutter : [https://flutter.dev/docs](https://flutter.dev/docs)
- Tutoriels Flutter : [https://flutter.dev/docs/codelabs](https://flutter.dev/docs/codelabs)
- Lottie pour Flutter : [https://pub.dev/packages/lottie](https://pub.dev/packages/lottie)
