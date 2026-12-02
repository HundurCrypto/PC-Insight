<div align="center">

<img src="icon.png" width="110" alt="Icône de PC Insight">

# PC Insight

**Moniteur système, antivirus à la demande et nettoyeur de disque pour Windows, dans une interface néon moderne.**

![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-2af598?style=flat-square&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-2af598?style=flat-square&logo=python&logoColor=white)
![Version](https://img.shields.io/badge/version-1.3.0-2af598?style=flat-square)

<img src="docs/screenshots/home.png" alt="Vue d'ensemble de PC Insight" width="900">

</div>

---

## ✨ Fonctionnalités

### 📊 Surveillance en temps réel
- **Vue d'ensemble** : processeur, mémoire, carte graphique et disque en un coup d'œil, avec courbes d'activité et processus les plus gourmands.
- **Score de santé du PC** sur 100, qui signale le problème principal (disque presque plein, mémoire saturée, carte graphique trop chaude, protection désactivée…).
- **Processeur** : modèle, fréquences, cache, socket et utilisation de chaque cœur.
- **Mémoire** : utilisation, vitesse et détail de chaque barrette installée.
- **Carte graphique** : utilisation, VRAM, température, consommation, ventilateur et fréquences *(cartes NVIDIA)*.
- **Stockage** : espace libre par lecteur, vitesses de lecture et d'écriture, modèle et état de santé des disques.
- **Réseau** : débits montant et descendant, adresse IP et cartes réseau.
- **Système** : édition de Windows, carte mère, BIOS et durée depuis le démarrage.

### 🛡️ Antivirus à la demande
- **Analyse rapide**, **analyse d'un fichier** ou **analyse d'un dossier**, en un clic.
- S'appuie sur le moteur de **Microsoft Defender**, déjà présent dans Windows et mis à jour en permanence.
- **Rien ne tourne en arrière-plan** : une analyse ne démarre que lorsque vous cliquez. Vos fichiers ne quittent jamais votre PC.
- Verdict clair (sain ou dangereux, avec le nom de la menace) et historique des analyses.

### 🧹 Nettoyage et gestion du stockage
- **Vider la corbeille**, avec affichage de sa taille et de son nombre d'éléments.
- **Fichiers inutiles** : fichiers temporaires, cache des navigateurs, cache des shaders, miniatures et rapports de plantage, chacun avec sa taille et une case à cocher.
- **Analyse du stockage** d'un dossier ou d'un disque :
  - répartition de l'espace par dossier ;
  - les plus gros fichiers ;
  - les **fichiers en double**, comparés par leur contenu (et pas seulement par leur nom).
- Chaque suppression demande une confirmation. Les gros fichiers et les doublons vont **dans la corbeille** : on peut toujours les restaurer.

### 🎨 Personnalisation
- **10 couleurs** prêtes à l'emploi, ou une **couleur personnalisée** : toute l'interface s'adapte instantanément.
- Fréquence d'actualisation réglable (0,5 s à 5 s), page d'accueil au choix et animations activables ou non.
- **Lancement au démarrage de Windows**, en option.

---

## 🖼️ Aperçu

| Antivirus | Nettoyage |
|:---:|:---:|
| <img src="docs/screenshots/scan.png" alt="Page Antivirus"> | <img src="docs/screenshots/clean.png" alt="Page Nettoyage"> |
| **Processeur** | **Carte graphique** |
| <img src="docs/screenshots/cpu.png" alt="Page Processeur"> | <img src="docs/screenshots/gpu.png" alt="Page Carte graphique"> |

<div align="center">
<img src="docs/screenshots/settings.png" alt="Page Paramètres" width="700">
<br><sub>La page Paramètres : couleur de l'application, actualisation, démarrage…</sub>
</div>

---

## 📥 Installation

1. Téléchargez **`PC Insight Setup.exe`** dans la section [**Releases**](../../releases) de ce dépôt.
2. Lancez-le et suivez l'assistant. Aucun droit administrateur n'est nécessaire.
3. Ouvrez PC Insight depuis le menu Démarrer ou le raccourci sur le Bureau.

> [!NOTE]
> L'application n'a pas de signature numérique payante. Windows peut donc afficher **« Windows a protégé votre ordinateur »**. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

Pour mettre à jour, lancez simplement le nouveau `Setup.exe` : il remplace l'ancienne version sans perdre vos réglages.
Pour désinstaller : **Paramètres Windows → Applications → Applications installées → PC Insight**.

### Configuration requise
- Windows 10 ou 11, 64 bits
- Carte **NVIDIA** pour les mesures en direct de la carte graphique (sur les cartes AMD ou Intel, seuls le nom et le pilote s'affichent)
- **Microsoft Defender** actif pour l'antivirus (si un autre antivirus est installé, Defender est souvent désactivé)

---

## 🛠️ Lancer depuis le code source

```powershell
git clone <url-de-ce-depot>
cd "PC Insight"
pip install -r requirements.txt
python pc_insight.py
```

### Créer l'exécutable et l'installateur

Il faut [PyInstaller](https://pyinstaller.org) (`pip install pyinstaller`) et [Inno Setup 6](https://jrsoftware.org/isinfo.php).

```powershell
# 1. L'exécutable (dist\PC Insight.exe)
pyinstaller --noconfirm --onefile --windowed --name "PC Insight" --icon icon.ico --add-data "icon.ico;." --collect-data customtkinter pc_insight.py

# 2. L'installateur (installer\PC Insight Setup.exe)
& "$env:LOCALAPPDATA\Programs\Inno Setup 6\ISCC.exe" installer.iss
```

Avant chaque nouvelle version, augmentez `APP_VERSION` dans `pc_insight.py` et `AppVersion` dans `installer.iss`.

### Structure du projet

| Fichier | Rôle |
|---|---|
| `pc_insight.py` | Toute l'application (interface, mesures, antivirus, nettoyage, paramètres) |
| `installer.iss` | Script Inno Setup qui génère l'installateur |
| `make_icon.py` | Génère `icon.ico` et `icon.png` |
| `requirements.txt` | Dépendances Python |

### Technologies
[CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) pour l'interface · [psutil](https://github.com/giampaolo/psutil) pour les mesures système · `nvidia-smi` pour la carte graphique · Microsoft Defender (`MpCmdRun.exe`) pour l'antivirus · [PyInstaller](https://pyinstaller.org) et [Inno Setup](https://jrsoftware.org/isinfo.php) pour l'exécutable et l'installateur.

---

## 🔒 Confidentialité

PC Insight fonctionne **entièrement hors ligne**. Il n'envoie aucune donnée et ne contient ni compte, ni publicité, ni télémétrie.
Les réglages et l'historique des analyses sont stockés localement dans `%APPDATA%\PC Insight`.
