# ProjectMapEditor

Önálló, CodeWalker-stílusú **MTA:SA Map Editor** Windowsra (Rust + `egui` / `wgpu`). A GTA: San Andreas térképet és a saját modelleket külön ablakban nyitja meg, játék indítása nélkül lehet benne szerkeszteni, majd `.map` és `.lua` fájlba exportálni.

---

## Mire van szükség hozzá?

- **Windows 10 / 11 (64-bit)**
- **GTA: San Andreas** telepítve (egy mappa, amiben megvan a `data/gta.dat` és/vagy `models/gta3.img`) — a program nem tartalmaz GTA fájlokat, induláskor ezt a mappát kéri be.
- **DirectX 12 / Vulkan kompatibilis videókártya** (`wgpu` rendereléshez)
- *(Opcionális)* **MTA `newmodels_red` (`mta-add-models`)**, ha egyedi ID-s objektumokat / skineket / járműveket is használsz:
  - GitHub: https://github.com/Fernando-A-Rocha/mta-add-models
- *(Opcionális)* saját `DFF / TXD / COL` modell mappák, `replace.lua`-s resource mappák, vagy `removeWorldModel` `.lua` fájlok.

---

## Telepítés és frissítés

1. Töltsd le a legfrissebb **`ProjectMapEditor_Setup.exe`** fájlt a [Releases](https://github.com/ollmannpc/ProjectMapEditor/releases) oldalról.
2. Futtasd a telepítőt. Alapértelmezés szerint ide települ:
   `%LocalAppData%\ProjectMapEditor`
   (nem kell hozzá rendszergazdai jog).
3. A beállítások a `mtasa_map_editor_config.json` fájlban maradnak az `.exe` mellett — frissítéskor nem írja felül őket.
4. **Frissítés:** a felső menüsávban a **Frissítés** gomb megnyitja a beépített GitHub Update Centert. Onnan látod az új verziót, a leírást, és egy kattintással letölti, újratelepíti, majd újraindítja a programot. *(Ha privát a repó, a Frissítési beállításoknál megadható GitHub Token.)*
5. **Eltávolítás:** a telepítési mappában lévő `Uninstall.exe` elindításával vagy a Windows Beállítások → Alkalmazások menüben. Eltávolításkor megkérdezi, hogy megtartsa-e a `config.json`-t.

---

## Mit tud jelenleg?

- **GTA:SA világ betöltése:** alap map, LOD-ok, víz, collision (`COL`) nézet, `interior` / `dimension` szűrő, látótáv állítás, gyors teleport (Los Santos, San Fierro, Las Venturas, egyedi XYZ).
- **MTA `.map` és `.lua` kezelés:** megnyitás, mentés, export, automatikus `.lua` generálás lerakás / törlés / mentés közben.
- **Remove-ok:** `removeWorldModel` `.lua` fájlok vagy teljes resource mappa (`pc_remove`) beolvasása, RWO jelölők kapcsolása.
- **Egyedi modellek:**
  - `newmodels_red` mappa betöltése ([mta-add-models](https://github.com/Fernando-A-Rocha/mta-add-models))
  - tetszőleges `DFF / TXD / COL` mappa beolvasása
  - resource mappa beolvasása `replace.lua` alapján
- **Projekt Intéző (több map egyszerre):** `.mtaproject.json` projekt vagy almappás projekt mappa megnyitása, több map együttes mentése és egységes export (`replace.lua` + `.map` + `meta.xml`).
- **Katalógus (3D / PNG):** 3D modell előnézet és textúra böngésző keresővel.
- **Beépített 3D modellező / architect eszközök:** egyszerű brush / fal rajzolás, exterior felület-kivágás és belső tér (interior shell) segédeszközök.
- **Path szerkesztő:** útvonalak/node-ok szerkesztése opcionális minimap ablakkal.

Ez még folyamatosan fejlődő verzió — nagyobb projekteknél érdemes menteni munka közben (`Ctrl+S`), és a generált `.map` / `.lua` / `meta.xml` fájlokat tesztelni MTA szerveren is.

---

## Alap irányítás és gyorsbillentyűk

| Billentyű | Művelet |
| --- | --- |
| `Q` | Kijelölés mód |
| `1` | Mozgatás |
| `2` | Forgatás |
| `3` | Méretezés |
| `F` | Fókusz a kijelölt elemre |
| `Ctrl + S` | Mentés |
| `Ctrl + Z` | Visszavonás |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Újra |
| `Ctrl + D` | Duplikálás |
| `Delete` | Törlés |
| `Esc` | Aktív rajzolási / kivágási mód bezárása |

---

## Fordítás forrásból és kiadás készítése

Ha magad akarod lefordítani (Rust toolchain szükséges, Windows GNU / MinGW + `windres`):

```cmd
cargo build --release
```

A kész bináris a `target\release\mtasa_map_editor.exe` lesz.

### Telepítő és GitHub Release készítése

A gyökérben lévő `release.cmd` végigviszi a folyamatot (beépített .NET `csc.exe`-t használ, külső telepítőkészítő nem kell hozzá):

- `[1]` teljes release build + helyi teszt telepítő (`dist\ProjectMapEditor_Setup.exe`)
- `[2]` gyors újracsomagolás a meglévő `target\release\mtasa_map_editor.exe`-ből
- `[3]` verzióléptetés `Cargo.toml`-ban + build + feltöltés GitHub Releases-re (`gh` CLI vagy `GITHUB_TOKEN` környezeti változóval / beillesztett tokennel)

Parancssori kapcsolók: `release.cmd --test`, `release.cmd --repack`, `release.cmd --publish`.
