[README.md](https://github.com/user-attachments/files/35867576/README.md)
# HDD-RESCUE
HDD recovery tools for common users
# HDD Rescue

Outil de **diagnostic et de sauvetage de disques** (internes et USB) pour Windows et Linux.

SMART, carte de surface, réparation de secteurs, MBR/GPT, clonage, export image `.img`, effacement bas niveau, récupération de fichiers, benchmark, détection HPA/DCO. Interface **FR / EN / ES / DE**.

**Auteur :** [CyberCityProject](https://github.com/CyberCityProject) · [CyberCity](https://www.cybercity.icu)  
**Journal de bord :** [JOURNAL.md](JOURNAL.md) · [JOURNAL.html](JOURNAL.html)

---

## À quoi ça sert

Quand un disque montre des secteurs en attente, des zones lentes ou un SMART douteux : lire la santé, cartographier la surface, éventuellement rafraîchir / réallouer des blocs, cloner ou exporter une image, récupérer des fichiers — **sans écrire** tant que tu n’as pas confirmé.

---

## Fonctionnalités

| Domaine | Contenu |
|--------|---------|
| **SMART** | Santé, pending / réalloués / incorrigibles ; historique JSON + deltas ; smartctl + lecteur USB maison (CDB inspirés de [CrystalDiskInfo](https://github.com/hiyohiyo/CrystalDiskInfo) MIT) |
| **Surface** | Carte vert / ambre / rouge ; pause / reprise ; carte persistante ; rescan des zones signalées |
| **Réparation** | Réécriture des blocs lisibles ; réallocation optionnelle des illisibles (contenu perdu) ; dump avant réallocation |
| **MBR / GPT** | Analyse, signatures NTFS/FAT/exFAT/ext4, plan sans chevauchement, écriture + restauration de sauvegarde |
| **Clonage** | Disque entier ou partitions ; plan pré-vol ; pause ; option bootable ; rapport LBA illisibles |
| **Image `.img`** | Export fichier (sparse si possible) ; pause ; hors volume source |
| **Récupération** | Undelete NTFS/FAT, carving (JPEG/PNG/PDF/ZIP/Office/MP4/AVI/MKV/WAV/OLE) ; export interdit sur la source |
| **Effacement** | 3 niveaux : NIST Clear, DoD 5220.22-M, Schneier |
| **File d’attente** | Enchaîner scans et exports image sur plusieurs disques |
| **Alertes** | Chute de débit, température, hausse pending/réalloués pendant un balayage |
| **Benchmark** | Lecture séquentielle + aléatoire (Mo/s, latences) |
| **HPA / DCO** | Détection seule de capacité masquée — **jamais** d’unlock |
| **Rapports** | TXT + HTML (imprimable PDF) |
| **Logs** | Fichier dans `Documents/HDD Rescue/logs` |

---

## Sécurité

- Mode **lecture seule** global (case en en-tête) : bloque réparation, table, clone, wipe et image.
- Toute écriture demande une **confirmation** explicite.
- Avant écriture de table ou clonage : sauvegarde JSON des premiers secteurs (`Documents/HDD Rescue/backups`).
- Les volumes sont **verrouillés** ; s’ils sont ouverts ailleurs, **rien n’est modifié**.
- Sous Windows, la mise en veille est bloquée tant que HDD Rescue tourne.
- Le clonage / wipe / image écrasent la **cible** ; la source reste en lecture seule.
- Les fichiers récupérés partent **toujours** vers un dossier externe.

**Utilise uniquement des disques dont tu es propriétaire**, ou pour lesquels tu as une autorisation. Une mauvaise manip sur un disque système peut rendre la machine inutilisable.

---

## Prérequis

- **Windows 10+** ou **Linux**
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (ou Visual Studio 2022+)
- Droits **administrateur** (Windows) / **root** (Linux) pour l’I/O physique
- Linux : `sudo apt install smartmontools`  
  Windows : `smartctl` est embarqué dans `tools/smartmontools` et copié au build

---

## Build & lancement

### Visual Studio

1. Ouvre `HddRescue.sln`
2. Projet de démarrage : **HddRescue.App** (exécutable `HddRescue`)
3. F5
4. Si besoin : **Relancer en administrateur**

### Ligne de commande

```bash
dotnet build HddRescue.sln -c Release
dotnet run --project src/HddRescue.App -c Release
```

Linux :

```bash
sudo apt install smartmontools
sudo dotnet run --project src/HddRescue.App -c Release
```

Un volume monté est refusé pour l’écriture : démonte-le d’abord.

### Tests

```bash
dotnet test HddRescue.sln -c Release
```

---

## Dossiers runtime

Créés sous `Documents/HDD Rescue/` :

| Dossier / fichier | Usage |
|-------------------|--------|
| `backups/` | Sauvegardes table / rapports LBA clone |
| `scan-maps/` | Cartes de balayage (reprise) |
| `sector-dumps/` | Dumps avant réallocation |
| `logs/` | Journal AppLog |
| `smart-history/` | Historique SMART |
| `image-reports/` | LBA illisibles (export image) |
| `settings.json` | Langue, lecture seule, seuils d’alertes |

---

## Stack

- Avalonia 11 · .NET 8 · CommunityToolkit.Mvvm
- Windows + Linux
- Structure : `src/HddRescue.Core` (métiers) · `src/HddRescue.App` (UI)

---

## Limites

- Bootable MBR : pas de retarget BCD / `bcdboot` automatique
- Pause coopérative : le bloc I/O en cours se termine avant l’arrêt
- Undelete FAT : racine / premiers clusters, pas un parcours complet
- HPA/DCO : détection seule (dépend de smartctl / pont USB)
- Ce n’est **pas** un substitut à un labo de data recovery professionnel sur un disque en panne mécanique avancée

---

## Crédits

- [CrystalDiskInfo](https://github.com/hiyohiyo/CrystalDiskInfo) — MIT (inspiration CDB USB / SMART)
- [smartmontools](https://www.smartmontools.org/) — embarqué sous Windows
- Avalonia, .NET

---

## Licence

À définir lors de la publication du dépôt (MIT, autre licence open source, ou tous droits réservés).  
En attendant : © CyberCity / [CyberCityProject](https://github.com/CyberCityProject) — usage personnel et évaluation ; redistribution selon la licence que tu choisiras.

---

# HDD Rescue (English)

Disk **diagnostics and rescue** tool (internal and USB drives) for Windows and Linux.

SMART, surface map, sector repair, MBR/GPT, cloning, `.img` export, low-level wipe, file recovery, benchmark, HPA/DCO detection. UI in **FR / EN / ES / DE**.

**Author:** [CyberCityProject](https://github.com/CyberCityProject) · [CyberCity](https://www.cybercity.icu)  
**Development log:** [JOURNAL.md](JOURNAL.md) · [JOURNAL.html](JOURNAL.html)

---

## What it is for

When a drive shows pending sectors, slow zones, or worrying SMART values: read health, map the surface, optionally refresh / reallocate blocks, clone or export an image, recover files — **without writing** until you confirm.

---

## Features

| Area | Contents |
|------|----------|
| **SMART** | Health, pending / reallocated / uncorrectable; JSON history + deltas; smartctl + home-grown USB reader (CDBs inspired by [CrystalDiskInfo](https://github.com/hiyohiyo/CrystalDiskInfo) MIT) |
| **Surface** | Green / amber / red map; pause / resume; persistent map; rescan of flagged zones |
| **Repair** | Rewrite readable blocks; optional reallocation of unreadable ones (content lost); dump before reallocation |
| **MBR / GPT** | Analysis, NTFS/FAT/exFAT/ext4 signatures, non-overlapping plan, write + restore from backup |
| **Clone** | Full disk or partitions; pre-flight plan; pause; bootable option; unreadable LBA report |
| **`.img` image** | File export (sparse when possible); pause; not on the source volume |
| **Recovery** | NTFS/FAT undelete, carving (JPEG/PNG/PDF/ZIP/Office/MP4/AVI/MKV/WAV/OLE); export forbidden on the source |
| **Wipe** | 3 levels: NIST Clear, DoD 5220.22-M, Schneier |
| **Queue** | Chain scans and image exports across multiple disks |
| **Alerts** | Throughput drop, temperature, rising pending/reallocated during a scan |
| **Benchmark** | Sequential + random reads (MB/s, latencies) |
| **HPA / DCO** | Detect-only for hidden capacity — **never** unlocks |
| **Reports** | TXT + HTML (printable as PDF) |
| **Logs** | File under `Documents/HDD Rescue/logs` |

---

## Safety

- Global **read-only** mode (header checkbox): blocks repair, partition table, clone, wipe, and image.
- Every write requires an explicit **confirmation**.
- Before table write or clone: JSON backup of the first sectors (`Documents/HDD Rescue/backups`).
- Volumes are **locked**; if they are open elsewhere, **nothing is changed**.
- On Windows, sleep is blocked while HDD Rescue is running.
- Clone / wipe / image overwrite the **target**; the source stays read-only.
- Recovered files always go to an **external** folder.

**Only use disks you own**, or for which you have authorization. A bad move on a system disk can make the machine unbootable.

---

## Requirements

- **Windows 10+** or **Linux**
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (or Visual Studio 2022+)
- **Administrator** (Windows) / **root** (Linux) for physical I/O
- Linux: `sudo apt install smartmontools`  
  Windows: `smartctl` is bundled in `tools/smartmontools` and copied at build time

---

## Build & run

### Visual Studio

1. Open `HddRescue.sln`
2. Startup project: **HddRescue.App** (executable `HddRescue`)
3. F5
4. If needed: **Relaunch as administrator**

### Command line

```bash
dotnet build HddRescue.sln -c Release
dotnet run --project src/HddRescue.App -c Release
```

Linux:

```bash
sudo apt install smartmontools
sudo dotnet run --project src/HddRescue.App -c Release
```

A mounted volume is refused for writing: unmount it first.

### Tests

```bash
dotnet test HddRescue.sln -c Release
```

---

## Runtime folders

Created under `Documents/HDD Rescue/`:

| Folder / file | Use |
|---------------|-----|
| `backups/` | Table backups / clone unreadable-LBA reports |
| `scan-maps/` | Scan maps (resume) |
| `sector-dumps/` | Dumps before reallocation |
| `logs/` | AppLog files |
| `smart-history/` | SMART history |
| `image-reports/` | Unreadable LBAs (image export) |
| `settings.json` | Language, read-only, alert thresholds |

---

## Stack

- Avalonia 11 · .NET 8 · CommunityToolkit.Mvvm
- Windows + Linux
- Layout: `src/HddRescue.Core` (domain) · `src/HddRescue.App` (UI)

---

## Limits

- Bootable MBR: no automatic BCD / `bcdboot` retarget
- Cooperative pause: the in-flight I/O block finishes before stopping
- FAT undelete: root / early clusters, not a full walk
- HPA/DCO: detect-only (depends on smartctl / USB bridge)
- This is **not** a substitute for a professional data-recovery lab on a drive with advanced mechanical failure

---

## Credits

- [CrystalDiskInfo](https://github.com/hiyohiyo/CrystalDiskInfo) — MIT (USB / SMART CDB inspiration)
- [smartmontools](https://www.smartmontools.org/) — bundled on Windows
- Avalonia, .NET

---

## License

To be set when the repository is published (MIT, another open-source license, or all rights reserved).  
Until then: © CyberCity / [CyberCityProject](https://github.com/CyberCityProject) — personal use and evaluation; redistribution follows the license you choose.
