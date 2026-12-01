# ps-patch-miami-complete-edition (`v4.0`)

<p align="center">
  <strong>Complete merged XML patch pack for Grand Theft Auto VI (PS5) &mdash; PS Patch System</strong><br>
  <a href="#-english">🇬🇧 English</a> &nbsp;&middot;&nbsp; <a href="#-polski">🇵🇱 Polski</a>
</p>

- **Supported Title ID:** `PPSA38500`
- **Target ELF:** `eboot.bin`
- **App Version:** `mask` *(supports **`01.002.001`** & **`01.002.002` Ultimate**)*
- **Total Patches:** **66** (zero unexpected byte conflicts verified across all patches)
- **Interactive XML Generator:** 👉 **[Open Custom PPSA38500.xml Generator](https://defiater.github.io/ps-patch-miami-complete-edition/)** *(pick patches, auto-resolve conflicts, download `PPSA38500.xml`)*

---

## 🇬🇧 English

### 📦 Installation (PS Patch System)

> [!TIP]
> **Recommended: Use the Interactive XML Generator!** 👉 **[https://defiater.github.io/ps-patch-miami-complete-edition/](https://defiater.github.io/ps-patch-miami-complete-edition/)**
> Instead of enabling everything manually, pick only the patches you want on the site — it **automatically resolves mutually exclusive options**, checks for **0 byte conflicts**, warns about controller combo overlaps, and generates a clean custom `PPSA38500.xml` ready to copy to your PS5.

1. Download your custom **`PPSA38500.xml`** from the **[XML Generator](https://defiater.github.io/ps-patch-miami-complete-edition/)** *(recommended)* or grab the full pack from the [v4.0 Release](https://github.com/deFIATer/ps-patch-miami-complete-edition/releases/tag/v4.0).
2. Transfer it to your PS5 via FTP or USB file manager to:
   ```text
   /data/user/patches/xml_prospero/PPSA38500.xml
   ```
3. Open **PS Patch System**, select **`PPSA38500`**, and enable the patches you want.
4. Launch **Grand Theft Auto VI**.

> [!WARNING]
> **Avoid enabling conflicting (mutually exclusive) patches at the same time:**
> - **FPS / Presets:** Choose **only one** (`60 FPS`, `40 FPS`, `Unlock FPS`, `60 FPS Unlock`, `EizoVoid 768x432`, or one of the `HSgod v1.21` Fat/Slim/Pro presets).
> - **Resolution:** Choose **only one** (`1080p`, `720p`, `emporeoo` Internal Resolution, or an `HSgod`/`EizoVoid` preset).
> - **PS5 Pro Preset:** Choose **only one** (`PS5 Preset on PS5 Pro with TAA` *or* `PS5 preset on PS5 Pro with PSSR`).
> - **HSgod Shadows & Draw Distance:** Choose **only one** level (`Level 1 / 2 / 3`; `75% / 80%`).
> - **Motion Blur:** Choose **only one** (`No Motion Blur` by ZiZc3 *or* `HSgod v1.21 | Motion blur off`).
> - **Weather Fix:** Choose **only one** (`Weather fix` story-aware *or* `Weather fix Classic`).
> - **Ultrawide:** Choose **only one** (`Ultrawide 21:9` *or* `Ultrawide 32:9`).
> - **Vignette:** Choose **only one** (`No Vignette` *or* `Disable Vignette`).
> - **Lucia Model Swap:** Choose **only one** (`Mandy replaces Lucia` *or* `Vicky replaces Lucia`).
> - **ANZ Censorship:** Choose **only one** (`Uncensored` *or* `Remove Regional Censorship`).
> - **First Person:** Choose **only one** (`First person` `R3 + D-pad Right` *or* `First Person Toggle (Triangle + Circle)`). **Tip:** if you also use **Classic GTA Cheat Codes**, use **`First Person Toggle (Triangle + Circle)`** by `emporeoo`, because `First person` by `ZiZc3` shares `R3 + D-pad Right` with arming cheat input.
> - **Freecam vs Nearby NPCs:** `Freecam` (`R3 + D-pad Left`) and `No clothing (Nearby NPCs)` (`D-pad Left + R3`) share the same DualSense combo.

---

### 🎮 Button Combos & Cheat Codes Guide (DualSense PS5)

#### Quick Toggle Combos (Hold + Press)

| Feature | DualSense Combo | What it does |
| --- | --- | --- |
| **No clothing (Player)** `v2.2` | Hold <kbd>⬇️ D-pad Down</kbd> + <kbd>R3</kbd> | Toggles clothes **OFF / BACK ON** for Jason / Lucia / Mandy / Vicky *(fixes story script re-dressing Lucia in v2.2)* |
| **No clothing (Nearby NPCs)** `v2.1` | Hold <kbd>⬅️ D-pad Left</kbd> + <kbd>R3</kbd> | Toggles clothes **OFF / BACK ON** for the **20 closest NPCs** *(shares combo with Freecam)* |
| **Freecam** `v1.0` | <kbd>R3</kbd> + <kbd>⬅️ D-pad Left</kbd> | Free camera on/off (sticks move/look, R1/L1 up/down, R2/L2 speed, D-pad Up/Down x2 / ÷2) |
| **In-game FPS Counter** `v0.9` | Hold <kbd>R1</kbd> + <kbd>R3</kbd> | Shows / hides compact **FPS, CPU (ms), GPU (ms)** overlay |
| **First person (ZiZc3)** | <kbd>R3</kbd> + <kbd>➡️ D-pad Right</kbd> | Switches between first and third person *(shares `R3 + Right` with Cheat Arming — if using Classic GTA Cheat Codes, prefer **First Person Toggle (emporeoo)** below)* |
| **First Person Toggle (emporeoo)** | <kbd>△</kbd> + <kbd>○</kbd> | Toggles first-person / third-person camera *(recommended if using Classic GTA Cheat Codes; keep Touchpad bound to Map)* |

---

#### Classic GTA Cheat Codes (`v2.3`) — 3-Button Sequences

> Interactive DualSense cheat sheet: **[https://defiater.github.io/ps-patch-miami-complete-edition/cheat-codes/](https://defiater.github.io/ps-patch-miami-complete-edition/cheat-codes/)**

**How to enter a cheat code:**
1. **Arm cheat input:** Hold <kbd>➡️ D-pad Right</kbd> + press <kbd>R3</kbd> *(opens a ~6-second input window)*.
2. **Release** both buttons, then press the **3 buttons in order** from the tables below.
3. The cheat activates immediately and cheat input automatically disarms *(invalid codes safely do nothing)*.

##### 🏎️ Supercars — <kbd>△</kbd> + 2 clicks
| Vehicle | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **Thrax** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>△</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Emerus** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>△</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Vitello** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>△</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 🚗 Sports & Classic — <kbd>○</kbd> + 2 clicks
| Vehicle | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **Itali RSX** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>○</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Comet Retro** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>○</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Infernus '96** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>○</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 💪 Muscle Cars — <kbd>□</kbd> + 2 clicks
| Vehicle | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **Gauntlet Hellfire** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>□</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Gauntlet Classic** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>□</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Vigero ZX** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>□</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 🏍️ Motorcycles — <kbd>L1</kbd> + 2 clicks
| Vehicle | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **SFB 1000** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Alvino V1** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Carbon RS** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Sanchez (Off-Road)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>⬅️</kbd> → <kbd>⬅️</kbd> |
| **Cliffhanger (Off-Road)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>△</kbd> → <kbd>△</kbd> |
| **Manchez (Off-Road)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>○</kbd> → <kbd>○</kbd> |

##### ✈️ Planes & Jets — <kbd>R2</kbd> + 2 clicks
| Vehicle | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **P-996 LAZER (Jet)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Shamal (Jet)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Nimbus (Jet)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Mallard (Stunt Plane)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>⬅️</kbd> → <kbd>⬅️</kbd> |

##### 🚁 Helicopters — <kbd>L2</kbd> + 2 clicks
| Vehicle | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **Buzzard** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L2</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Valkyrie** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L2</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Volatus** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L2</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 🕒 Time of Day — <kbd>⬆️</kbd> + 2 clicks
| Time | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **Morning (08:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Noon (12:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Sunset (19:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Midnight (00:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>⬅️</kbd> → <kbd>⬅️</kbd> |

##### ⚡ Player, Vehicle & World Actions — <kbd>R1</kbd> + 2 clicks
| Action | Step 1 (Arm) | Step 2 (Click in order) |
| --- | --- | --- |
| **Repair Vehicle (Instant)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>○</kbd> → <kbd>○</kbd> |
| **Vehicle Auto-Repair (Toggle ON/OFF)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>□</kbd> → <kbd>□</kbd> |
| **Full Health & Repair** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>✕</kbd> → <kbd>✕</kbd> |
| **Lower Wanted Level** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Raise Wanted Level** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Cycle Weather** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |

---

### 📋 All Included Patches (66 total)

- **By @Criminal & Raul (`mask`):** `60 FPS`, `PS5 Preset on PS5 Pro with TAA`, `PS5 preset on PS5 Pro with PSSR`
- **By [ZiZc3](https://github.com/ZiZc3/VI-Patch/) & contributors (`v1.8`, `mask`):** `Unlock FPS`, `40 FPS` *(with Criminal, HSgod)*, `1080p` & `720p` *(with HSgod)*, `No Vignette`, `No Dark Edges` *(by OverkillLabs3)*, `No Motion Blur`, `No Bloom` *(relies on `0x0936bf00`, shares safe hook with `No lens flare`)*, `No depth of field`, `No lens flare`, `Skip intro logos`, `Weather fix` `v3.3` *(story-aware, with TaPiOn-, idarius)*, `Weather fix Classic`, `First person` *(relocated cave `0x0936ba00`)*, `Freecam` `v1.0` *(by [SoftCastleCode](https://github.com/SoftCastleCode), cave relocated to `0x0936bb00`)*, `No clothing` `v2.2` *(with story-script Lucia redress fix, helper caves relocated to `0x0936ad00`/`0x0936af00`/`0x0936af70`/`0x0936b380`)*, `Mandy replaces Lucia`, `Vicky replaces Lucia`, `Uncensored` *(AU/NZ)*, `Ultrawide 21:9` & `Ultrawide 32:9` *(with Kemerd)*
- **By [Eizovoid](https://github.com/Eizovoid/gta-vi-ps5-patches) & [HSgod](https://github.com/HSgod/ps5-fpsunlocker-gta6) (`v1.4.1 / v1.21`, `mask`):** `Close game fix` *(fixes `CE-108255-1`)*, `In-game FPS counter (R1 + R3 to show or hide)` `v0.9`, `Keep cheatsactive off when entering cheat codes. lets u AutoSave mission` `v0.3`, `EizoVoid | PS5 Fat / Slim | 768x432 internal to 1080p`, `HSgod v1.21` Fat/Slim & PS5 Pro presets (`Balanced`, `Balanced 1080p`, `Active 120 Hz 40 FPS`, `60 Hz TV`, `1440p monitor`, `PS5 Pro Half-res RT`, `TAA2U upscaler`) + granular toggles (`Shadows Level 1/2/3`, `Low reflections`, `Low volumetrics`, `Low BVH quality`, `Motion blur off`, `Draw distance 75% / 80%`)
- **By [emporeoo](https://github.com/emporeoo/miami) (`mask`):** `60 FPS Unlock`, `1080p / 900p / 720p Internal Resolution`, `First Person Toggle (Triangle + Circle)`, `Low Screen-Space Shadow Samples`, `Reduced Moving Traffic (75% Multiplier)`, `Disable Vignette`, `Low Local Shadows`, `Low Volumetric Lighting`
- **By [exploitizm](https://github.com/exploitizm/GTA-6-Patches) (`mask`):** `Remove Regional Censorship` *(clears ANZ NoDrugs C001 flag)*, `Autosave Every 5 Minutes` *(auto-triggers SARC0015 every 5m, retries every 30s if blocked; cave relocated to `0x0936b900`)*
- **By czupryneq / deFIATer (`mask`):** `All Female NPCs Strippers (0x1366)` *(replaces all ambient street females with club stripper model `0x1366`; keeps story characters, males and animals untouched)*
- **By deFIATer / GTA6-PS5-Web-Trainer (`mask`):** `No clothing (Nearby NPCs)` (`v2.1`), `Unlimited Health`, `Unlimited Stamina`, `Infinite Ammo`, `Max Relationship`, `Max Criminal Profile`, `Classic GTA Cheat Codes (Button Sequences)` (`v2.3`)

### 📁 Repository Structure
- `PPSA38500.xml` — Complete merged XML file with all 66 patches (`AppVer="mask"`).
- `index.html` — Interactive Web XML Generator (`GitHub Pages`).
- `cheat-codes/` — Interactive DualSense GTA VI Cheat Codes visual guide.
- `Criminal/Criminal_PPS.xml` — Original patches by @Criminal.
- `ZiZc3/ZiZc3_PPS.xml` — Upstream patches by ZiZc3 (`VI-Patch`).
- `emporeoo/emporeoo_PPS.xml` — Original patches by emporeoo.
- `exploitizm/exploitizm_PPS.xml` — Original patches by exploitizm.

### 🙏 Credits
- **ZiZc3** (and SoftCastleCode, TaPiOn-, idarius, OverkillLabs3, HSgod, Kemerd) — https://github.com/ZiZc3/VI-Patch/
- **Eizovoid** — https://github.com/Eizovoid/gta-vi-ps5-patches
- **HSgod** — https://github.com/HSgod/ps5-fpsunlocker-gta6
- **@Criminal & Raul**
- **emporeoo** — https://github.com/emporeoo/miami
- **exploitizm** — https://github.com/exploitizm/GTA-6-Patches
- **illusionyy** — [ps-patch-system](https://github.com/illusionyy/ps-patch-system)

---

## 🇵🇱 Polski

### 📦 Instalacja (PS Patch System)

> [!TIP]
> **Zalecane: Skorzystaj z interaktywnego generatora XML!** 👉 **[https://defiater.github.io/ps-patch-miami-complete-edition/](https://defiater.github.io/ps-patch-miami-complete-edition/)**
> Zamiast ręcznie pilnować konfliktów w dużym pliku, wyklikaj na stronie dokładnie te patche, które chcesz mieć — generator **automatycznie rozwiązuje wykluczające się opcje**, sprawdza **0 konfliktów bajtów**, ostrzega o nakładających się skrótach na padzie i generuje gotowy `PPSA38500.xml` pod PS5.

1. Pobierz spersonalizowany plik **`PPSA38500.xml`** z **[Generatora XML](https://defiater.github.io/ps-patch-miami-complete-edition/)** *(zalecane)* albo pełną paczkę z [wydania v4.0](https://github.com/deFIATer/ps-patch-miami-complete-edition/releases/tag/v4.0). *(Wszystkie patche używają `AppVer="mask"`, dzięki czemu działają zarówno na **`01.002.001`**, jak i **`01.002.002` Ultimate**.)*
2. Skopiuj go na PS5 (przez FTP lub USB) do ścieżki:
   ```text
   /data/user/patches/xml_prospero/PPSA38500.xml
   ```
3. Otwórz aplikację **PS Patch System**, wybierz **`PPSA38500`** i zaznacz wybrane patche.
4. Uruchom **Grand Theft Auto VI**.

> [!WARNING]
> **Nie włączaj jednocześnie kolidujących (wykluczających się) patchy:**
> - **FPS / Presety:** Wybierz **tylko jeden** (`60 FPS`, `40 FPS`, `Unlock FPS`, `60 FPS Unlock`, `EizoVoid 768x432` albo jeden z presetów `HSgod v1.21`).
> - **Rozdzielczość:** Wybierz **tylko jeden** (`1080p`, `720p`, presety `emporeoo`, albo preset `HSgod`/`EizoVoid`).
> - **PS5 Pro Preset:** Wybierz **tylko jeden** (`PS5 Preset on PS5 Pro with TAA` *albo* `PS5 preset on PS5 Pro with PSSR`).
> - **Cienie i Draw Distance (HSgod):** Wybierz **tylko jeden** poziom (`Level 1 / 2 / 3`; `75% / 80%`).
> - **Motion Blur:** Wybierz **tylko jeden** (`No Motion Blur` *albo* `HSgod v1.21 | Motion blur off`).
> - **Weather fix:** Wybierz **tylko jeden** (`Weather fix` zgodny z fabułą *albo* `Weather fix Classic`).
> - **Ultrawide:** Wybierz **tylko jeden** (`Ultrawide 21:9` *albo* `Ultrawide 32:9`).
> - **Winieta:** Wybierz **tylko jeden** (`No Vignette` *albo* `Disable Vignette`).
> - **Model Lucii:** Wybierz **tylko jeden** (`Mandy replaces Lucia` *albo* `Vicky replaces Lucia`).
> - **Cenzura ANZ:** Wybierz **tylko jeden** (`Uncensored` *albo* `Remove Regional Censorship`).
> - **Pierwsza osoba:** Wybierz **tylko jeden** (`First person` `R3 + Prawo` *albo* `First Person Toggle (Triangle + Circle)`). **Wskazówka:** jeśli korzystasz też z **Classic GTA Cheat Codes**, lepiej włącz **`First Person Toggle (Triangle + Circle)`** od `emporeoo`, bo `First person` od `ZiZc3` ma ten sam skrót (`R3 + D-pad Prawo`) co uzbrajanie kodów.
> - **Freecam vs Pobliscy NPC:** `Freecam` (`R3 + Lewo`) oraz `No clothing (Nearby NPCs)` (`Lewo + R3`) współdzielą tę samą kombinację przycisków na padzie.

---

### 🎮 Instrukcja kombinacji i kodów na padzie PS5 (DualSense)

#### Szybkie przełączniki (Przytrzymaj + Wciśnij)

| Funkcja | Kombinacja DualSense | Działanie |
| --- | --- | --- |
| **Bez ubrań (Gracz)** `v2.2` | Przytrzymaj <kbd>⬇️ D-pad Dół</kbd> + <kbd>R3</kbd> | Przełącza ubrania **WYŁ / WŁ** (Jason / Lucia / Mandy / Vicky) *(naprawia ponowne ubieranie Lucii przez skrypty fabularne)* |
| **Bez ubrań (Pobliscy NPC)** `v2.1` | Przytrzymaj <kbd>⬅️ D-pad Lewo</kbd> + <kbd>R3</kbd> | Przełącza ubrania **WYŁ / WŁ** dla **20 najbliższych NPC** *(współdzieli skrót z Freecam)* |
| **Freecam** `v1.0` | <kbd>R3</kbd> + <kbd>⬅️ D-pad Lewo</kbd> | Swobodna kamera WŁ/WYŁ (drążki ruch/obrót, R1/L1 góra/dół, R2/L2 prędkość, D-pad Góra/Dół x2 / ÷2) |
| **Licznik FPS w grze** `v0.9` | Przytrzymaj <kbd>R1</kbd> + <kbd>R3</kbd> | Pokazuje / ukrywa kompaktowy panel **FPS, CPU (ms), GPU (ms)** |
| **Pierwsza osoba (ZiZc3)** | <kbd>R3</kbd> + <kbd>➡️ D-pad Prawo</kbd> | Przełącza widok FPP / TPP *(ten sam skrót co uzbrojenie kodów GTA — jeśli używasz Classic GTA Cheat Codes, wybierz **First Person Toggle (emporeoo)** poniżej)* |
| **Widok z pierwszej osoby (emporeoo)** | <kbd>△</kbd> + <kbd>○</kbd> | Przełącza kamerę FPP / TPP *(zalecane przy używaniu Classic GTA Cheat Codes; zostaw Touchpad przypisany do Mapy)* |

---

#### Klasyczne kody GTA (`v2.3`) — sekwencje 3 guzików

> Interaktywna ściągawka na pada DualSense: **[https://defiater.github.io/ps-patch-miami-complete-edition/cheat-codes/](https://defiater.github.io/ps-patch-miami-complete-edition/cheat-codes/)**

**Jak wpisać kod w grze:**
1. **Uzbrój wpisywanie kodu:** Przytrzymaj <kbd>➡️ D-pad Prawo</kbd> + wciśnij <kbd>R3</kbd> *(otwiera okno na ~6 sekund)*.
2. **Puść** oba guziki, a następnie kliknij **3 guziki po kolei** z poniższych tabel.
3. Kod natychmiast się wykona i tryb wpisywania sam się wyłączy *(błędny kod po prostu nic nie zrobi)*.

##### 🏎️ Supersamochody — <kbd>△</kbd> + 2 kliknięcia
| Pojazd | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **Thrax** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>△</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Emerus** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>△</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Vitello** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>△</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 🚗 Sportowe i klasyki — <kbd>○</kbd> + 2 kliknięcia
| Pojazd | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **Itali RSX** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>○</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Comet Retro** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>○</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Infernus '96** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>○</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 💪 Samochody Muscle — <kbd>□</kbd> + 2 kliknięcia
| Pojazd | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **Gauntlet Hellfire** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>□</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Gauntlet Classic** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>□</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Vigero ZX** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>□</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 🏍️ Motocykle — <kbd>L1</kbd> + 2 kliknięcia
| Pojazd | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **SFB 1000** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Alvino V1** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Carbon RS** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Sanchez (Terenowy)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>⬅️</kbd> → <kbd>⬅️</kbd> |
| **Cliffhanger (Terenowy)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>△</kbd> → <kbd>△</kbd> |
| **Manchez (Terenowy)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L1</kbd> → <kbd>○</kbd> → <kbd>○</kbd> |

##### ✈️ Samoloty i odrzutowce — <kbd>R2</kbd> + 2 kliknięcia
| Pojazd | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **P-996 LAZER (Myśliwiec)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Shamal (Odrzutowiec)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Nimbus (Odrzutowiec)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Mallard (Akrobacyjny)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R2</kbd> → <kbd>⬅️</kbd> → <kbd>⬅️</kbd> |

##### 🚁 Helikoptery — <kbd>L2</kbd> + 2 kliknięcia
| Pojazd | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **Buzzard** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L2</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Valkyrie** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L2</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Volatus** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>L2</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |

##### 🕒 Pora dnia — <kbd>⬆️</kbd> + 2 kliknięcia
| Pora dnia | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **Rano (08:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Południe (12:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |
| **Zachód słońca (19:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Północ (00:00)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>⬆️</kbd> → <kbd>⬅️</kbd> → <kbd>⬅️</kbd> |

##### ⚡ Akcje gracza, pojazdu i świata — <kbd>R1</kbd> + 2 kliknięcia
| Akcja | Krok 1 (Uzbrój) | Krok 2 (Kliknij po kolei) |
| --- | --- | --- |
| **Napraw pojazd (natychmiast)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>○</kbd> → <kbd>○</kbd> |
| **Auto-naprawa pojazdu (WŁ / WYŁ)** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>□</kbd> → <kbd>□</kbd> |
| **Pełne zdrowie + naprawa** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>✕</kbd> → <kbd>✕</kbd> |
| **Zmniejsz poziom policji** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>⬇️</kbd> → <kbd>⬇️</kbd> |
| **Zwiększ poziom policji** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>⬆️</kbd> → <kbd>⬆️</kbd> |
| **Zmień pogodę** | <kbd>➡️</kbd> + <kbd>R3</kbd> | <kbd>R1</kbd> → <kbd>➡️</kbd> → <kbd>➡️</kbd> |

---

### 📋 Wszystkie zawarte patche (66 łącznie)

- **@Criminal & Raul (`mask`):** `60 FPS`, `PS5 Preset on PS5 Pro with TAA`, `PS5 preset on PS5 Pro with PSSR`
- **[ZiZc3](https://github.com/ZiZc3/VI-Patch/) i współautorzy (`v1.8`, `mask`):** `Unlock FPS`, `40 FPS` *(z Criminal, HSgod)*, `1080p` & `720p` *(z HSgod)*, `No Vignette`, `No Dark Edges` *(OverkillLabs3)*, `No Motion Blur`, `No Bloom` *(cave `0x0936bf00`, bezpieczny wspólny hook z `No lens flare`)*, `No depth of field`, `No lens flare`, `Skip intro logos`, `Weather fix` `v3.3` *(zgodny z fabułą, z TaPiOn-, idarius)*, `Weather fix Classic`, `First person` *(cave przeniesione pod `0x0936ba00`)*, `Freecam` `v1.0` *([SoftCastleCode](https://github.com/SoftCastleCode), cave przeniesione pod `0x0936bb00`)*, `No clothing` `v2.2` *(poprawka ponownego ubierania Lucii przez skrypty, cave pomocnicze pod `0x0936ad00`/`0x0936af00`/`0x0936af70`/`0x0936b380`)*, `Mandy replaces Lucia`, `Vicky replaces Lucia`, `Uncensored` *(AU/NZ)*, `Ultrawide 21:9` & `Ultrawide 32:9` *(z Kemerd)*
- **[Eizovoid](https://github.com/Eizovoid/gta-vi-ps5-patches) & [HSgod](https://github.com/HSgod/ps5-fpsunlocker-gta6) (`v1.4.1 / v1.21`, `mask`):** `Close game fix` *(naprawia `CE-108255-1`)*, `In-game FPS counter (R1 + R3 to show or hide)` `v0.9`, `Keep cheatsactive off when entering cheat codes. lets u AutoSave mission` `v0.3`, `EizoVoid | PS5 Fat / Slim | 768x432 internal to 1080p`, presety `HSgod v1.21` Fat/Slim & PS5 Pro (`Balanced`, `Balanced 1080p`, `Active 120 Hz 40 FPS`, `60 Hz TV`, `1440p monitor`, `PS5 Pro Half-res RT`, `TAA2U upscaler`) + opcje (`Shadows Level 1/2/3`, `Low reflections`, `Low volumetrics`, `Low BVH quality`, `Motion blur off`, `Draw distance 75% / 80%`)
- **[emporeoo](https://github.com/emporeoo/miami) (`mask`):** `60 FPS Unlock`, `1080p / 900p / 720p Internal Resolution`, `First Person Toggle (Triangle + Circle)`, `Low Screen-Space Shadow Samples`, `Reduced Moving Traffic (75% Multiplier)`, `Disable Vignette`, `Low Local Shadows`, `Low Volumetric Lighting`
- **[exploitizm](https://github.com/exploitizm/GTA-6-Patches) (`mask`):** `Remove Regional Censorship` *(czyści flagę cenzury regionalnej NoDrugs C001 w wersji ANZ)*, `Autosave Every 5 Minutes` *(automatyczny zapis SARC0015 co 5 min, ponawia co 30 s gdy zablokowany; cave przeniesione pod `0x0936b900`)*
- **czupryneq / deFIATer (`mask`):** `All Female NPCs Strippers (0x1366)` *(zamienia wszystkie damskie modele ambientowe na ulicy w tancerkę klubową `0x1366`; nie rusza postaci fabularnych, mężczyzn ani zwierząt)*
- **deFIATer / GTA6-PS5-Web-Trainer (`mask`):** `No clothing (Nearby NPCs)` (`v2.1`), `Unlimited Health`, `Unlimited Stamina`, `Infinite Ammo`, `Max Relationship`, `Max Criminal Profile`, `Classic GTA Cheat Codes (Button Sequences)` (`v2.3`)
