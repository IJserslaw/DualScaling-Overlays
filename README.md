# DualScaling-Overlays
RTSS / RivaTuner Overlay
## Overview
**DualScaling**  is a collection of minimalistic and detailed overlay presets for **RTSS**, designed to track performance primarily on **LSFG Dual-GPU** builds

Supports both **Dedicated** and **Integrated** GPUs

Also can be used to benchmark performance of an **SLI/Crossfire** config, dedicated **PhysX** card etc.

But nothing stops you from using it with **Single-GPU**
### DualScaling64 (and "DualScalingC&T - Bars"):
![](images/DS-64.png)
### DualScalingMini - Style 1:
![](images/DS-Mini_Style_1.png)
### DualScalingMini - Style 2:
![](images/DS-Mini_Style_2.png)
### DualScalingMini - Style 3:
![](images/DS-Mini_Style_3.png)
# Installation
## Prerequisites
### ◉ RivaTuner Statistics Server (RTSS)
This overlay presets were made for **RTSS**, so you need to install it first

It can be bundled together with **MSI Afterburner**, or you can download it separately from:

https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/
### ◉ HWiNFO64
For some features in **"DualScaling64"** and **"DualScalingC&T"** presets you will need HWiNFO64

You can download it from:

https://www.hwinfo.com/download/

Then, run HWiNFO64 with sensors, and turn on "Shared Memory Support":
1) Click on the **Cog** button (Configure Settings)
2) Go to **"Main Settings"**
3) And turn on **"Shared Memory Support"**
## Installation of DualScaling
Download latest **DualScaling** release, and open/extract .zip archive

Also, you can use included readme.txt as a guide to my presets
### ◉ Step 1:
Paste folder **"Plugins"** inside of your RTSS folder
- Path to it may look like this: `C:\Program Files (x86)\RivaTuner Statistics Server`
### ◉ Step 2:
Run **RTSS.exe**, and do next things:

**Configure font (optional)**
1) Click on **"Raster 3D"** button
2) Choose and apply font:
- (**Consolas**/Bold/8 - 720p / 1440p / 2160p etc.)
- (**Consolas**/Bold/12 - 1080p / 2160p etc.)
- (Also you can use **Unispace**)
3) Set **"On-Screen Display Zoom"** (slider) to recommended factor values:
- (1 for 720p / 1080p) 
- (2 for 1440p) 
- (3 for 2160p(4K))

**Open OverlayEditor.dll**
1) Click on **"Setup"**
2) Go to **"Plugins"**
3) And open **"OverlayEditor.dll"**
### ◉ Step 3:
**Load preset in OverlayEditor:**
1) Go to **"Layouts"** and click **"Load"** (**Ctrl+L**) 
2) Choose one of presets
- Default path to overlays folder: `.\RivaTuner Statistics Server\Plugins\Client\Overlays`


**If you unsure which preset to choose:**
- **"DualScalingMini"** - Quick and simple, needs only **RTSS** (Good for beginners)

- **"DualScaling64"** - More detailed, require manual adjustments, needs **HWiNFO64** for some features (Use it only if you familiar with **OverlayEditor.dll**)

- **"DualScalingC&T"** - Optional preset, meant to be merged into **"DualScaling64"**
## Optional
**"DualScalingC&T"** are additional presets, that can be merged to other presets (eg. "DualScaling64")

To add one of them:
1) Go to **"Layouts"** and click **"Merge"** (Ctrl+M)
2) Choose one of **"DualScalingC&T"** presets
3) Automatic core detection:
- (a)  Run **HWiNFO64** for automatic core layout detection
- (b) Override core count in **"Data sources"** (Ctrl+D)
4) Remove unwanted layers to keep it clean
5) Save your preset as separate file to keep any changes (Ctrl+Shift+S)

(Only **"Bars"** and **"Graphs"** can automatically detect your CPU core layout using HWiNFO64/Override)
