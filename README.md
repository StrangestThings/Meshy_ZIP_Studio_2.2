# Meshy ZIP Studio

[Deutsch](README.md) · **English** · [User manual (PDF)](docs/Meshy_ZIP_Studio_2.2_User_Manual_EN.pdf) · [Handbuch (PDF)](docs/Meshy_ZIP_Studio_2.2_Handbuch_DE.pdf) · [Changelog](CHANGELOG.md)

Open a folder of Meshy ZIPs, inspect the models in 3D and export your selection for Unreal Engine. Meshy ZIP Studio reads FBX files and textures directly from the archives and leaves the original ZIPs untouched.

**Version 2.2** · Windows · Python 3.10+ · German interface · Optional GPU acceleration

![Meshy ZIP Studio 2.2 with two archives loaded. Kuri_Alloy is checked for export and shown under neon lighting.](docs/images/studio-2.2.png)

## Export your first model

The German labels below match the controls in the application.

1. Choose **Code → Download ZIP** and extract the entire project. Leave the two model ZIPs inside `Beispiel` (samples) intact.
2. Double-click `Start_Meshy_ZIP.bat`. You need Python 3.10 or later with Tcl/Tk and pip. The launcher downloads and installs [Pillow and NumPy](requirements.txt) if needed.
3. Click **ZIP-Ordner öffnen** (open ZIP folder) and select `Beispiel`. Click **Keine** (none), check only `Kuri_Alloy` and click its name.
4. Left-drag to rotate the model. In PBR mode, right-drag to turn the light. Zoom with the wheel and click **Vorschaubild** (thumbnail) to save the view.
5. Choose the **Unreal Engine** profile, click **Exportieren (1)** (export) and confirm the destination. Open **Galerie** (gallery) to review the result.

The default output folder is `Beispiel\Meshy_Export\Kuri_Alloy`. The gallery opens locally in your browser.

> **Check the selection before exporting**  
> The highlighted row controls the preview. Checkboxes determine which models get exported. Checked models stay in the batch even when the search filter hides them.

## Inspect materials and lighting

Compare the same robot under three lighting presets with the camera held in place.

| Softbox | Abendlicht (evening light) | Neon |
| :---: | :---: | :---: |
| ![Kuri in soft studio light](docs/images/softbox.png) | ![Kuri under warm evening light](docs/images/abendlicht.png) | ![Kuri with colored reflections](docs/images/neon.png) |

- Toggle **Normal**, **Metallic** and **Rauheit** (roughness) individually. For packed masks, Studio reads roughness from green and metallic from blue.
- Open **Licht …** (lighting) to adjust the light angle, exposure and normal strength. Press **F11** to enlarge the viewer. Use **Drahtgitter** (wireframe) and **UV-Schachbrett** (UV checkerboard) to inspect geometry and UVs.
- **Grafik → Auto** checks whether the GPU supports OpenGL 3.3 or later when you open the first model. Studio falls back to the CPU if necessary. **GPU · Info** identifies the graphics device. **CPU · Info** explains why the CPU is active. Launch `Start_Meshy_CPU.bat` to skip GPU detection.

## Process your own ZIPs

Each archive needs **one binary FBX** with static geometry and **one base color PNG**. For `Robot.fbx`, use either `Robot.png` or `Robot_basecolor.png`. Textured previews require UV coordinates.

Open **Dateien …** (files) to check the detected maps and output names. Press **F2** to rename a model. **Namen nummerieren** (add numeric suffixes) suggests available names for duplicates and occupied destinations. Existing model folders are preserved.

The Unreal profile creates one folder per model with the FBX, PNGs, import script, `unreal_import.json` and `Export.csv`. Optional outputs include a second FBX with external texture paths, JPEG copies and a thumbnail.

## Import into Unreal Engine

Enable the **Python Editor Script Plugin** in Unreal Editor. Try one model in a test project first.

| Goal | Steps |
| --- | --- |
| One model | Choose **Execute Python Script** and open `Import_Meshy_UE.py` **from the exported model folder** beside `unreal_import.json`. |
| Entire destination | In Studio, click **UE-Befehl kopieren** (copy UE command). In the Unreal Editor **Output Log**, select **Python** as the input mode, paste the command and press Enter. |

Batch import processes all Unreal exports in the destination. The script skips existing Unreal folders. For the sample, look for the mesh and material under `/Game/Meshy/Kuri_Alloy`.

**Import limits**  
The script combines submeshes into one static mesh and assigns a shared material to all slots. Import skeletal meshes, animation and multiple independent texture sets manually.

**If the external FBX export fails**  
If an internal texture reference cannot be matched to a PNG, check **Dateien …**. For Unreal import, you can turn off **Externe FBX** (external FBX). The script uses `*_MaterialSlotsOnly.fbx`.

## Other tools and tests

`Start_Meshy_Tool.bat` opens the separate folder renamer for unpacked models. **It renames original files in place.** Work on a copy because existing FBX texture links can break. See page 13 of the [English manual](docs/Meshy_ZIP_Studio_2.2_User_Manual_EN.pdf).

Run the tests from the extracted project folder.

```powershell
py -3 -m unittest discover -s tests -v
```

When reporting a problem, include the exact error message, the version and the steps to reproduce it. For rendering issues, also include the details shown under **GPU · Info** or **CPU · Info**.
