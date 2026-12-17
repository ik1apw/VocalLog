# VocalLog Contest VHF/UHF/SHF and HF

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue)
![Python](https://img.shields.io/badge/Python-3.9%2B-green)
![License](https://img.shields.io/badge/License-MIT-orange)
![Accessibility](https://img.shields.io/badge/Accessibility-Screen%20Reader%20%26%20TTS%20Ready-brightgreen)

[🇮🇹 Italiano](#italiano) | [🇬🇧 English](#english)

---

<a name="italiano"></a>
## 🇮🇹 Italiano

**VocalLog Contest VHF/UHF/SHF**  e **VocalLog Contest VHF/UHF/SHF** sono software di logging per contest radioamatoriali in gamma VHF, UHF e Microonde (da 50 MHz fino a 24 GHz) e HF, progettati da zero per essere **completamente accessibili** a radioamatori non vedenti e ipovedenti tramite sintesi vocale nativa integrata e ingrandimento adattivo.

### ✨ Caratteristiche Principali

* **Sintesi Vocale Integrata Nativa (Zero Configurazione):**
  * **Windows:** Utilizza direttamente il motore **SAPI5** con selezione della voce installata, regolazione della velocità di lettura e supporto al tracciamento del focus per ingranditori di schermo (Windows Magnifier, ZoomText).
  * **macOS:** Utilizza nativamente il comando di sistema **`say`** con riconoscimento automatico delle voci italiane e inglesi installate.
  * **Spelling e Navigazione Carattere per Carattere:** Annuncia i nominativi e i locatori lettera per lettera; consente l'ispezione dei singoli caratteri nei campi di testo tramite `Ctrl + Freccia Sinistra/Destra`.
* **Interfaccia Adattiva per Ipovedenti:**
  * 3 livelli di ridimensionamento caratteri: **Normale (100%)**, **Grande (130%)** ed **Extra Grande (160%)** con scorrimento automatico (`auto-scroll`) sul campo attivo.
  * 3 temi visivi: **Chiaro (Standard)**, **Scuro (Dark Mode)** e **Alto Contrasto (Giallo su Nero puro)**.
* **Controllo Radio CAT via OmniRig (Windows) & Offset Transverter:**
  * Lettura automatica in tempo reale di frequenza, banda VHF/UHF/SHF e modo operativo (`SSB`, `CW`, `FM`, `FT8`, `AM`) da **OmniRig** (`Rig 1` o `Rig 2`).
  * Supporto **Offset Transverter (`+MHz`)** configurabile (es. `+116` MHz per 144 MHz su base 28 MHz, oppure `+10340` MHz per i 10 GHz).
* **Logica Contest VHF/UHF/SHF & Standard REG1TEST (.edi):**
  * Calcolo automatico della distanza ortodromica (**QRB in km**) tra il proprio locatore Maidenhead a 6 caratteri e quello del corrispondente secondo i regolamenti **IARU Region 1 / ARI**.
  * Numerazione progressiva automatica per singola banda (`001`, `002`, ...) e controllo istantaneo dei duplicati su banda.
  * **Esportazione REG1TEST (`.edi`)** pronta per l'invio alle classifiche ufficiali VHF+ e **Import/Export ADIF (`.adi`)**.
  * Backup automatico del database SQLite (`.db`) ad ogni apertura.
* **Ricerca Online su QRZ.com:**
  * Premendo `F5` dopo aver digitato un nominativo, il programma recupera automaticamente **Nome** e **Locatore (WWL)** tramite XML API di QRZ.com e li annuncia vocalmente.
* **Interfaccia Bilingue (IT / EN):**
  * Cambio istantaneo tra Italiano e Inglese dalla scheda impostazioni con aggiornamento automatico della voce di sintesi.

### ⌨️ Scorciatoie da Tastiera Principali

*(Su macOS utilizzare `Cmd` al posto di `Ctrl`)*

| Tasto / Combinazione | Funzione |
| :--- | :--- |
| **`F1`** | Vai alla scheda **Log & Modifica** (Ricerca, Modifica con `Invio`, Elimina con `Canc`) |
| **`F2`** | Vai alla scheda **Nuovo QSO** e posiziona il cursore sul Nominativo |
| **`F3`** | **Controllo Rapido Duplicati** su banda corrente |
| **`F4`** | Vai alla scheda **Lingua, Voce, Tema, QRZ & CAT** |
| **`F5`** | Cerca Nominativo su **QRZ.com** (compila Nome e Locatore) |
| **`F6`** | Leggi vocalmente frequenza, banda e modo attuali dalla radio (**CAT OmniRig**) |
| **`Ctrl + S`** | Salva il QSO corrente (oppure salva le modifiche nella finestra di editing) |
| **`Ctrl + T`** | Aggiorna data e ora **GMT / UTC** attuali |
| **`Ctrl + N`** | Crea un nuovo database contest vuoto (`.db`) |
| **`Ctrl + O`** | Apri un database contest esistente (`.db`) |
| **`Ctrl + E`** | Esporta il log della banda selezionata in formato **REG1TEST (`.edi`)** |
| **`Ctrl + I`** | Importa collegamenti da file **ADIF (`.adi`)** |
| **`Ctrl + M`** | Attiva / Disattiva la sintesi vocale integrata |
| **`Esc`** | Interrompi immediatamente la lettura vocale in corso |
| **`Ctrl + Freccia Sx/Dx`** | Ascolta il singolo carattere precedente o successivo nel campo di testo |


<a name="english"></a>
## 🇬🇧 English

**VocalLog Contest VHF/UHF/SHF** and **VocalLog Contest VHF/UHF/SHF** are amateur radio contest logging application for VHF, UHF, and Microwave bands (from 50 MHz up to 24 GHz) and HF, built from the ground up to be **fully accessible** to blind and visually impaired operators via built-in native speech synthesis and adaptive visual scaling.

### ✨ Key Features

* **Built-in Native Speech Synthesis (Zero Configuration):**
  * **Windows:** Uses native **SAPI5** speech engine with voice selection, speech rate adjustment, and Windows focus event notifications for screen magnifiers (Windows Magnifier, ZoomText).
  * **macOS:** Natively leverages the macOS **`say`** command with automatic detection of installed English and Italian voices.
  * **Phonetic Spelling & Character Navigation:** Spells out callsigns and Maidenhead locators character by character; inspect individual characters inside any input field using `Ctrl + Left/Right Arrow`.
* **Adaptive Interface for Low Vision:**
  * 3 font scaling levels: **Normal (100%)**, **Large (130%)**, and **Extra Large (160%)** with automatic focus scrolling.
  * 3 color themes: **Light (Standard)**, **Dark Mode**, and **High Contrast (Yellow on Pure Black)**.
* **OmniRig CAT Radio Control (Windows) & Transverter Offset:**
  * Real-time automatic polling of frequency, VHF/UHF/SHF band, and operating mode (`SSB`, `CW`, `FM`, `FT8`, `AM`) via **OmniRig** (`Rig 1` or `Rig 2`).
  * Configurable **Transverter Offset (`+MHz`)** (e.g. `+116` MHz for 144 MHz on a 28 MHz IF, or `+10340` MHz for 10 GHz).
* **VHF/UHF/SHF Contest Logic & REG1TEST (.edi) Standard:**
  * Automatic great-circle distance calculation (**QRB in km**) between your 6-character Maidenhead grid square and the worked station according to **IARU Region 1** rules.
  * Automatic per-band serial numbering (`001`, `002`, ...) and instant per-band duplicate checking.
  * **REG1TEST (`.edi`) Export** ready for official VHF+ contest log submission, plus **ADIF (`.adi`) Import/Export**.
  * Automatic SQLite database (`.db`) backup every time a log is opened.
* **QRZ.com Online Lookup:**
  * Press `F5` after entering a callsign to automatically fetch **Name** and **Grid Locator (WWL)** from QRZ.com XML API and hear the result spoken aloud.
* **Bilingual UI (English / Italian):**
  * Switch seamlessly between English and Italian in the Settings tab with automatic speech voice matching.

### ⌨️ Main Keyboard Shortcuts

*(On macOS use `Cmd` instead of `Ctrl`)*

| Key / Shortcut | Action |
| :--- | :--- |
| **`F1`** | Switch to **Log & Edit** tab (Search, Edit with `Enter`, Delete with `Del`) |
| **`F2`** | Switch to **New QSO** tab and focus the Callsign field |
| **`F3`** | **Quick Duplicate Check** on the active band |
| **`F4`** | Switch to **Language, Voice, Theme, QRZ & CAT** settings tab |
| **`F5`** | Lookup Callsign on **QRZ.com** (auto-fills Name & Locator) |
| **`F6`** | Speak current radio frequency, band, and mode (**OmniRig CAT**) |
| **`Ctrl + S`** | Save current QSO (or save edits in the Edit QSO dialog) |
| **`Ctrl + T`** | Refresh current **GMT / UTC** date and time |
| **`Ctrl + N`** | Create a new empty contest database (`.db`) |
| **`Ctrl + O`** | Open an existing contest database (`.db`) |
| **`Ctrl + E`** | Export selected band log to **REG1TEST (`.edi`)** |
| **`Ctrl + I`** | Import QSOs from an **ADIF (`.adi`)** file |
| **`Ctrl + M`** | Toggle built-in speech synthesis On / Off |
| **`Esc`** | Stop speech immediately |
| **`Ctrl + Left/Right Arrow`** | Read previous/next single character in the focused text box |



**73 & Good DX in VHF/UHF/SHF and HF Contests!**
