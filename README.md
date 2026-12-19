# 🦉 Jocasta

**Une appli Windows gratuite et portable pour télécharger des vidéos et de la musique, pensée pour la famille.**

Colle un lien, choisis Vidéo (MP4) ou Musique (MP3, M4A, Opus, FLAC), clique sur Télécharger. C'est tout.

> Je ne suis pas développeur. Je ne sais même pas coder. Mais avec l'IA comme maître d'apprentissage, je fabrique des applications pour me simplifier la vie… et je les partage avec vous, gratuitement.
>
> Ici, pas de vente ni d'abonnement caché. Juste des applis nées d'un besoin du quotidien, créées par plaisir, et des vidéos pour vous montrer comment vous en servir.
>
> ▶ Ma chaîne YouTube : [@stephanethia](https://www.youtube.com/@stephanethia)

## ⬇️ Télécharger

👉 **[Télécharger la dernière version (Jocasta-win64.zip)](https://github.com/StefTHIA/Jocasta-portable/releases/latest/download/Jocasta-win64.zip)**

Toutes les versions sont sur la page [Releases](https://github.com/StefTHIA/Jocasta-portable/releases). L'empreinte SHA-256 de chaque zip est indiquée dans sa release.

🔏 [Code signing policy](#-code-signing-policy) · [Confidentialité](#-confidentialité-privacy-policy)

## 🚀 Installation (rien à installer)

1. Décompresse le zip où tu veux (Documents, clé USB…).
2. Lance `Jocasta.exe`. yt-dlp, Deno et ffmpeg sont déjà fournis dans le dossier : rien d'autre à installer.
3. Pour désinstaller, supprime simplement le dossier. Rien n'est écrit dans Windows.

Windows 10 ou 11, 64 bits.

### ⚠️ « Windows a protégé votre ordinateur »

Au premier lancement, Windows SmartScreen peut afficher ce message. C'est normal : l'exe n'est pas signé numériquement, car un certificat de signature est payant et Jocasta est gratuite.
Clique sur **« Informations complémentaires »**, puis sur **« Exécuter quand même »**.

## ✨ Ce que fait Jocasta

- Vidéo en MP4 (choix de la qualité) ou musique seule (MP3, M4A, Opus, FLAC), avec pochette, titre, artiste et tags.
- « Ma bibliothèque » : miniatures ou vue détails, filtres, tags, partage du lien (WhatsApp, Gmail, e-mail, SMS), retéléchargement.
- Enregistrement sur le PC ou sur un NAS Synology.
- Mises à jour des outils proposées automatiquement.
- Aucun compte, aucune publicité, aucune donnée envoyée.

## ⚖️ Cadre légal (France)

Jocasta est un outil : c'est l'usage qui compte. Télécharger une vidéo pour la regarder chez soi est **toléré pour un usage privé**, à certaines conditions. Ce résumé n'est pas un avis juridique.

- **Copie privée :** la loi autorise une copie strictement réservée à l'usage privé du copiste et de sa famille ([Code de la propriété intellectuelle, art. L122-5, 2°](https://www.legifrance.gouv.fr/codes/texte_lc/LEGITEXT000006069414/)), à partir d'une **source licite**.
- **Copier un streaming licite :** le Conseil d'État a jugé que copier pour soi une vidéo diffusée légalement en streaming relève de la copie privée ([CE, 27 novembre 2019, n° 425595](https://www.conseil-etat.fr/fr/arianeweb/CE/decision/2019-11-27/425595)).
- **Jamais depuis une source pirate :** une copie faite depuis une source illicite n'est pas une copie privée ([CJUE, 10 avril 2014, ACI Adam, C-435/12](https://curia.europa.eu/juris/liste.jsf?num=C-435/12)).
- **Pas de contournement de DRM :** Jocasta ne copie pas les contenus protégés (Netflix, Disney+, achats ou locations en ligne…).
- **Pas de partage des fichiers :** les fichiers téléchargés restent pour toi. Pour partager, envoie le lien d'origine.
- **Conditions de YouTube :** elles interdisent le téléchargement sauf s'il est expressément autorisé ou conforme à la loi applicable ([conditions d'utilisation](https://www.youtube.com/t/terms)). C'est une règle de contrat, pas une infraction pénale en soi.
- Plus d'infos : [Téléchargement illégal : quelles sont les règles ? (service-public.fr)](https://www.service-public.gouv.fr/particuliers/vosdroits/F32108)

## 📜 Licences des composants

Jocasta s'appuie sur des logiciels libres, fournis sans modification. Leurs licences sont dans le dossier `LICENCES` du zip.

| Composant | Rôle | Licence |
|---|---|---|
| [Electron](https://github.com/electron/electron) | Fenêtre de l'appli | MIT |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Lecture des sites | Unlicense (domaine public) |
| [Deno](https://github.com/denoland/deno) | Requis par yt-dlp pour YouTube | MIT |
| [ffmpeg](https://ffmpeg.org) (compilation [BtbN](https://github.com/BtbN/FFmpeg-Builds)) | Conversion audio et vidéo | GPL v3 |

**Code source de ffmpeg (GPL v3) :** [FFmpeg](https://github.com/FFmpeg/FFmpeg) et les [scripts de compilation BtbN](https://github.com/BtbN/FFmpeg-Builds). La branche exacte est indiquée dans `LICENCES/ffmpeg-CODE-SOURCE.txt`. Une copie du code source correspondant peut aussi être demandée via l'onglet [Issues](https://github.com/StefTHIA/Jocasta-portable/issues).

## 🔏 Code signing policy

Free code signing provided by [SignPath.io](https://signpath.io), certificate by [SignPath Foundation](https://signpath.org).

> ℹ️ La demande de signature auprès de SignPath Foundation est en cours. Tant qu'elle n'est pas acceptée, l'exe n'est pas encore signé (voir l'avertissement SmartScreen ci-dessus).

- **Ce qui est signé :** seulement `Jocasta.exe`, construit automatiquement par GitHub Actions à partir du code de ce dépôt, jamais sur un PC personnel.
- **Ce qui n'est pas signé par Jocasta :** yt-dlp, Deno et ffmpeg sont fournis sans modification. Ils gardent la signature (ou l'absence de signature) de leurs auteurs, et leur empreinte SHA-256 officielle est vérifiée pendant la construction.
- **Approbation :** chaque version signée est approuvée à la main. Les comptes GitHub et SignPath sont protégés par une authentification à deux facteurs.

| Rôle | Membre |
|---|---|
| Auteur (committer) | [StefTHIA](https://github.com/StefTHIA) |
| Relecteur (reviewer) | [StefTHIA](https://github.com/StefTHIA) |
| Approbateur (approver) | [StefTHIA](https://github.com/StefTHIA) |

## 🔒 Confidentialité (privacy policy)

Jocasta n'a ni compte, ni publicité, ni statistiques : aucune donnée personnelle n'est collectée ni envoyée à l'auteur. L'appli se connecte seulement :

- aux sites dont tu colles le lien, pour lire et télécharger la vidéo ou la musique (via yt-dlp) ;
- à GitHub, pour vérifier s'il existe une nouvelle version de yt-dlp ou de Deno (au plus une fois par jour) et la télécharger si tu acceptes ;
- à ton NAS Synology, seulement si tu l'as configuré.

Tes réglages, ton historique et ta bibliothèque restent sur ton PC.

## 💬 Un souci, une idée ?

Ouvre un ticket dans l'onglet [Issues](https://github.com/StefTHIA/Jocasta-portable/issues), ou laisse un commentaire sous mes vidéos.
