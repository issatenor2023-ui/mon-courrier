# Mon Courrier 1.4

Registre du courrier pour Android et navigateur : courriers arrivés et partis, numérotation automatique, statuts, recherche, rapports, export CSV, sauvegarde JSON et personnalisation complète. L’application fonctionne **hors ligne** et propose trois modes de synchronisation : **Firebase en ligne (simple)**, **Supabase en ligne** ou **serveur SQL sur votre PC Windows**.

## Téléchargements

- **APK Android** : [Mon_Courrier.apk](Mon_Courrier.apk) — version 1.4
- **Version web HTML** : [Mon_Courrier.html](Mon_Courrier.html)
- **Règles Firebase** : [Mon_Courrier_Firebase_Regles.json](Mon_Courrier_Firebase_Regles.json)
- **Serveur SQL pour Windows** : [Mon_Courrier_Serveur_PC_v1.0.zip](Mon_Courrier_Serveur_PC_v1.0.zip) — option avancée
- **Guide PDF** : [Mon_Courrier_Manuel.pdf](Mon_Courrier_Manuel.pdf)
- **Guide Word** : [Mon_Courrier_Manuel.docx](Mon_Courrier_Manuel.docx)

## Page du projet

https://issatenor2023-ui.github.io/mon-courrier/

## Synchronisation Firebase (conseillée)

Dans la console Firebase, ouvrez **Realtime Database → Règles** et publiez le contenu de **Mon_Courrier_Firebase_Regles.json**. Dans Mon Courrier, ouvrez **Réglages → ☁ Synchronisation des appareils**, choisissez **Firebase en ligne (simple)**, saisissez un code de registre et un code d’accès (4 caractères minimum), puis appuyez sur **Créer / ouvrir le registre**. Sur un autre appareil, reprenez le même code de registre et le même code d’accès.

La base utilise uniquement le dossier **mon_courrier**. Le code d’accès est stocké sous forme d’empreinte SHA-256, pas en clair. Ces règles conviennent à un essai ; pour des données très sensibles, une authentification Firebase pourra être ajoutée dans une version ultérieure.

## Supabase ou serveur PC

Les modes **Supabase en ligne** et **Serveur SQL sur mon PC** restent disponibles dans la liste. Pour le mode PC, décompressez le ZIP Windows et double-cliquez sur **Demarrer_Mon_Courrier_PC.bat**. Le serveur affiche une adresse Wi-Fi (192.168.x.x) et, si Tailscale est actif, une adresse distante (100.x.x.x). La base SQL est dans **data/mon_courrier.sqlite** et les sauvegardes quotidiennes dans **sauvegardes/**.

Sans réseau ou sans PC, les données restent sur le téléphone et sont envoyées au retour. Le bouton **🔑 Changer le code d’accès** fonctionne dans les trois modes.

**Idrissdev 2027 · Editbyidriss2027**
