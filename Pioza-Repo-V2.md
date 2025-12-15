# Pioza Repo V2

**Pioza Repo V2** is a web-hosted directory containing a required manifest, media and game files. It contains a required set of files for the launcher to recognize.

## Repository Manifest

Example Repo V2 JSON can be found at:
https://storage.shieldowskyy.pl/cdn/v2/shipping/games.json

Contains:
- `games.json` - file with repo metadata and links to games repositories

> **Note:** Square brackets are important!

```json
[
    {
        "Name": "shipping",
        "ManifestName": "Pioza Manifest",
        "ManifestDesc": "A default Pioza Launcher Manifest.",
        "ManifestVersion": 2,
        "MinSupportedVersion": 70,
        "GamesURLs": {
            "PixelRunner": "https://storage.shieldowskyy.pl/cdn/PixelRunner/",
            "FlipFlopDrift": "https://storage.shieldowskyy.pl/cdn/FlipFlopDrift/"
        },
        "customMeta": {
            "": ""
        }
    }
]
```

## Game Manifest

**Game Manifest** must follow specified directory structure

### Example Structure

Example PixelRunner game repository can be found at:
- Repository: https://storage.shieldowskyy.pl/cdn/PixelRunner/
- Windows build: https://storage.shieldowskyy.pl/cdn/PixelRunner/Windows.zip

### Required Files

- **`game.json`** - (NAME MUST ALWAYS BE `game.json`) contains all game text metadata and required game startup commands + localized name and description
- **`meta/`** directory containing:
  - **`icon.jpg`** - game icon 512x512px
  - **`background.jpg`** - main game background in main panel 16:9 (preferably 1080p)
  - **`effect.mp3`** (optional) - short sound effect when game selected in UI (192kbps or more)
  - **`theme.mp3`** (optional) - background music when game selected in UI (192kbps or more)
  - **`screens/`** directory containing:
    - `screen0.jpg`
    - `screen1.jpg`
    - `screen2.jpg`
    - ...
- **`Platform.zip`** - e.g., `Windows.zip`, file containing game files with `version.txt` in root directory (for launcher to get info about downloaded version of the game). If your game does not support Linux, you can just symlink Windows.zip to Linux.zip on webserver and launcher will automatically handle this situation based on the [Proton section](https://github.com/Shieldowskyy/PiozaLauncher/wiki/Pioza-Repo-V2#proton-on-linux) of game.json file. **For Android, just upload whole game packed in single universal Android.apk binary!**
- **`version.txt`** - file containing latest game version to inform launcher if `Platform.zip` file needs to be downloaded. Must contain only int values! Not: `1.0.0` but rather `100`
- **`checksum-PlatformName.txt`** (optional but recommended) checkum file containing checksum and filename for each game file. eg. ``617ce8adf6660f00d0330a89ad7cd642  DSHrunnerGame.sh``

### game.json Structure

```json
[
    {
        "name": "PixelRunner",
        "gameID": "PixelRunner",
        "executableNames": {
            "Windows": "DSHrunnerGame.exe",
            "Linux": "DSHrunnerGame.sh"
        },
        "exeNamesForTracking": {
            "Windows": "DSHrunnerGame.exe",
            "Linux": "DSHrunnerGame-Linux-Shipping"
        },
        "gameURLs": {
            "Windows": "https://storage.shieldowskyy.pl/cdn/PixelRunner/",
            "Linux": "https://storage.shieldowskyy.pl/cdn/PixelRunner/"
        },
        "gameTitle": {
            "en": "PixelRunner: Oldschool Edition",
            "pl": "PixelRunner: Oldschool Edition"
        },
        "devName": {
            "en": "DashoGames",
            "pl": "DashoGames"
        },
        "description": {
            "en": "Immerse yourself in the rhythm of stunning music during an endless run to glory! Compete with friends for the top spot and collect all achievements. Gather a full collection of skins and music packs to spice up your adventure. Unlock new maps and explore fresh locations.\\nYou can do all of this in PixelRunner!\\n\\nThis game uses the Unreal Engine 5.\\n\\nUnreal Engine is a trademark or registered trademark of Epic Games, Inc.",
            "pl": "Zatop się w rytm oszałamiającej muzyki podczas niekończącego się biegu ku chwale! Rywalizuj z przyjaciółmi w walce o pierwsze miejsce i zbieraj wszystkie osiągnięcia. Zbierz całą kolekcję skórek i pakietów muzycznych, aby urozmaicić swoją przygodę. Odblokuj nowe mapy i przemierzaj nowe lokacje.\\nTo wszystko możesz zrobić w PixelRunner!\\n\\nTa gra wykorzystuje silnik Unreal Engine 5.\\n\\nUnreal Engine jest zastrzeżonym znakiem towarowym firmy Epic Games, Inc."
        },
        "changelog": {
            "en": "PixelRunner: Oldschool Edition!\\nChanges:\\n- Added new DSH Crew skin pack",
            "pl": "PixelRunner: Oldschool Edition!\\n Zmiany:\\n- Dodano nowy pakiet skinów EkipyDSH"
        },
        "supportedPlatforms": [
            "Windows",
            "Linux"
        ],
        "minimumReqs": {
            "en": "Operating System: Windows 10 64-bit (version 1703 or newer)\\nProcessor: Quad-core Intel or AMD at 2.5 GHz or higher\\nRAM: 8 GB\\nGraphics Card: DirectX 11 compatible",
            "pl": "System operacyjny: Windows 10 64-bit (wersja 1703 lub nowsza)\\nProcesor: Czterordzeniowy Intel lub AMD o taktowaniu 2,5 GHz lub wyższym\\nPamięć RAM: 8 GB\\nKarta graficzna: Kompatybilna z DirectX 11"
        },
        "videoURLs": [
            "https://www.youtube.com/embed/171q3Lp11Zk"
        ],
        "customMeta": {
            "": ""
        }
    }
]
```

Example ready to publish tree of PixelRunner game repo:

```tree
├── game.json
├── meta
│   ├── background.jpg
│   ├── effect.mp3
│   ├── icon.jpg
│   └── screens
│       ├── screen0.jpg
│       ├── screen1.jpg
│       ├── screen2.jpg
│       ├── screen3.jpg
│       └── screen4.jpg
├── version.txt
├── checksum-Linux.txt
├── Linux.zip
├── checksum-Windows.txt
└── Windows.zip
```

### Important Notes

- **gameURLs**: `Platform.zip` files can be hosted somewhere else if you want to host metadata on something like Cloudflare Pages (which limits max filesize to 25MB)
- **New lines**: For new lines in description, changelog and requirements, please use `\\n` for correct handling in launcher UI
- **Content-Length**: Web server must include `Content-Length` parameter for launcher to correctly show download progress and game size before download

### Proton on Linux
If your game only supports Windows but you want it to be available on Linux as well, you can allow it to be downloaded and run using Proton. To do this, you need to include the following information in the Platform sections:

```json
		"ExecutableNames":
		{
			"Windows": "FlipFlopDrift.exe",
			"LinuxWine": "FlipFlopDrift.exe"
		},
		"ExeNamesForTracking":
		{
			"Windows": "FlipFlopDrift.exe"
		},
		"GameURLs":
		{
			"Windows": "https://storage.shieldowskyy.pl/cdn/FlipFlopDrift/",
			"Linux": "https://storage.shieldowskyy.pl/cdn/FlipFlopDrift/"
		},
```
and also below in SupportedPlatforms section but keep in mind that this is only UI/UX info and it makes no difference for detecting if the game is for desired platform.
```json
		"SupportedPlatforms": [
			"Windows",
			"Linux (Wine)"
		],
```
also you may need to include winetricks section for proton dependencies. It can be included in **customMeta** section like this:
```json
		"CustomMeta":
		{
			"winetricks": "vcrun2015 vcrun2017 vcrun2019 d3dx11 d3dcompiler_47 dxgi dotnet48 dinput xinput corefonts"
		}
```

A full proton supported game.json can be found at:
https://storage.shieldowskyy.pl/cdn/SCPTheEndurance/game.json

## Tools for Creating Repositories

### Pioza Repo Manifest Creator

In the repository [**Tools**](https://github.com/Shieldowskyy/PiozaLauncher/tree/main/Tools) folder you can find the **Pioza Repo Manifest Creator** app. It contains a GUI which validates JSON structure and helps maintain existing `reponame.json` files.

<img alt="obraz" src="https://github.com/user-attachments/assets/f694c6a1-7030-4c9e-ab57-0eca1452bf82" />


### Pioza Game Manifest Creator

In the same folder you can find the **Pioza Game Manifest Creator** app. It will help you maintain a game repository.

<img alt="obraz" src="https://github.com/user-attachments/assets/f478d7bd-1cd3-450c-9e58-6591e3f90ac2" />

### Pioza Meta Creator
**Pioza Meta Creator** is a tool for preparing metadata for games in Pioza Launcher. It contains all the required fields that you need to prepare before uploading media to the server. It automatically converts files to required formats and manages existing metadata.

<img alt="obraz" src="https://github.com/user-attachments/assets/9af6d309-e5b5-4821-bde2-50b44cfc9c5a" />

### Pioza Game Package Creator

**Pioza Game Package Creator** is a tool that allows you to package game archives for specific platforms. It automatically creates `version.txt` which makes updating easier, and packages `.zip` in the required *deflate* format, preventing launcher incompatibility with the package. Additionally, it detects if the correct executable file is in the directory and allows you to select the compression level.

<img alt="obraz" src="https://github.com/user-attachments/assets/b3e130ce-955a-4fcb-9d69-3e048bd591bf" />