# Dexx Impostor — Android project

Première version jouable, conçue pour un seul téléphone et le jeu hors ligne.

## Fonctionnalités du prototype
- Ajout et retrait de joueurs (minimum 3, nombre personnalisable).
- 1 à 3 imposteurs, avec vérification qu'il reste au moins un joueur normal.
- Distribution individuelle : un écran par joueur, puis écran masqué avant de passer le téléphone.
- Banque de mots intégrée, avec références algériennes et catégories variées.
- Choix de catégories, difficulté, révélation de la solution et nouvelle manche.
- Aucun compte, serveur, publicité ou permission réseau.

## Générer l'APK avec Android Studio

Le dossier fourni contient le code de l'application et sa configuration Android. Pour disposer du Gradle Wrapper créé automatiquement par Android Studio :

1. Installer Android Studio et le SDK Android 35.
2. Dans Android Studio, créer un nouveau projet **Empty Views Activity**, nom `Dexx Impostor`, package `com.dexx.impostor`, langage **Java**, minimum SDK **API 23**.
3. Une fois le projet créé, fermer Android Studio.
4. Dans le nouveau projet, remplacer le dossier `app/src/main` par le dossier `app/src/main` fourni ici. Remplacer aussi le fichier `app/build.gradle` par celui fourni ici.
5. Rouvrir le nouveau projet dans Android Studio, laisser Gradle se synchroniser et installer le SDK demandé si nécessaire.
6. Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
7. L'APK debug sera généré dans `app/build/outputs/apk/debug/app-debug.apk`.


## Remarques
- Le dépôt fourni est le projet source Android, pas encore un APK compilé : l'environnement de création ne contient pas le SDK Android/Gradle nécessaires pour compiler et tester un APK ici.
- Le prototype est local et hors ligne. La confidentialité de l'écran dépend toujours du fait que les joueurs ne regardent pas pendant le passage du téléphone.
- La liste des mots est intégrée dans `app/src/main/assets/index.html` et peut être enrichie.

## Générer l'APK sans Android Studio (GitHub Actions)
1. Créer un dépôt GitHub (privé ou public) et y envoyer tout le contenu de ce dossier (avec `.github/`).
2. Onglet **Actions** → workflow **Build APK** (il se lance à chaque push, ou via *Run workflow*).
3. Une fois terminé (~3-5 min), ouvrir l'exécution → section **Artifacts** → télécharger **DexxImpostor-apk** → contient `app-debug.apk`.
4. Sur le téléphone : autoriser l'installation depuis des sources inconnues, puis ouvrir l'APK.
Le workflow installe lui-même Gradle 8.9, le JDK 17 et le SDK Android 35.
