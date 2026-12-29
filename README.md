# Mon Courrier 1.3

Registre du courrier pour Android et navigateur : courriers arrivés et partis, numérotation automatique, statuts, recherche, rapports, export CSV, sauvegarde JSON et personnalisation complète. L’application fonctionne **hors ligne** et propose deux modes de synchronisation : **Supabase en ligne** ou **serveur SQL sur votre PC Windows**.

## Téléchargements

- **APK Android** : [Mon_Courrier.apk](Mon_Courrier.apk)
- **Version web HTML** : [Mon_Courrier.html](Mon_Courrier.html)
- **Serveur SQL pour Windows** : [Mon_Courrier_Serveur_PC_v1.0.zip](Mon_Courrier_Serveur_PC_v1.0.zip)
- **Guide PDF** : [Mon_Courrier_Manuel.pdf](Mon_Courrier_Manuel.pdf)
- **Guide Word** : [Mon_Courrier_Manuel.docx](Mon_Courrier_Manuel.docx)

## Page du projet

https://issatenor2023-ui.github.io/mon-courrier/

## Synchronisation Supabase ou serveur PC

Dans **Réglages → ☁ Synchronisation des appareils**, choisissez **Supabase en ligne** ou **Serveur SQL sur mon PC**. Saisissez un code de registre et un code d’accès (4 caractères minimum), puis appuyez sur **Créer / ouvrir le registre**. Sur un autre appareil, reprenez le même code et le même code d’accès.

Pour le mode PC, décompressez le ZIP Windows et double-cliquez sur **Demarrer_Mon_Courrier_PC.bat**. Le serveur affiche une adresse Wi-Fi (192.168.x.x) et, si Tailscale est actif, une adresse distante (100.x.x.x). La base SQL est dans **data/mon_courrier.sqlite** et les sauvegardes quotidiennes dans **sauvegardes/**.

Le bouton **🔑 Changer le code d’accès** fonctionne dans les deux modes. Sans réseau ou PC éteint, les données restent sur le téléphone et sont envoyées au retour.

## Sécurité et confidentialité

L’application garde les données en local sur le téléphone. La synchronisation est optionnelle et protégée par le code d’accès du registre. En mode Supabase, le navigateur ou l’APK n’utilise que la clé publique ; en mode PC, le serveur reste sur votre réseau local ou Tailscale. Utilisez aussi la sauvegarde JSON dans Réglages pour conserver une copie.

**Idrissdev 2027 · Editbyidriss2027**
