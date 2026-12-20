<img src="logo/mim-pdf.svg" alt="Mim, le chat de Mim PDF" width="96" align="right">

# Mim PDF : documentation complète du projet

> État au 20 décembre 2026 : version Windows **1.0.72**, 27 évolutions (pull requests #1 à #27) intégrées.
> Pour une prise en main rapide, voir aussi [LISEZMOI.md](LISEZMOI.md).

## Sommaire

1. [Présentation](#1-présentation)
2. [Où trouver Mim PDF](#2-où-trouver-mim-pdf)
3. [Installation](#3-installation)
4. [Fonctionnalités](#4-fonctionnalités)
5. [Confidentialité : ce qui reste sur l'ordinateur](#5-confidentialité--ce-qui-reste-sur-lordinateur)
6. [Architecture technique](#6-architecture-technique)
7. [Organisation du dépôt](#7-organisation-du-dépôt)
8. [Développer, tester, publier](#8-développer-tester-publier)
9. [Historique des versions](#9-historique-des-versions)
10. [Décisions du projet](#10-décisions-du-projet)
11. [Limites connues](#11-limites-connues)
12. [Pistes pour la suite](#12-pistes-pour-la-suite)
13. [Licence et briques libres](#13-licence-et-briques-libres)

---

## 1. Présentation

**Mim PDF** est un logiciel libre et gratuit pour **lire, annoter, modifier, signer, convertir, résumer et traduire** des documents PDF.

- **Objectif** : un outil libre utilisé au quotidien, aussi complet ou plus que Nitro PDF Pro (payant).
- **Principe** : tout se passe sur l'appareil de l'utilisateur. Aucun PDF n'est envoyé sur Internet, aucun abonnement, aucun compte.
- **Une seule base de code** pour trois usages : le site web, l'application Windows et l'application Android.
- **Nom et logo** : « Mim PDF », avec un chat dessiné pour le projet (dessin original, `logo/mim-pdf.svg`).
- **Propriétaire** : Damien Boucher (compte GitHub `Damien76690`).
- **Dépôt** : https://github.com/Damien76690/lecteur-pdf (public, branche `main`, licence AGPL-3.0).

---

## 2. Où trouver Mim PDF

| Support | Adresse | Mise à jour |
|---|---|---|
| Site web (navigateur) | https://lecteur-pdf-libre.vercel.app | Republié à la demande (voir §8.4) |
| Windows (installateur) | [MimPDF-installation.exe](https://github.com/Damien76690/lecteur-pdf/releases/latest/download/MimPDF-installation.exe) | Automatique (démarrage puis toutes les 6 h) |
| Windows (portable) | [MimPDF-portable.zip](https://github.com/Damien76690/lecteur-pdf/releases/latest/download/MimPDF-portable.zip) | Manuelle |
| Android (Pixel, Samsung…) | Installé depuis le site avec Chrome | Automatique |
| Toutes les versions | https://github.com/Damien76690/lecteur-pdf/releases | — |

---

## 3. Installation

### 3.1 Windows

1. Télécharger **MimPDF-installation.exe** (lien ci-dessus, environ 23 Mo).
2. Double-cliquer. Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires**, puis **Exécuter quand même** (le programme n'est pas encore signé numériquement).
3. Suivre les étapes. Aucun droit administrateur n'est demandé.
4. Lancer **Mim PDF** depuis le menu Démarrer ou l'icône du Bureau.

Bon à savoir :

- **Ouvrir un PDF avec Mim PDF** : clic droit sur le fichier, **Ouvrir avec**, **Mim PDF**. Si Mim PDF est déjà ouvert, le PDF arrive dans la fenêtre existante (nouvel onglet).
- L'installation **ne change pas** le lecteur PDF par défaut. Pour l'utiliser à chaque double-clic : **Ouvrir avec**, **Choisir une autre application**, **Mim PDF**, **Toujours**.
- **Mises à jour** : téléchargées en arrière-plan, puis installées à la fermeture ou via le bandeau « Redémarrer et mettre à jour ». Réglages et signature enregistrée sont conservés.
- L'ancien « Lecteur PDF libre » est remplacé et nettoyé automatiquement.

### 3.2 Android

1. Sur le téléphone, ouvrir **Chrome** à l'adresse https://lecteur-pdf-libre.vercel.app
2. Toucher **📲 Installer Mim PDF sur cet appareil** (ou menu **⋮**, **Ajouter à l'écran d'accueil**, **Installer**).
3. L'icône du chat apparaît avec les applications. Mim PDF s'ouvre en plein écran et fonctionne sans Internet.

Pour ouvrir un PDF reçu (Gmail, WhatsApp, Fichiers…) : **Partager**, puis **Mim PDF**. Les fichiers enregistrés vont dans **Téléchargements**.

> ⚠️ Cette version Android (PR #27, 13/11/2026) est intégrée au code mais **le site en ligne n'a pas encore été republié** depuis : il affiche la version du 07/11/2026 (PR #26). Le bouton d'installation n'apparaîtra qu'après la prochaine publication du site.

### 3.3 Site web

Rien à installer : ouvrir https://lecteur-pdf-libre.vercel.app sur un ordinateur, une tablette ou un téléphone. La première reconnaissance de texte télécharge environ 4 Mo de données de langue.

---

## 4. Fonctionnalités

Les commandes sont rangées dans des onglets, comme dans Word : **Fichier**, **Accueil**, **Commenter**, **Signer**, **Modifier**, **Pages**, **Convertir** et **Synthèse**.

### 4.1 Lire et naviguer

| Fonction | Où / raccourci |
|---|---|
| Ouvrir, enregistrer, imprimer, fermer | **Fichier** ou **Accueil** (Ctrl+O, Ctrl+S, Ctrl+P, Ctrl+W) |
| Plusieurs documents en onglets | Ctrl+Tab pour passer au suivant |
| Documents récents | Page d'accueil ou **Fichier › Récents** (Windows) |
| Rechercher dans tout le document | Ctrl+F, Entrée/F3 suivant, Maj+Entrée précédent ; accents et majuscules ignorés |
| Signets et miniatures | **Accueil › Panneau** (F4) |
| Copier du texte | Sélection à la souris, Ctrl+C |
| Zoom, largeur de page, page entière | **Accueil**, Ctrl + molette, Ctrl +/−/0 |
| Deux pages côte à côte, plein écran | **Accueil › Deux pages**, F11 |
| Annuler, rétablir | Ctrl+Z, Ctrl+Y |
| Écran d'accueil, barre d'état avec progression, infobulles, accessibilité clavier | Partout |

### 4.2 Commenter

- Surligner, souligner, barrer du texte (faire glisser sur le texte).
- Note, zone de texte, crayon, rectangle, ellipse, flèche.
- Tampons (Approuvé, Payé…).
- **Liste** : affiche, modifie et supprime les commentaires.
- Ce sont des annotations PDF standard, lisibles dans Adobe Reader, Edge, Chrome…

### 4.3 Modifier

- **Écrire** sur la page (taille et couleur réglables).
- **Rechercher / Remplacer** un texte dans tout le document (réécrit en Helvetica).
- **Effacer une zone** : le contenu est réellement supprimé (caviardage), pas seulement masqué.
- **Reconnaître le texte (OCR)** d'un PDF scanné : il devient sélectionnable, recherchable, modifiable et convertible. Un bandeau le propose dès l'ouverture d'un scan.

### 4.4 Pages

- Pivoter, supprimer (boutons ⟳ et 🗑 sur chaque page).
- Réorganiser en glissant les miniatures.
- Page blanche, insérer un autre PDF, fusionner.
- Extraire des pages (`1-3, 5`) dans un nouvel onglet.
- Numéroter (position, format « Page 1 / 10 »…).
- Filigrane (CONFIDENTIEL, COPIE…).
- **Découper par signets** : un PDF par partie (Bilan, Compte de résultat, Annexe…).

### 4.5 Formulaires et protection

- Remplir les formulaires PDF directement (champs, cases à cocher, boutons radio, listes ; Tab pour passer au suivant).
- Ouvrir un PDF protégé par mot de passe (la copie garde la protection).
- **Fichier › Protéger** : mot de passe d'ouverture (AES 256 bits) et/ou interdiction d'imprimer, copier, modifier.

### 4.6 Signer

| Fonction | Détail |
|---|---|
| Signature manuscrite, paraphe, date | Dessinée, tapée ou importée une fois, puis posée d'un clic. Mémorisée uniquement sur l'appareil |
| **Signer avec un certificat** (.p12 / .pfx) | Signature électronique PAdES (SHA-256), lisible par Adobe Reader ; plusieurs signatures successives restent valables |
| **Signatures du document** | Signataire, date, motif, et si le contenu a changé depuis |
| Bandeau PDF signé | Vert si intact, rouge si modifié après signature (Docusign, certificat…) |
| Protection des PDF signés | Commentaires, tampons, signatures image et champs sont ajoutés **à la suite** du fichier : la signature d'origine reste valable. Mim PDF prévient avant toute autre modification qui l'invaliderait |
| **Faire signer à plusieurs** (équivalent DocuSign, sans abonnement) | Ajouter les signataires, placer leurs cases (signature, paraphe, date, texte, case à cocher), **Envoyer**. Mim PDF scelle le document et prépare l'e-mail. Chaque signataire ouvre le PDF dans Mim PDF, clique **Signer les cases qui m'attendent**, puis le transmet. **Suivi** montre qui a signé et quand. À la fin, un **certificat d'achèvement** (empreintes SHA-256) est ajouté en dernière page, et toute retouche entre deux signatures est détectée |

Valeur juridique (règlement européen eIDAS) : la signature dessinée est une signature **simple** ; avec un certificat personnel elle est plus solide ; une signature **qualifiée** exige un certificat payant d'un prestataire de confiance.

### 4.7 Convertir

- **Word**, **Excel**, **Texte** ou **PDF**. Sur un scan, l'OCR se lance automatiquement.
- **Excel** pensé pour la comptabilité :
  - chaque tableau devient une feuille, « 1 234,56 » devient un vrai nombre ;
  - **comptes annuels et liasses fiscales** : chaque code de case et chaque montant dans sa cellule, colonnes Brut / Amortissements / Net / N-1, libellés sur plusieurs lignes réunis, titres de colonnes au-dessus des montants, cases cochées « X » conservées, dates au format 31/12/2025 ;
  - **scans** : chaque montant est relu une seconde fois seul, en chiffres, puis chaque libellé douteux ligne par ligne (environ 2 min 45 pour 20 pages).
- **Tableau vers Excel** : encadrer un seul tableau sur la page.
- **PDF depuis images** (PNG, JPEG ; aussi en glissant des images).
- **Page en PNG / JPEG** (150 ppp).
- **Compresser** : Écran (e-mail), Standard, Haute qualité, avec taille avant / après.
- **Aplatir** : fige commentaires et champs remplis.

### 4.8 Synthèse : résumer et traduire

| Fonction | Fonctionnement |
|---|---|
| **Résumé rapide** | Phrases clés, montants et dates, instantané, sans IA |
| **Résumé IA** | Modèle libre Qwen 2.5 qui tourne sur l'ordinateur ; téléchargé une seule fois (1,2 Go, ou 0,5 Go sans carte graphique compatible), puis hors ligne. Isolé dans un « worker » relancé automatiquement en cas de panne mémoire |
| **Traduire** | 80 langues dans les deux sens (ex. allemand → espagnol, arabe → chinois). Nouveau PDF à la même mise en page, original intact, langue détectée. Modèles libres OPUS-MT (université d'Helsinki), environ 100 Mo par paire téléchargés une fois (via l'anglais si la paire directe n'existe pas). Sigles, nombres et noms propres conservés |
| **Envoyer à Copilot** | Copie la demande et le texte, ouvre Copilot : coller (Ctrl+V) et envoyer. **Seule fonction où le texte quitte l'ordinateur** (vers Microsoft), et seulement si l'utilisateur colle |

---

## 5. Confidentialité : ce qui reste sur l'ordinateur

- Les PDF ne sont **jamais** envoyés sur un serveur, y compris sur le site web : tout est calculé dans le navigateur.
- Téléchargements ponctuels (une fois, puis mis en cache) : données OCR (~4 Mo, site seulement), modèle de résumé IA (0,5 à 1,2 Go), modèles de traduction (~100 Mo par paire). Ce sont des **modèles**, pas des documents.
- Signature enregistrée, documents récents et réglages restent sur l'appareil.
- Exception volontaire : **Envoyer à Copilot**.

---

## 6. Architecture technique

```
                 ┌──────────────────────────────────────────┐
                 │  web/  (HTML + JavaScript, une seule base) │
                 │  core.js : traitements PDF                 │
                 │  app.js  : interface                       │
                 │  ia.js   : worker du résumé IA             │
                 │  sw.js + manifest : appli Android hors ligne│
                 └───────────────┬──────────────────────────┘
          npm run build          │
        ┌────────────────────────┼─────────────────────────┐
        ▼                        ▼                         ▼
  Site Vercel             Application Windows         Android (PWA)
  dist/                   bureau.py sert build/site    Chrome installe le
                          sur 127.0.0.1 et l'affiche   site comme appli
                          dans une fenêtre pywebview   (WebAPK)
                          (Edge WebView2)
```

### 6.1 Moteurs utilisés dans le navigateur

| Brique | Rôle |
|---|---|
| **MuPDF** (WebAssembly) | Affichage, extraction du texte, caviardage réel, compression, images |
| **pdf-lib** | Écriture de texte, couche OCR invisible, pages, formulaires, annotations |
| **Tesseract.js** 5 | OCR français et anglais (passes `psm 3`, `psm 6`, `psm 7` chiffres seuls) |
| **SheetJS** (xlsx) | Export Excel |
| **docx** | Export Word |
| **node-forge** | Signatures PAdES par certificat et sceaux Mim |
| **Transformers.js** 4.3.1 | Résumé IA (Qwen 2.5) et traduction (OPUS-MT), chargé depuis un CDN |

### 6.2 Application Windows (`bureau.py`)

- Petit serveur local (127.0.0.1 uniquement) qui sert le site compilé, affiché dans une fenêtre **pywebview**.
- API exposée à la page : enregistrer (boîte de dialogue Windows), enregistrer un dossier, récents, plein écran, copier, ouvrir Copilot, ouvrir un lien `mailto:`, recevoir un fichier.
- **Instance unique** (mutex « MimPDF ») : un second lancement transmet le PDF à la fenêtre ouverte (`instance.json` dans `%LOCALAPPDATA%\MimPDF`).
- **Mise à jour automatique** (classe `MiseAJour`) : interroge les Releases GitHub, télécharge l'installateur, l'exécute en silencieux.
- Autotests : `--verifier`, `--essai-fenetre`, `--essai-second` (utilisés par l'intégration continue).
- Empaquetage : **PyInstaller** (`windows/mim-pdf.spec`) puis **Inno Setup** (`windows/installateur.iss`, installation par utilisateur, déclaration « Ouvrir avec »).

### 6.3 Faire signer à plusieurs

La demande (signataires, cases, journal) voyage **dans le PDF lui-même** (entrée `/MimSignature` du catalogue). Chaque étape ajoute une signature incrémentale : certificat de la personne si elle en a un, sinon un « Sceau Mim PDF (sans certificat) » créé pour l'occasion, qui protège le contenu sans attester l'identité. Aucun serveur n'est nécessaire.

### 6.4 Prototype Python (historique)

`pdftools.py` est le premier prototype (PyMuPDF, pdfplumber, pdf2docx, openpyxl, Tesseract), encore utilisable en ligne de commande :

```
python pdftools.py word   document.pdf
python pdftools.py excel  document.pdf
python pdftools.py ocr    scan.pdf
python pdftools.py remplacer document.pdf "ancien" "nouveau"
```

---

## 7. Organisation du dépôt

```
lecteur-pdf/
├── web/                    Application (site, Windows, Android)
│   ├── index.html          Page, ruban à onglets, styles (dont téléphone)
│   ├── app.js              Interface (~2 300 lignes)
│   ├── core.js             Traitements PDF, OCR, Excel, traduction (~2 800 lignes)
│   ├── ia.js               Worker du résumé IA
│   ├── sw.js               Service worker (hors ligne, « Partager »)
│   ├── manifest.webmanifest
│   └── favicon.svg, icone-*.png
├── bureau.py               Application Windows (fenêtre + mises à jour)
├── windows/                mim-pdf.spec, installateur.iss, icone.ico
├── scripts/
│   ├── build-web.mjs       Compile le site dans dist/ (ou build/site)
│   ├── exemples.mjs        Génère les factures d'exemple
│   ├── essai-appli.mjs     Test Android (émulation Pixel 7, hors ligne, partage)
│   ├── essai-resume.mjs    Test du résumé IA avec le vrai modèle
│   └── essai-traduction.mjs Test de la traduction avec les vrais modèles
├── tests/
│   ├── web/core.test.mjs   Tests unitaires du moteur
│   └── test_pdftools.py    Tests du prototype Python
├── .github/workflows/
│   ├── web.yml             Tests site, traduction, résumé, Python, Android
│   └── windows.yml         Compilation, autotests et publication Windows
├── logo/                   mim-pdf.svg, mim-pdf-512.png
├── exemples/               PDF d'exemple
├── pdftools.py             Prototype Python (ligne de commande)
├── package.json            Dépendances JavaScript
├── requirements*.txt       Dépendances Python
├── vercel.json             Réglages de publication du site
├── LISEZMOI.md             Guide rapide
├── DOCUMENTATION.md        Ce document
└── LICENSE                 AGPL-3.0
```

---

## 8. Développer, tester, publier

### 8.1 En local

```
npm ci                         # dépendances
npm test                       # tests du moteur
npm run build                  # site dans dist/
npm run build -- build/site    # site pour l'application Windows
pip install -r requirements-bureau.txt
python bureau.py               # lance l'application de bureau
```

### 8.2 Intégration continue (GitHub Actions)

À chaque pull request et à chaque modification de `main` :

| Tâche | Vérifie |
|---|---|
| `test` | Tests unitaires + compilation du site |
| `traduction` | Vraies traductions (fr, de→es, ar→zh, ja→fr…) et PDF traduit de bout en bout |
| `resume` | Le vrai modèle Qwen 0,5B produit un résumé deux fois de suite dans Chromium |
| `python` | Prototype Python |
| `android` | Émulation Pixel 7 : installation, hors ligne, « Partager » |
| `windows` | Compilation de `MimPDF.exe`, ouverture d'un PDF, second lancement, installateur et registre |

### 8.3 Publication Windows

Automatique à chaque modification de `main` : la version `1.0.<numéro de compilation>` est publiée dans **Releases** (installateur + zip portable), puis les PC équipés la reçoivent par la mise à jour automatique.

### 8.4 Publication du site

Le site **n'est pas** republié automatiquement. Il est publié sur Vercel (projet `lecteur-pdf-libre`) à partir du code de `main`, sur demande explicite de Damien (« publie le site »). Vercel relance les tests avant de publier (`npm test && npm run build`) : un test en échec bloque la publication.

### 8.5 Règles de travail

- Une pull request par lot de fonctionnalités, fusionnée quand tous les contrôles sont verts (accord permanent de Damien).
- Messages de commit et interface en français.
- Ne jamais copier de code ni faire d'ingénierie inverse de logiciels payants : on conçoit nos propres équivalents.

---

## 9. Historique des versions

| Date | PR | Évolution |
|---|---|---|
| 17/10/2026 | — | Prototype Python (Flask, édition, Word/Excel, OCR) |
| 17/10/2026 | #1 | Application Windows avec installateur et OCR inclus |
| 17/10/2026 | #2 | Version en ligne 100 % dans le navigateur |
| 17/10/2026 | #3 | Lot 0 : menu à onglets, Windows sur le code du site (installateur 140 → 23 Mo) |
| 17/10/2026 | #4 | Lot 1 : surligner, commenter, tamponner, signer |
| 18/10/2026 | #5 | Nouveau nom **Mim PDF**, logo chat, mise à jour automatique (v1.0.14) |
| 18/10/2026 | #6 | « Ouvrir avec Mim PDF », fenêtre unique (v1.0.16) |
| 18/10/2026 | #7 | Recherche, signets, miniatures, copier, imprimer, PDF signés protégés (v1.0.19) |
| 18/10/2026 | #8 | Onglets, récents, deux pages, plein écran, Ctrl+molette |
| 18/10/2026 | #9 | Lot 2 Pages : réorganiser, insérer, fusionner, extraire, numéroter, filigrane |
| 18/10/2026 | #10 | Lot 3 : formulaires, mots de passe, restrictions |
| 18/10/2026 | #11 | Lot 4 : compresser, aplatir, PDF depuis images, page en image |
| 18/10/2026 | #12 | Lot 5 : signature par certificat et contrôle des signatures |
| 18/10/2026 | #13 | OCR automatique avant conversion d'un scan (v1.0.31) |
| 18/10/2026 | #14–#16 | Excel parfait depuis un scan de comptes sociaux (v1.0.33 à v1.0.37) |
| 19/10/2026 | #17 | Lot A : Envoyer à Copilot, tableau vers Excel, découpage par signets, bandeau de signature (v1.0.39) |
| 19/10/2026 | #18 | Synthèse : résumé rapide et résumé IA local (v1.0.41) |
| 20/10/2026 | #19 | Excel des comptes annuels et liasses fiscales en texte natif (v1.0.44) |
| 21/10/2026 | #20 | Excel : cases cochées, libellés, titres de la liasse (v1.0.46) |
| 04/11/2026 | #21–#22 | Traduction 80 langues + refonte de l'interface (v1.0.58) |
| 05/11/2026 | #23 | Résumé IA : mémoire et repli ; traduction : listes, noms propres |
| 05/11/2026 | #24–#25 | Faire signer à plusieurs, certificat d'achèvement |
| 07/11/2026 | #26 | Résumé IA dans un worker isolé |
| 13/11/2026 | #27 | Application Android installable, hors ligne, « Partager → Mim PDF » (v1.0.72) |

Publications du site : dernière mise en ligne le 07/11/2026 (code de la PR #26).

---

## 10. Décisions du projet

| Date | Décision |
|---|---|
| 17/10/2026 | Logiciel libre, licence AGPL-3.0 (imposée par MuPDF) |
| 17/10/2026 | Travail en autonomie ; fusion des PR dès que les contrôles sont verts (reconfirmé le 04/11) |
| 17/10/2026 | Feuille de route en 6 lots (0 à 5) pour égaler Nitro Pro : tous livrés le 18/10 |
| 18/10/2026 | Nom « Mim PDF » et logo chat original ; dépôt rendu public (mises à jour anonymes) |
| 19/10/2026 | Lot A (inspiré d'Adobe / Copilot) ; le résumé doit tourner **100 % en local, gratuit** |
| 05/11/2026 | Pas d'intégration de DocuSeal (serveur en ligne, API payante) : fonctions équivalentes conçues par nous, sans copie ni ingénierie inverse |
| 13/11/2026 | Android via une application web installable (PWA) plutôt qu'un APK hors Play Store |

---

## 11. Limites connues

**Général**
- L'exécutable Windows n'est pas signé : avertissement SmartScreen au premier lancement (une signature de code demande un certificat payant).
- « Remplacer » réécrit en Helvetica : la police d'origine n'est pas toujours conservée.
- OCR : vérifier les chiffres importants sur un scan de mauvaise qualité.

**Excel depuis un scan** (« Comptes sociaux 2025 ») : SIRET en cases et adresse page 3, tableau des dividendes centré page 1 (deux colonnes décalées), petit cadre des cotisations page 6, quelques codes de case (« PR » pour « DR », « FN » pour « FM »).

**Excel d'une liasse en texte** (« APSM ») : cases vides non lisibles (ce sont des dessins), titres dans le désordre sur les formulaires vides pages 32-36, lignes de grille vides non recopiées, quelques numéros de ligne isolés omis.

**Résumé IA et traduction**
- Premier usage : téléchargement des modèles (connexion nécessaire une fois).
- Quelques erreurs propres aux modèles : « Ramp up » → « Rampage », « DOW CHEMICAL » → « DOW CHIMIQUE ».
- Le bon fonctionnement du résumé IA sur le PC de Damien reste à confirmer après la PR #26.

**Faire signer à plusieurs** : pas de serveur, donc ni rappel automatique, ni accusé de lecture, ni vérification par SMS ; l'e-mail est préparé mais le PDF doit être joint à la main. L'identité n'est attestée qu'avec un certificat.

**Signature dessinée** : simple image, valeur juridique faible pour un contrat engageant.

---

## 12. Pistes pour la suite

- Republier le site pour mettre en ligne la version Android (PR #27).
- Export vers PowerPoint.
- Signature de code de l'installateur Windows (supprime l'avertissement SmartScreen ; certificat payant).
- Lots B à E de l'étude Adobe / Copilot (non encore choisis).
- Confirmer sur le PC de Damien : résumé IA et traduction du document « Manoir ».

---

## 13. Licence et briques libres

Mim PDF est distribué sous licence **GNU AGPL-3.0** (fichier [LICENSE](LICENSE)).

| Version | Briques |
|---|---|
| Site, Windows, Android | MuPDF (AGPL), pdf-lib (MIT), Tesseract.js (Apache 2.0), SheetJS (Apache 2.0), docx (MIT), node-forge (BSD/GPL), Transformers.js (Apache 2.0), modèles Qwen 2.5 (Apache 2.0) et OPUS-MT (CC-BY 4.0) |
| Application Windows | pywebview (BSD), PyInstaller, Inno Setup |
| Prototype Python | PyMuPDF (AGPL), pdfplumber (MIT), pdf2docx (AGPL), openpyxl (MIT), Flask (BSD), Tesseract (Apache 2.0) |
