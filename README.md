# 🦉 Jocasta

**Une appli Windows gratuite et portable pour ranger, taguer et retrouver vos vidéos et vos musiques, pour un usage strictement privé.**

🇬🇧 *A free, portable Windows app to organize, tag and find your videos and music, for strictly private use. The interface is available in English (FR / EN switch at the top right).*

Une bibliothèque claire avec miniatures, tags et filtres, un tagueur de musique (pochette, titre, artiste, paroles), et le partage du lien d'origine plutôt que du fichier.

> Je ne suis pas développeur. Je ne sais même pas coder. Mais avec l'IA comme maître d'apprentissage, je fabrique des applications pour me simplifier la vie… et je les partage avec vous, gratuitement.
>
> Ici, pas de vente ni d'abonnement caché. Juste des applis nées d'un besoin du quotidien, créées par plaisir, et des vidéos pour vous montrer comment vous en servir.
>
> ▶ Ma chaîne : [@JedIApps](https://www.youtube.com/@JedIApps)

## ⬇️ Récupérer l'appli

👉 **[Dernière version de Jocasta (Jocasta-win64.zip)](https://github.com/StefTHIA/Jocasta-portable/releases/latest/download/Jocasta-win64.zip)**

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

- « Ma bibliothèque » : miniatures ou vue détails, recherche, filtres Musique / Vidéo, tags.
- Tagueur de musique intégré : titre, artiste, image de pochette, tags, et paroles (synchronisées quand c'est possible) qui s'affichent quand vos lecteurs le permettent : téléphone, voiture, baladeur… Les paroles sont écrites dans le fichier et dans un fichier .lrc à côté.
- Partage du **lien d'origine** (WhatsApp, Gmail, e-mail, SMS), jamais du fichier.
- Historique de vos fichiers.
- Rangement sur le PC ou sur un NAS Synology.
- Mises à jour des outils proposées automatiquement.
- Interface en français ou en anglais (pilule FR / EN en haut à droite). *Also available in English.*
- Aucun compte, aucune publicité, aucune donnée personnelle envoyée (pour les paroles, seuls le titre, l'artiste et la durée du morceau sont envoyés à LRCLIB).

## ⚖️ Autorisation légale (France)

Jocasta est un outil de **copie privée**, réservé à un **usage strictement privé**. La loi française autorise, sans l'accord de l'auteur, les copies « réalisées à partir d'une source licite et strictement réservées à l'usage privé du copiste » ([Code de la propriété intellectuelle, art. L122-5, 2°, cité par ARTCENA](https://www.artcena.fr/artcena-juridique/droits-dauteurs-et-droits-voisins/droit-dauteur/exceptions-au-droit-dauteur)). « Usage privé du copiste » veut dire : la personne qui fait la copie, pour elle-même. Ce résumé n'est pas un avis juridique.

**✓ Autorisé**
- Copier une vidéo ou une musique **diffusée légalement** (chaîne officielle, contenu publié par son auteur) pour la regarder ou l'écouter vous-même.
- Garder la copie sur vos appareils (PC, NAS personnel, téléphone, lecteur MP3, autoradio).
- Partager le **lien d'origine** (c'est ce que fait le bouton Partager de Jocasta).
- Réutiliser les contenus sous licence libre (Creative Commons) en respectant leur licence.

**✕ Interdit**
- Copier depuis une **source pirate**.
- **Contourner une protection** (DRM) : Netflix, Disney+, films achetés ou loués… Jocasta ne le fait pas.
- **Donner, envoyer, vendre ou mettre en ligne** les fichiers copiés, même gratuitement.
- Diffuser les fichiers en public.

**Jurisprudence**
- [Conseil d'État, 27 novembre 2019, n° 425595](https://www.conseil-etat.fr/fr/arianeweb/CE/decision/2019-11-27/425595) : décision sur la **rémunération pour copie privée** (taxe sur les tablettes). Le Conseil d'État y relève qu'« un contenu faisant l'objet d'une diffusion licite en flux ne constituait pas, en soi, une contrefaçon ». Elle va dans le sens de la copie privée d'un streaming légal, mais n'autorise pas directement les logiciels de téléchargement.
- [CJUE, 10 avril 2014, ACI Adam, C-435/12](https://curia.europa.eu/juris/liste.jsf?num=C-435/12) : une copie faite à partir d'une source illicite n'est pas une copie privée.
- Conditions d'utilisation des plateformes (par exemple celles de [YouTube](https://www.youtube.com/t/terms)) : elles peuvent interdire la copie sauf autorisation de la plateforme ou de la loi applicable. C'est un contrat entre vous et la plateforme, à respecter aussi.

**🌍 Hors de France** : ces règles sont celles du droit français. Si vous utilisez Jocasta dans un autre pays, c'est à vous de respecter la loi de votre pays.

## 📜 Licences des composants

Jocasta s'appuie sur des logiciels libres, fournis sans modification. Leurs licences sont dans le dossier `LICENCES` du zip.

| Composant | Rôle | Licence |
|---|---|---|
| [Electron](https://github.com/electron/electron) | Fenêtre de l'appli | MIT |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Lecture des sites | Unlicense (domaine public) |
| [Deno](https://github.com/denoland/deno) | Requis par yt-dlp pour certains sites | MIT |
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
