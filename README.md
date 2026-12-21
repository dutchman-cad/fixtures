# CAD Fixture Recipes

We're building open, clean-room readers for native CAD files ([cadmpeg](https://github.com/cadmpeg/cadmpeg) and [SolidCraft](https://github.com/tangency-labs/solidcraft), used by [Dutchman](https://github.com/dutchman-cad/dutchman)). To test them we need small, known files made in the real apps: a block, a fillet, a flange, two parts with a mate, and a drawing of a part, each changing one thing at a time. Volunteers make them from short recipes, and every file helps.

**Portal:** https://fixtures.dutchmancad.xyz/
**Community:** [Dutchman CAD on Discord](https://discord.gg/yTcseBEdeu)

## How it works

1. **Build a tiny part.** Follow the recipe on screen. Example: P01a is a 20 × 30 mm rectangle pulled up 10 mm.
2. **Make its twin.** Open P01a, change one thing, and Save As P01b. Here, 10 mm becomes 12 mm.
3. **Upload it.** Small files are checked right away. Large files wait in a queue and are checked when a worker is free. If we have no reader for a format yet, the result says "not checkable yet". We still keep the file.

## Join in

- **Get your personal link:** join the [Discord](https://discord.gg/yTcseBEdeu) and type **/volunteer**. The link signs you in; there's no account or password.
- **Pick your app and year.** The portal walks you through each file, one per screen, with the recipe and a drawing. It takes about 15 to 45 minutes, depending on how far you go, and partial sets are welcome.
- **Drop each file on its box.** Small files are checked right away. Large files wait in a queue and are checked when a worker is free. If we have no reader for a format yet, the result says "not checkable yet". We still keep the file. Questions go to a chat with the team.
- **You choose** whether your files join a public test collection (CC0) or stay private, for testing only.

## Programs

Our **Fixture Builders** make the recipes inside each program, so nobody has to draw them by hand where a program can be scripted. We run the standard **Onshape** and **FreeCAD** sets ourselves; volunteers can still send their own Onshape designs.

For programs we can't run here, volunteers run a builder from <https://fixtures.dutchmancad.xyz/builders/>. Each builder needs a particular version:

- **Fusion**: a current installation
- **Inventor**: 2016 or newer
- **SolidWorks**: 2024 or newer (tested on 2026); a separate **SOLIDWORKS CAM** kit runs on 2018 or newer with SOLIDWORKS CAM
- **Solid Edge**: 2026
- **Alibre Design**: 28 (tested on Expert 28.1.1)
- **NX**: 2412 or newer; it covers part of the recipes and has not yet been checked on a real NX run
- **Creo**: a Creo.JS kit with the steps and expected values for every Creo fixture, and a checker that measures and packs the files you make
- **CATIA V5**: a CATScript macro for the first five supported recipes ([builder](https://fixtures.dutchmancad.xyz/builders/catia/)); it has not yet been checked on a real CATIA run, so for now send only its `results.json`

Files are wanted from more versions than the builders run on: Creo 4.0 to 13, CATIA V5 file releases 2012 to 2026, NX 12 to 2506, Solid Edge 2019 to 2026, Alibre Design 23 to 28, and older Inventor and SolidWorks releases. Where no builder runs on your version, or a builder doesn't cover a recipe yet, make it by hand from the booklet. You only need one of these programs to help. The portal shows which programs and versions are wanted most.

Drawings are wanted too: Fusion, Inventor, and SolidWorks drawings each have their own recipes, from a single view to two sheets with views at three scales and dimensions. Each drawing is sent with a DXF of its sheets; a PDF is welcome but optional.

We generate the FreeCAD sets ourselves with FreeCAD 1.0 or newer. Volunteers never need to make them. The sets for FreeCAD 0.21.2, 1.0.2, and 1.1.4 (parts, sheet metal, history recipes, FreeCAD-only recipes, and, from 1.0, assemblies) are [free to download (CC0)](https://github.com/dutchman-cad/fixtures/releases).

Each builder makes, in one run inside the program, the recipes it scripts for that program; coverage differs by builder and recipe, and the portal shows which recipes each one makes. Help script a program we can't run ourselves (Creo.JS, NX Open, CATIA automation): see [builders/](builders/).

Use something else? Tell us in [Discord](https://discord.gg/yTcseBEdeu) which program and year, and we'll add recipes for it.

## Want to help us improve?

Send us a design of your own in any CAD format. Send files up to 10 MiB to Dutchy in a DM on [Discord](https://discord.gg/yTcseBEdeu). For bigger files, type **/upload** in the DM or the server. Dutchy DMs you a private upload link for files up to 500 MB. Volunteers can also upload through **Your own files** on their private portal page: open your personal portal link, or type **/volunteer** to get one (it comes by DM).

Any CAD format is welcome. If we don't recognise a file, we ask which program made it. A STEP export is helpful but optional.

If you include a STEP export, pick AP242 if your program offers it, otherwise AP214; solid (B-rep), not mesh; the same units as the design; one file for an assembly. You choose whether your files stay private or join the public test collection (CC0).

A drawing helps too: send the drawing (Inventor .idw or .dwg, SolidWorks .slddrw, Creo .drw, CATIA .CATDrawing, or a Fusion drawing exported as a Fusion Archive, .f3z), the part or assembly it shows, and a DXF export of each sheet (or one .zip of them), all in one message; a PDF of the sheets is welcome but optional. The DXF is what we check the drawing against, so export it at scale 1:1, in millimetres, with text kept as text (not exploded), as AutoCAD 2000 or 2018 DXF.

## Test files

Public test files live in `files/<program>/<version>/`, one file per recipe and twin (`P01a.FCStd`), with a `manifest.json` per set: the recipe ID, the program build, the expected values from the booklet, what was measured, and the check result. They are CC0, so cadmpeg, other CAD readers, or anyone else may use them as an external test set.

Today that is the FreeCAD 0.21.2, 1.0.2, and 1.1.4 sets, which we make from the recipes. Volunteer files join only when their sender chose CC0, and only after a check that nothing private is inside them. The release zips are built from these folders (`tools/release/freecad-zips.sh`), so the two always match.

## Checking public pairs

Public (CC0) pairs are checked on GitHub's own runners, with the same tools and the same steps as private ones: the CAD file and its STEP export are read by cadmpeg, measured by SolidCraft, and compared. Each check leaves a short result file, the tool versions it used, and a preview picture, and keeps them for a week. The design files themselves are never attached to a check. The steps are in `.github/workflows/pair-check.yml` and `tools/pair-check/`.

## Help

Ask anything in the [Dutchman CAD Discord](https://discord.gg/yTcseBEdeu), or use the team chat inside the portal. The current booklet, v1.95 (2026-12-15), is at <https://fixtures.dutchmancad.xyz/booklet.pdf> (PDF) and is linked from the portal. Already helping and lost your link? Ask in Discord for a new one.
