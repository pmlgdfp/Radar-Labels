# Radar Labels

Aircraft labels with a font that is easy to read.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Radar-Labels/releases/latest) · [Manual in PDF](manual/Radar-Labels-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Radar-Labels/total?label=downloads)

![Radar Labels](images/radar-labels.png)

## Install and use, in short

1. Download [`Radar-Labels-Quick.exe`](https://github.com/pmlgdfp/Radar-Labels/releases/latest/download/Radar-Labels-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. Load the plug-in, then close and open EuroScope once.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Radar Labels** changes the font of the EuroScope labels to a radar font: upright, thin and with a plain zero. It also shows a small square in place of the next point when the aircraft goes to a place without a name.

### What it is for

- Read the labels better.
- See at once which aircraft are flying a given heading.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Radar-Labels/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Radar-Labels-Quick.exe`](https://github.com/pmlgdfp/Radar-Labels/releases/latest/download/Radar-Labels-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Radar-Labels-Setup.exe`](https://github.com/pmlgdfp/Radar-Labels/releases/latest/download/Radar-Labels-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Radar-Labels.zip`](https://github.com/pmlgdfp/Radar-Labels/releases/latest/download/Radar-Labels.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Radar-Labels.dll`](https://github.com/pmlgdfp/Radar-Labels/releases/latest/download/Radar-Labels.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Radar-Labels-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Radar Labels** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Radar-Labels-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Radar-Labels-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Radar-Labels.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Radar-Labels.dll**.
3. Click **Radar Labels** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Radar-Labels-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Radar-Labels-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Radar Labels**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The labels on the radar

![The labels on the radar](images/radar-labels-numbered.png)

| No. | What it is |
|---|---|
| **1** | First line: callsign and type. Second: level, arrow, cleared level, speed and next point. Third: indicated airspeed in tens. |
| **2** | Aircraft symbol, with the trail and the speed vector. |
| **3** | Green: coordinated with you. White: yours. |

### The small square

![The small square](images/label-square-numbered.png)

| No. | What it is |
|---|---|
| **1** | A square with another one inside, in place of the next point: the aircraft goes to a coordinate, without a named point. |
| **2** | The heading you gave it. |

### When the square appears

| What you see | Meaning |
|---|---|
| With a given heading | It stays until you remove the heading or give a direct. |
| After a direct | It appears for 5 seconds and then shows the name of the point. |
| Route with coordinates | It appears when the next point is a coordinate, such as 37N008W. |

## Step by step

### Using it

1. Load the plug-in, then close and open EuroScope once.
2. The labels change by themselves. There is nothing to set up.
3. Give a heading to an aircraft: the square appears at the end of the second line.

> [!NOTE]
> The square appears in the TopSky labels. The EuroScope files are not touched: without the plug-in everything goes back to how it was.

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Radar-Labels/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Radar-Labels
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
