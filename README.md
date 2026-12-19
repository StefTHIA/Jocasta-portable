# 🦉 Jocasta

**Une appli Windows gratuite et portable pour télécharger des vidéos et de la musique, pour un usage strictement privé.**

🇬🇧 *A free, portable Windows app to download videos and music for the family. The interface is available in English (FR / EN switch at the top right).*

Colle un lien, choisis Vidéo (MP4) ou Musique (MP3, M4A, Opus, FLAC), clique sur Télécharger. C'est tout.

> Je ne suis pas développeur. Je ne sais même pas coder. Mais avec l'IA comme maître d'apprentissage, je fabrique des applications pour me simplifier la vie… et je les partage avec vous, gratuitement.
>
> Ici, pas de vente ni d'abonnement caché. Juste des applis nées d'un besoin du quotidien, créées par plaisir, et des vidéos pour vous montrer comment vous en servir.
>
> ▶ Ma chaîne YouTube : [@stephanethia](https://www.youtube.com/@stephanethia)

## ⬇️ Télécharger

👉 **[Télécharger la dernière version (Jocasta-win64.zip)](https://github.com/StefTHIA/Jocasta-portable/releases/latest/download/Jocasta-win64.zip)**

Toutes les versions sont sur la page [Releases](https://github.com/StefTHIA/Jocasta-portable/releases). L'empreinte SHA-256 de chaque zip est indiquée dans sa release.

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
- Tagueur de musique intégré : titre, artiste, image de pochette, tags, et paroles (synchronisées quand c'est possible) qui s'affichent quand vos lecteurs le permettent : téléphone, voiture, baladeur… Les paroles sont écrites dans le fichier et dans un fichier .lrc à côté.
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
- **Donner, envoyer, vendre ou mettre en ligne** les fichiers téléchargés, même gratuitement.
- Diffuser les fichiers en public.

**Jurisprudence**
- [Conseil d'État, 27 novembre 2019, n° 425595](https://www.conseil-etat.fr/fr/arianeweb/CE/decision/2019-11-27/425595) : décision sur la **rémunération pour copie privée** (taxe sur les tablettes). Le Conseil d'État y relève qu'« un contenu faisant l'objet d'une diffusion licite en flux ne constituait pas, en soi, une contrefaçon ». Elle va dans le sens de la copie privée d'un streaming légal, mais n'autorise pas directement les logiciels de téléchargement.
- [CJUE, 10 avril 2014, ACI Adam, C-435/12](https://curia.europa.eu/juris/liste.jsf?num=C-435/12) : une copie faite à partir d'une source illicite n'est pas une copie privée.
- [Conditions d'utilisation de YouTube](https://www.youtube.com/t/terms) : elles interdisent le téléchargement sauf s'il est autorisé par YouTube ou par la loi applicable. C'est un contrat entre vous et YouTube, à respecter aussi.

**🌍 Hors de France** : ces règles sont celles du droit français. Si vous utilisez Jocasta dans un autre pays, c'est à vous de respecter la loi de votre pays.

## 📜 Licences des composants

Jocasta s'appuie sur des logiciels libres, fournis sans modification. Leurs licences sont dans le dossier `LICENCES` du zip.

| Composant | Rôle | Licence |
|---|---|---|
| [Electron](https://github.com/electron/electron) | Fenêtre de l'appli | MIT |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Lecture des sites | Unlicense (domaine public) |
| [Deno](https://github.com/denoland/deno) | Requis par yt-dlp pour YouTube | MIT |
| [ffmpeg](https://ffmpeg.org) (compilation [BtbN](https://github.com/BtbN/FFmpeg-Builds)) | Conversion audio et vidéo | GPL v3 |

**Code source de ffmpeg (GPL v3) :** [FFmpeg](https://github.com/FFmpeg/FFmpeg) et les [scripts de compilation BtbN](https://github.com/BtbN/FFmpeg-Builds). La branche exacte est indiquée dans `LICENCES/ffmpeg-CODE-SOURCE.txt`. Une copie du code source correspondant peut aussi être demandée via l'onglet [Issues](https://github.com/StefTHIA/Jocasta-portable/issues).

## 💬 Un souci, une idée ?

Ouvre un ticket dans l'onglet [Issues](https://github.com/StefTHIA/Jocasta-portable/issues), ou laisse un commentaire sous mes vidéos.
