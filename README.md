<div align="center">

<img src="assets/projectmapeditor.png" alt="ProjectMapEditor Logo" width="200" />

# ProjectMapEditor

**Önálló, CodeWalker-stílusú MTA:SA Map Editor Windowsra.**  
Rust + `egui` / `wgpu` alapokon — GTA:SA map és egyedi modellek szerkesztése játék indítása nélkül.

[![Release](https://img.shields.io/github/v/release/ollmannpc/ProjectMapEditor?style=flat-square&color=d6801c&label=Verzi%C3%B3)](https://github.com/ollmannpc/ProjectMapEditor/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ollmannpc/ProjectMapEditor/total?style=flat-square&color=2e8a4c&label=Let%C3%B6lt%C3%A9s)](https://github.com/ollmannpc/ProjectMapEditor/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-1f6feb?style=flat-square)](#követelmények)
[![Built with Rust](https://img.shields.io/badge/Rust-egui%20%2F%20wgpu-b7410e?style=flat-square&logo=rust&logoColor=white)](#fordítás-forrásból)
[![MTA:SA](https://img.shields.io/badge/MTA%3ASA-Map%20Editor-orange?style=flat-square)](https://multitheftauto.com/)

[Letöltés](https://github.com/ollmannpc/ProjectMapEditor/releases/latest/download/ProjectMapEditor_Setup.exe) ·
[Kiadások](https://github.com/ollmannpc/ProjectMapEditor/releases) ·
[Követelmények](#követelmények) ·
[Funkciók](#funkciók) ·
[Irányítás](#irányítás) ·
[Fordítás](#fordítás-forrásból)

</div>

---

## Követelmények

| Összetevő | Leírás |
| --- | --- |
| **Operációs rendszer** | Windows 10 / 11 (64-bit) |
| **GTA: San Andreas** | Telepített játék mappa (`data/gta.dat` és/vagy `models/gta3.img`). A program nem tartalmaz GTA fájlokat. |
| **Videókártya** | DirectX 12 / Vulkan támogatás (`wgpu` rendereléshez) |
| **Egyedi modellek** *(opcionális)* | [`newmodels_red` / `mta-add-models`](https://github.com/Fernando-A-Rocha/mta-add-models) mappa, saját `DFF / TXD / COL` mappák vagy `replace.lua`-s resource-ok |
| **Remove fájlok** *(opcionális)* | `removeWorldModel` `.lua` fájl vagy teljes remove resource mappa |

---

## Telepítés és frissítés

1. Töltsd le a **`ProjectMapEditor_Setup.exe`** telepítőt:  
   **[⬇ Legújabb verzió letöltése](https://github.com/ollmannpc/ProjectMapEditor/releases/latest/download/ProjectMapEditor_Setup.exe)** *(vagy válogass a [Releases](https://github.com/ollmannpc/ProjectMapEditor/releases) oldalon)*.
2. Futtasd a telepítőt — alapértelmezetten ide kerül:
   ```text
   %LocalAppData%\ProjectMapEditor
   ```
   *(Nem kér rendszergazdai jogot, hoz létre Asztali és Start menü parancsikont, és megjelenik a Windows Alkalmazások listában.)*
3. Indítás után add meg a **GTA: San Andreas** mappád helyét.

> [!NOTE]
> A beállítások a `mtasa_map_editor_config.json` fájlban vannak az `.exe` mellett. Frissítéskor **nem írja felül** őket.

<details>
<summary><b>Beépített GitHub Update Center</b></summary>

<br>

A felső menüsávban a **Frissítés** gombra kattintva megnyílik a beépített frissítő:
- Összehasonlítja a telepített verziót a GitHub Releases legfrissebb kiadásával.
- Indításkor automatikusan ellenőriz *(kikapcsolható)*.
- Megmutatja a kiadás leírását, a letöltési méretet és a korábbi kiadások listáját.
- Egy kattintással letölti a `ProjectMapEditor_Setup.exe`-t, újraindítja a programot a friss verzióval, a beállításokat pedig meghagyja.
- Privát repó esetén a **Frissítési beállítások** alatt opcionálisan megadható egy GitHub Token.

</details>

<details>
<summary><b>Eltávolítás</b></summary>

<br>

Indítsd el a telepítési mappában lévő `Uninstall.exe` fájlt, vagy távolítsd el a **Windows Beállítások → Alkalmazások** menüben. Eltávolításkor megkérdezi, hogy megtartsa-e a `mtasa_map_editor_config.json` beállításfájlt.

</details>

---

## Funkciók

| Terület | Mit tud jelenleg? |
| --- | --- |
| **3D Világ & Kamera** | Teljes GTA:SA map betöltése, LOD-ok, víz, `COL` (collision) nézet, 2-oldalas render, `interior` / `dimension` szűrő, állítható látótáv, gyors teleport (LS / SF / LV / saját XYZ) |
| **MTA `.map` & `.lua`** | Megnyitás, mentés, export, opcionális automatikus `.lua` generálás lerakás / törlés / mentés közben |
| **World Remove** | `removeWorldModel` `.lua` fájl vagy teljes mappa (`pc_remove`) betöltése háttérben, RWO jelölők kapcsolása |
| **Egyedi modellek** | `newmodels_red` ([`mta-add-models`](https://github.com/Fernando-A-Rocha/mta-add-models)), tetszőleges `DFF / TXD / COL` mappa, illetve `replace.lua` alapú resource mappa beolvasása |
| **Projekt Intéző** | Több `.map` egyben (`.mtaproject.json` vagy almappás mappa), közös mentés és egységes export (`replace.lua` + `.map` + `meta.xml`) |
| **Katalógus (3D / PNG)** | 3D modell előnézet és textúra böngésző keresővel |
| **Modellező & Architect** | Brush / fal rajzolás, exterior felület-kivágás és belső tér (`interior shell`) segédeszközök |
| **Path szerkesztő** | Útvonalak és node-ok szerkesztése opcionális minimap ablakkal |

> [!TIP]
> A program folyamatosan fejlődik — nagyobb projekteknél érdemes gyakran menteni (`Ctrl + S`), és az exportált `.map` / `.lua` / `meta.xml` fájlokat éles használat előtt MTA szerveren is kipróbálni.

---

## Irányítás

| Billentyű | Művelet |
| :---: | --- |
| `Q` | Kijelölés mód |
| `1` | Mozgatás (Move gizmo) |
| `2` | Forgatás (Rotate gizmo) |
| `3` | Méretezés (Scale gizmo) |
| `F` | Fókusz a kijelölt elemre |
| `Ctrl + S` | Mentés |
| `Ctrl + Z` | Visszavonás |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Újra |
| `Ctrl + D` | Duplikálás |
| `Delete` | Törlés |
| `Esc` | Aktív rajzolási / kivágási mód bezárása |

---

## Hasznos linkek

- **GitHub repó:** https://github.com/ollmannpc/ProjectMapEditor
- **Kiadások / Telepítő:** https://github.com/ollmannpc/ProjectMapEditor/releases
- **Egyedi modellek (`newmodels_red` / `mta-add-models`):** https://github.com/Fernando-A-Rocha/mta-add-models
- **Multi Theft Auto:** https://multitheftauto.com/

---

## Fordítás forrásból

<details>
<summary><b>Build és kiadás készítése (`release.cmd`)</b></summary>

<br>

**Előfeltételek:** Rust toolchain (`x86_64-pc-windows-gnu` / MinGW) + `windres` (a `.exe` ikon beágyazásához).

```cmd
cargo build --release
```

A lefordított program: `target\release\mtasa_map_editor.exe`.

**Telepítő és GitHub Release készítése** *(külső installer eszköz nem kell, a beépített .NET `csc.exe`-t használja)*:

Futtasd a gyökérben lévő **`release.cmd`** fájlt:
- `[1]` Teljes release build + helyi teszt telepítő (`dist\ProjectMapEditor_Setup.exe`)
- `[2]` Gyors újracsomagolás a meglévő `target\release\mtasa_map_editor.exe`-ből
- `[3]` Verzióléptetés a `Cargo.toml`-ban + build + feltöltés GitHub Releases-re (`gh` CLI vagy `GITHUB_TOKEN`)
- `[4]` `dist` mappa megnyitása

Parancssori kapcsolók:
```cmd
release.cmd --test
release.cmd --repack
release.cmd --publish
```

</details>

---

<div align="center">

<sub><b>ProjectMapEditor</b> · Készítette: <a href="https://github.com/ollmannpc">ollmannpc</a></sub>

</div>
