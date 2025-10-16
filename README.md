# Photo Gallery - Application Mobile

Une application de galerie photo développée avec Ionic 8 et Angular 20.

## Fonctionnalités

- 📸 Prendre des photos avec l'appareil photo
- 🖼️ Afficher les photos dans une galerie
- 🔍 Visualiser les détails des photos
- 📂 Gérer le stockage local des images
- 📱 Interface utilisateur réactive et moderne

## Prérequis

- Node.js 18+
- npm 9+
- Ionic CLI 8+
- Capacitor (inclus dans les dépendances)
- Un appareil mobile ou un émulateur pour le test

## Installation

1. **Cloner le dépôt**
   ```bash
   git clone [URL_DU_DEPOT]
   cd photo-gallery
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   ```

3. **Installer les dépendances Capacitor (Android/iOS)**
   ```bash
   npx cap add android
   # ou
   npx cap add ios
   ```

## Développement

- **Démarrer le serveur de développement**
  ```bash
  ionic serve
  ```

- **Construire l'application**
  ```bash
  ionic build
  ```

- **Synchroniser avec les plateformes natives**
  ```bash
  npx cap sync
  ```

- **Ouvrir dans Android Studio / Xcode**
  ```bash
  npx cap open android
  # ou
  npx cap open ios
  ```

## Structure du projet

- `src/app/` - Code source de l'application
  - `pages/` - Composants de page
  - `services/` - Services pour la logique métier
  - `models/` - Interfaces et modèles TypeScript
  - `theme/` - Variables globales et thème

## Technologies utilisées

- Ionic 8
- Angular 20
- Capacitor
- TypeScript
- SCSS

## Licence

MIT
