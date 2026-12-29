# Mon Courrier 1.2

Registre du courrier pour Android et navigateur : courriers arrivés et partis, numérotation automatique, statuts, recherche, rapports, export CSV, sauvegarde JSON et personnalisation complète. L’application fonctionne **hors ligne** et propose une **synchronisation Supabase optionnelle** pour partager un même registre entre plusieurs appareils.

## Téléchargements

- **APK Android** : [Mon_Courrier.apk](Mon_Courrier.apk)
- **Version web HTML** : [Mon_Courrier.html](Mon_Courrier.html)
- **Guide PDF** : [Mon_Courrier_Manuel.pdf](Mon_Courrier_Manuel.pdf)
- **Guide Word** : [Mon_Courrier_Manuel.docx](Mon_Courrier_Manuel.docx)

## Page du projet

La page de présentation et de téléchargement est publiée avec GitHub Pages depuis la branche `main` : https://issatenor2023-ui.github.io/mon-courrier/

## Synchronisation Supabase

Dans **Réglages → ☁ Synchronisation Supabase**, saisissez un code de registre et un code d’accès (4 caractères minimum), puis appuyez sur **Créer / ouvrir le registre**. Le bouton **🔑 Changer le code d’accès** permet de modifier le code d’accès du registre depuis l’application. Sur un autre appareil, saisissez le même code et le même code d’accès pour retrouver les mêmes courriers. Sans réseau, les données restent sur le téléphone et sont envoyées au retour de la connexion.

## Sécurité et confidentialité

L’application garde les données en local sur le téléphone. La synchronisation est optionnelle et protégée par le code d’accès du registre, chiffré côté serveur. Le navigateur ou l’APK n’utilise que la clé publique Supabase ; aucune clé secrète n’est intégrée. Utilisez aussi la sauvegarde JSON dans Réglages pour conserver une copie.

**Idrissdev 2027 · Editbyidriss2027**
