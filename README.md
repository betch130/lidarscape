# LidarScape

**Visionneuse de nuages de points, gratuite pour un usage non commercial — Windows et Linux, en français et en anglais.**
*Free point cloud viewer for non-commercial use — Windows and Linux, French and English. [English below](#english).*

![LidarScape : nuage Autzen lu en ligne (COPC), couleurs du fichier, boussole et mini-carte](images/apercu-fr.jpg)

## Télécharger

| Système | Fichier | |
|---|---|---|
| **Windows** 10 / 11 (64 bits) | [LidarScape-1.1.0-win64-setup.exe](https://github.com/betch130/lidarscape/releases/latest/download/LidarScape-1.1.0-win64-setup.exe) (99 Mo) | installateur, sans droits administrateur |
| **Linux** 64 bits | [LidarScape-1.1.0-x86_64.AppImage](https://github.com/betch130/lidarscape/releases/latest/download/LidarScape-1.1.0-x86_64.AppImage) (247 Mo) | un seul fichier, sans installation |

Toutes les versions : [Releases](https://github.com/betch130/lidarscape/releases). Empreintes SHA-256 : `SHA256SUMS.txt` dans chaque version.

- **Windows** : l'installateur n'est pas signé ; Windows SmartScreen peut afficher « Windows a protégé votre ordinateur » → *Informations complémentaires* → *Exécuter quand même*. Il peut associer les fichiers `.laz`, `.las` et `.e57` à LidarScape (case à cocher).
- **Linux** : `chmod +x LidarScape-1.1.0-x86_64.AppImage` puis double-clic ou `./LidarScape-1.1.0-x86_64.AppImage`. Distributions de 2023 ou plus récentes (glibc 2.38 : Ubuntu 24.04, Debian 13, Fedora 39, Linux Mint 22…).

## Ce qu'il fait

**Ouvrir**
- LAZ, LAS, PLY, **E57** (tous les scans du fichier, placés par leur pose, et ses **photos panoramiques**), NumPy (`.npy`, `.npz`), dossiers entiers ;
- **COPC** et **EPT**, en local ou **en ligne** (adresse `https://…`) : seuls les niveaux de détail utiles sont téléchargés, avec un aperçu en quelques secondes ;
- **gros fichiers** : LidarScape lit tout le fichier mais n'affiche qu'un **échantillon réparti sur tout le nuage** (25 millions de points par défaut, réglable selon votre mémoire). Un E57 de 19 Go s'ouvre ainsi sur un PC ordinaire ;
- grandes coordonnées (UTM, Lambert…) gardées avec leur précision ; système de coordonnées lu dans le fichier.

**Regarder**
- vue orbitale, vue de dessus, vues de face et de côté, projection orthographique, mode **marche** ;
- couleurs du fichier, hauteur, intensité, **classes ASPRS** (masquables une à une), hauteur au-dessus du sol, densité de points, temps GPS, numéro de retour, angle de scan, ligne de vol ; palettes et bornes réglables ;
- relief (Eye-Dome Lighting), ombrage par les normales, occlusion ambiante, points ronds ou carrés, boussole, mini-carte, 10 fonds.

![Classes ASPRS du nuage Autzen](images/classes-fr.jpg)

**Mesurer et analyser**
- distance, dénivelé, pente, surface ; coordonnées d'un point et ses attributs ;
- **profil en long** (coupe le long d'une ligne, export CSV / PNG) ;
- **volume** au-dessus et en dessous d'un plan dans un polygone (tas, déblais) ;
- **courbes de niveau** ; découpe par boîte et filtre de hauteur.

**Garder et partager**
- **notes** posées sur le nuage, retrouvées à sa réouverture ; vues enregistrées ; **sessions** (fichiers, vue, réglages, mesures) ;
- export des mesures et des notes en **GeoJSON** ou CSV ;
- captures d'écran jusqu'à 4× la résolution de l'écran (échelle, légende, titre, fond transparent) ; **vidéos** (tour à 360° ou parcours) en AVI ou GIF.

Touche **F1** dans l'application : aide et raccourcis clavier.

## Limites connues

- Les longueurs sont affichées en **mètres** : pour un nuage dont le système est en pieds, les valeurs sont en réalité en pieds.
- Pas de traitement (filtrage, recalage, classification) : LidarScape est une visionneuse.
- L'affichage en 3D demande OpenGL 3.2 (toute carte graphique ou puce intégrée de moins de 10 ans).

Un problème, une idée ? [Ouvrez une « issue »](https://github.com/betch130/lidarscape/issues).

## Licence

Gratuit pour un **usage non commercial** : usage personnel, enseignement, recherche académique, organismes à but non lucratif. Tout **usage commercial** demande l'autorisation écrite de l'auteur (à demander dans les [issues](https://github.com/betch130/lidarscape/issues)). Texte complet : [LICENSE.txt](LICENSE.txt). LidarScape contient des bibliothèques libres (Qt / PySide6, VTK, PyVista, NumPy, laspy, pye57…) sous leurs propres licences, listées dans l'application (`THIRD_PARTY_NOTICES.txt`).

Images : jeu de données public *Autzen Stadium* (exemple de PDAL / Hobu, Inc.), lu en ligne au format COPC.

---

<a id="english"></a>
# English

**LidarScape is a point cloud viewer, free for non-commercial use, for Windows and Linux. The interface is available in French and English** (language menu at the bottom right).

![LidarScape in English: Autzen cloud streamed online (COPC)](images/preview-en.jpg)

## Download

| System | File | |
|---|---|---|
| **Windows** 10 / 11 (64-bit) | [LidarScape-1.1.0-win64-setup.exe](https://github.com/betch130/lidarscape/releases/latest/download/LidarScape-1.1.0-win64-setup.exe) (99 MB) | installer, no administrator rights needed |
| **Linux** 64-bit | [LidarScape-1.1.0-x86_64.AppImage](https://github.com/betch130/lidarscape/releases/latest/download/LidarScape-1.1.0-x86_64.AppImage) (247 MB) | single file, no installation |

- **Windows**: the installer is not code-signed; if SmartScreen says "Windows protected your PC", click *More info* → *Run anyway*.
- **Linux**: `chmod +x LidarScape-1.1.0-x86_64.AppImage`, then double-click it or run it. Needs glibc 2.38 or newer (Ubuntu 24.04, Debian 13, Fedora 39, Linux Mint 22 and later).

## Features

- **Formats**: LAZ, LAS, PLY, **E57** (all scans placed by their pose, plus the embedded **panoramic photos**), NumPy, whole folders. **COPC and EPT**, local or **online** (`https://…`): only the needed levels of detail are downloaded.
- **Large files**: the whole file is read, but only a **sample spread over the whole cloud** is displayed (25 million points by default, adjustable to your memory).
- **Viewing**: orbit, top, front and side views, orthographic projection, walk mode. Colours by file RGB, elevation, intensity, **ASPRS classes** (each can be hidden), height above ground, point density, GPS time, return number, scan angle and flight line. Palettes and ranges are adjustable. Also available: Eye-Dome Lighting, normal shading, ambient occlusion, compass and mini-map.
- **Measuring**: distance, height difference, slope, area, point coordinates, **long profiles**, **volumes** above and below a plane, **contour lines**, box clipping.
- **Keeping and sharing**: notes pinned on the cloud, saved views, **sessions**, GeoJSON / CSV export. High-resolution screenshots with a scale bar and legend, and 360° or fly-through **videos** (AVI, GIF).

**Known limitations**: lengths are always labelled in metres; for a cloud whose coordinate system uses feet, the values are actually in feet. LidarScape is a viewer only (no filtering, registration or classification). The 3D view needs OpenGL 3.2.

## Licence

**Free for non-commercial use**: personal use, teaching, academic research and non-profit organisations. **Commercial use requires the author's written permission**; ask in the [issues](https://github.com/betch130/lidarscape/issues). Full text: [LICENSE.txt](LICENSE.txt). Third-party open-source components keep their own licences (see `THIRD_PARTY_NOTICES.txt` in the application).

Screenshots: the public *Autzen Stadium* sample dataset (PDAL / Hobu, Inc.), streamed online as COPC.
