# Nobyrune-NX
![Nobyrune-NX Icon](icon.png)

> Multi-chapter Nintendo Switch port builder for **Nobyrune (Chapters 1–3)** running natively on Horizon OS (`2022.0.3.104`). By **Noby & SemikMakesStuff**.

---

## THE [[#1 Rated Nintendo Switch Port 1997]]!!

HEY      EVERY      !! IT'S ME!! EV3RY BUDDY'S FAVORITE [[Number 1 Rated Salesman1997]] BRINGING YOU THE [[Hyperlink Blocked]] YOU'VE BEEN WAITING FOR: **[[Nobyrune (Chapters 1–3)]]** RUNNING [[100% Native]] ON YOUR [[Nintendo Switch™]]!!

CRAFTED BY THE [[Big Shots]] AT **Noby & SemikMakesStuff**!! NOW WITH:
* [[Smooth Tastes]] OF MULTI-CHAPTER SELECTION!!
* [[Sweet, Sweet]] CUSTOM MUSIC & SOUND EFFECTS!!
* [[Certified Fresh]] CUSTOM DIALOGUE & SAVES!!
* FULL [[Joy-Con™]] CONTROLS (NO [[Strings Attached]])!!

## [[BIG SHOT]] COMPATIBILITY STATUS
| CHAPTER | STATUS | [[Customer Satisfaction]] |
| :--- | :--- | :--- |
| **[[Chapter 1]]** | **[[100% WORKING!!]]** | TESTED ON REAL [[Nintendo Switch]] HARDWARE!! |
| **[[Chapter 2]]** | **[[100% WORKING!!]]** | TESTED ON REAL [[Nintendo Switch]] HARDWARE!! |
| **[[Chapter 3]]** | **[[100% WORKING!!]]** | TESTED ON REAL [[Nintendo Switch]] HARDWARE!! |

## WHAT YOU NEED TO MAKE A [[Specil Deal]]
TO KEEP THIS REPO FREE OF [[DMCA Takedown Notice]]S, YOU MUST SUPPLY YOUR OWN [[Wacky Stacks]] OF FILES:
1. A PC COPY OF **[[Nobyrune]]** (Chapters 1–3)
2. YOUR OWN [[Nintendo Switch]] DUMP OF **DELTARUNE (`2022.0.3.104` / 2022 LTS)** (`exefs`, `options.ini`, AND `preselected_user`)
3. YOUR CONSOLE'S **`prod.keys`** (DUMPED VIA [[Lockpick_RCM]])
4. **`hacBrewPack`** (FOR PACKING YOUR [[Brand New]] `.nsp`!!)

## [[Hyperlink Blocked]] FOLDER LAYOUT
BEFORE RUNNING THE BUILD SCRIPT, ARRANGE YOUR [[Little Sponge]] FILES LIKE THIS:

```text
Nobyrune-NX/
├── Data/
│   └── prod.keys
├── Tools/
│   └── hacbrewpack.exe
├── nobynx/
│   ├── ctrl/
│   │   ├── control.nacp
│   │   └── icon_AmericanEnglish.dat
│   ├── exefs/              # Extracted 2022.0.3.104 Switch DELTARUNE exefs
│   └── romfs/
│       ├── chapter1_switch/  # game.win, lang/, options.ini, preselected_user, .ogg files
│       ├── chapter2_switch/  # game.win, lang/, options.ini, preselected_user, .ogg files
│       ├── chapter3_switch/  # game.win, lang/, options.ini, preselected_user, .ogg files
│       ├── mus/              # Custom & game .ogg tracks
│       ├── game.win          # Chapter Select launcher
│       ├── options.ini
│       └── preselected_user
└── build.ps1
```

## HOW TO BECOME A [[BIG SHOT]] (BUILD & INSTALL)
1. DROP YOUR FILES INTO THE [[Specil]] FOLDERS SHOWN ABOVE!!
2. RUN **`build.ps1`** IN POWERSHELL TO PATCH `main.npdm` AND `control.nacp` (`Title ID: 01001c569f058000`) AND PACK **`nobynx/out/01001c569f058000.nsp`**!!
3. TRANSFER **`01001c569f058000.nsp`** TO YOUR [[Nintendo Switch]] AND INSTALL IT VIA **DBI** OR **TINFOIL**!!
4. [[ENJOY YOUR NEW]] PORT!!

## FOUND A [[Little Glitch]]??
OPEN AN **ISSUE** ON GITHUB WITH THE [[Chapter Number]] AND WHAT WENT WRONG — I'LL FIX IT FASTER THAN YOU CAN SAY **[[KROMER]]**!!

## [[Credits]]
* **[[Nobyrune]] Mod & Assets:** Noby
* **[[Nintendo Switch]] Port & Builder:** SemikMakesStuff
* **Original [[DELTARUNE]]:** Toby Fox

