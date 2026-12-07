# Fichier vannes auto

Appli web pour retrouver sur le terrain les **vannes automatiques**, **échangeurs** et **soupapes** d'une unité. Pour chaque vanne, tu as l'emplacement, la photo, la position sur manque d'air et l'extrait du P&ID. Tu peux aussi garder les **plans P&ID en PDF**.

> **Ce dépôt ne contient aucune donnée d'unité.**
> Les unités, les sections, les produits, les fiches et les photos arrivent par une **sauvegarde** (un fichier `.zip`) que l'on se transmet entre collègues. Cette sauvegarde ne doit **jamais** être mise sur GitHub : n'envoie dans ce dépôt que les 12 fichiers listés en bas de cette page.

---

## 1. Mettre l'appli en ligne (une seule fois)

1. Crée un dépôt **public** sur GitHub (par exemple `fichier-vannes`) et envoie-y les 12 fichiers listés en bas de cette page, tous à la racine, sans dossier.
2. Va dans **Settings › Pages**.
3. Dans **Source**, choisis **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistre.
4. Au bout d'une minute environ, l'adresse de l'appli s'affiche, du type `https://ton-compte.github.io/fichier-vannes/`. C'est ce lien que tu envoies à tes collègues.

## 2. Installer l'appli sur son téléphone

**Sur iPhone, fais-le avant d'importer la sauvegarde.** Sinon Safari peut effacer les données si tu n'ouvres pas le site pendant quelques jours. Et les données importées dans Safari ne se retrouvent pas dans l'appli de l'écran d'accueil.

- **iPhone** : ouvre le lien dans **Safari**, puis touche **Partager › Sur l'écran d'accueil**. Ouvre ensuite l'appli depuis son icône « Vannes auto ».
- **Android** : ouvre le lien dans **Chrome**, puis **⋮ › Installer l'application** (ou **Ajouter à l'écran d'accueil**).

## 3. Importer la sauvegarde

1. Enregistre le fichier `.zip` reçu dans le téléphone (app Fichiers, Drive…).
2. Dans l'appli, touche **Sauvegarde › Choisir le fichier .zip**.
3. Si tu as déjà des fiches sur le téléphone, choisis :
   - **Fusionner** : garde la version la plus récente de chaque fiche. Tes modifs (emplacements, photos) sont conservées si elles sont plus récentes.
   - **Tout remplacer** : efface les fiches et photos du téléphone et met celles de la sauvegarde.

Dans les deux cas, tes plans PDF sont conservés.

## 4. Utilisation

- **Vannes** : l'emplacement s'affiche en premier, dans la liste comme dans la fiche. Le bouton **Modifier l'emplacement** permet de le corriger directement sur le terrain. Le filtre **Sans emplacement** montre ce qu'il reste à renseigner, et le compteur de chaque unité (par exemple 📍 120 / 410) suit l'avancement.
- **Échangeurs** : le produit côté calandre et côté faisceaux, et les relevés de températures.
- **Soupapes** : tape le repère d'un équipement pour voir ses soupapes et leur tarage.
- **Lignes** : bouton **Lignes** en haut. Pour revenir aux vannes, touche l'onglet « Lignes ✕ ».
- **Plans** : bouton **Plans › Ajouter**. Choisis le PDF, l'unité et la section ou le n° du P&ID. Le bouton **P&ID complet** apparaît ensuite dans toutes les fiches de cette section. Les plans s'ouvrent dans l'appli, avec le zoom + / −. Le bouton ↗ les ouvre avec le lecteur PDF du téléphone.

## 5. Exporter et partager une sauvegarde

**Sauvegarde › Préparer la sauvegarde**, puis **Envoyer ou enregistrer** (WhatsApp, Fichiers, mail…) ou **Télécharger**.

- Coche **Inclure mes plans PDF** pour une sauvegarde perso complète. Laisse la case décochée pour un fichier plus léger à envoyer.
- La sauvegarde complète avec les photos peut peser une centaine de Mo : passe plutôt par WhatsApp, Drive ou une clé USB que par mail.

## Bon à savoir

- **Tout reste sur le téléphone.** L'appli n'envoie rien sur internet. Il n'y a pas de compte et pas de serveur.
- **Pas de synchronisation.** Une modif faite sur un téléphone reste sur ce téléphone. Pour la partager, exporte une sauvegarde et envoie-la.
- **Navigation privée** : les données ne sont pas gardées. Utilise une fenêtre normale ou l'appli installée.
- **Changer de téléphone** : exporte une sauvegarde avec les plans PDF, puis importe-la sur le nouveau.
- **Les fiches sont des repères de terrain.** Les P&ID, les consignes de l'unité et les FDS font foi.

## Contenu du dépôt (12 fichiers, tous à la racine)

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli complète (sans aucune donnée) |
| `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png` | Installation sur l'écran d'accueil |
| `jszip.min.js` | Lecture et écriture des sauvegardes `.zip` ([JSZip](https://stuk.github.io/jszip/), licence MIT) |
| `pdf.min.mjs`, `pdf.worker.min.mjs`, `jbig2.wasm`, `openjpeg.wasm`, `qcms_bg.wasm` | Affichage des plans PDF ([pdf.js](https://mozilla.github.io/pdf.js/), licence Apache 2.0) |
| `README.md` | Cette page |
