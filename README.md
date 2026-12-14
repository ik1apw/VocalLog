# VocalLog MDB  @IK1APW

**Accessible Ham Radio Station Log with Built-in Speech Synthesis (IT / EN)**  
**Log di Stazione Radioamatoriale Accessibile con Sintesi Vocale Integrata (IT / EN)**

[English](#-english) | [Italiano](#-italiano)

---

## 🇬🇧 English

**VocalLog MDB** is a lightweight, keyboard-driven amateur radio logging software for Windows designed specifically for blind and visually impaired operators (OM/YL), as well as anyone looking for a fast, voice-assisted station log.

It works natively with Microsoft Access (`.mdb` / `.accdb`) databases—allowing you to create a brand-new empty log from scratch or open existing logs without altering their table structure—and features built-in Windows SAPI5 speech synthesis so it works out-of-the-box even without an external screen reader.

### ✨ Key Features
* **Bilingual Interface & Auto-Voice Switch (IT / EN):** Automatically detects your Windows language on first launch and switches both the UI and the SAPI5 speech voice between Italian and English on the fly (`F4`).
* **100% Keyboard Accessible:** Full navigation via `Tab`, `Shift+Tab`, arrow keys, and standard `Alt` menus.
* **Character-by-Character Spelling (`Ctrl + Left/Right`):** Inside any text field, spells out characters, uppercase letters, numbers, and punctuation one by one—ideal for verifying callsigns and frequencies.
* **Real-Time Duplicate Check & Voice Summary:** Automatically checks your log as soon as you leave the callsign field and announces whether it's a new callsign or how many times you've worked them before (with last QSO date, frequency, and mode).
* **QRZ.com XML Lookup (`F5`):** Fetches operator name and QTH directly from QRZ.com, fills in the fields, and reads them aloud.
* **Search, Edit & Delete (`F1`):** Browse recent QSOs or search by callsign, QTH, or award/notes. Press `Enter` on any result to edit fields or `Delete` to remove erroneous entries.
* **Awards & Contest Support (`Ctrl + E` / `Ctrl + I`):** Filter QSOs by award/notes and export to **ADIF (`.adi`)** or **Cabrillo (`.cbr`)**. Import from ADIF or merge another `.mdb` log with automatic duplicate skipping.
* **Automatic Backups:** Creates a timestamped backup copy in the `Backup_Log` subfolder every time you open a database.

### ⌨️ Keyboard Shortcuts
| Shortcut | Action |
| :--- | :--- |
| `Ctrl + N` | Create a new empty Access log database (`.mdb`) |
| `Ctrl + O` | Open an existing Access database (`.mdb` / `.accdb`) |
| `F2` | Switch to **New QSO** tab |
| `F5` | Lookup current callsign on **QRZ.com** (Name & QTH) |
| `Ctrl + T` | Update UTC (GMT) date and time to current clock |
| `Ctrl + S` | Save QSO (or save changes in Edit window) |
| `F3` | Open **Quick Callsign Check** dialog |
| `F1` | Switch to **Search & Edit** tab (`Enter` to edit, `Del` to delete) |
| `Ctrl + E` / `Ctrl + I` | Switch to **Import & Export** tab (ADIF / Cabrillo) |
| `F4` | Switch to **Language, Voice & QRZ** settings |
| `Ctrl + M` | Mute / Unmute built-in speech synthesis |
| `Ctrl + Left / Right` | Spell text character by character inside any input box |
| `ESC` | Immediately stop ongoing speech (or close modal dialogs) |

### 🚀 Getting Started (Executable)
1. Download `VocalLog_MDB.exe` from the [Releases](../../releases) page.
2. Run `VocalLog_MDB.exe` (portable—can also run directly from a USB flash drive).
3. Press **`Ctrl + N`** to create a new empty `.mdb` log, or **`Ctrl + O`** to open an existing one.
4. *(Optional)* If Windows reports a missing Access ODBC driver on a PC without Microsoft Office, install the free **Microsoft Access Database Engine Redistributable (64-bit)**.

## 🇮🇹 Italiano

**VocalLog MDB** è un programma leggero e interamente navigabile da tastiera per la gestione del log di stazione radioamatoriale su Windows, progettato per operatori non vedenti e ipovedenti (OM/YL) e per chiunque desideri un log rapido con supporto vocale integrato.

Lavora nativamente sui database Microsoft Access (`.mdb` / `.accdb`) — permettendo sia di creare da zero un nuovo log vuoto sia di aprire log esistenti senza alterarne la struttura — e integra la sintesi vocale SAPI5 di Windows per funzionare subito anche senza uno screen reader esterno.

### ✨ Caratteristiche Principali
* **Interfaccia Bilingue e Cambio Voce Automatico (IT / EN):** Rileva automaticamente la lingua di Windows al primo avvio e permette di passare istantaneamente dall'Italiano all'Inglese (`F4`), aggiornando anche la voce di sintesi.
* **100% Accessibile da Tastiera:** Navigazione completa tramite `Tab`, `Shift+Tab`, frecce direzionali e barra dei menu classica (`Alt`).
* **Lettura Carattere per Carattere (`Ctrl + Freccia Sinistra/Destra`):** All'interno di qualsiasi casella di testo legge una lettera o un simbolo alla volta (segnalando maiuscole, numeri e punteggiatura), ideale per controllare nominativi e frequenze.
* **Controllo Duplicati in Tempo Reale:** Appena esci dal campo Nominativo verifica automaticamente nello storico se è un nuovo nominativo o quante volte lo hai già collegato (indicando data, frequenza e modo dell'ultimo QSO).
* **Ricerca su QRZ.com (`F5`):** Recupera automaticamente Nome operatore e QTH da QRZ.com, compila i campi e li legge ad alta voce.
* **Ricerca, Modifica ed Eliminazione (`F1`):** Consulta gli ultimi QSO o cerca per nominativo, QTH o diploma/note. Premi `Invio` su un risultato per modificarlo oppure `Canc` per eliminarlo.
* **Gestione Diplomi e Contest (`Ctrl + E` / `Ctrl + I`):** Filtra i QSO per nome del diploma/note ed esporta in formato **ADIF (`.adi`)** o **Cabrillo (`.cbr`)**. Importa file ADIF o unisce altri database `.mdb` evitando automaticamente i doppioni.
* **Backup Automatico:** Ad ogni apertura crea una copia di sicurezza datata nella sottocartella `Backup_Log`.

### ⌨️ Scorciatoie da Tastiera
| Tasto / Combinazione | Funzione |
| :--- | :--- |
| `Ctrl + N` | Crea un nuovo database log vuoto (`.mdb`) |
| `Ctrl + O` | Apri un database Access esistente (`.mdb` / `.accdb`) |
| `F2` | Vai alla scheda **Nuovo QSO** |
| `F5` | Cerca il nominativo su **QRZ.com** (Nome e QTH) |
| `Ctrl + T` | Aggiorna data e ora UTC (GMT) all'istante |
| `Ctrl + S` | Salva il QSO (o le modifiche nella finestra di modifica) |
| `F3` | Apri il **Controllo Rapido Nominativo** |
| `F1` | Vai alla scheda **Cerca e Modifica** (`Invio` modifica, `Canc` elimina) |
| `Ctrl + E` / `Ctrl + I` | Vai alla scheda **Importa ed Esporta** (ADIF / Cabrillo) |
| `F4` | Vai alle impostazioni **Lingua, Voce e QRZ.com** |
| `Ctrl + M` | Attiva / Disattiva (Muto) la sintesi vocale integrata |
| `Ctrl + Freccia Sx / Dx` | Legge il testo lettera per lettera dentro qualsiasi casella |
| `ESC` | Ferma immediatamente la voce mentre parla (o chiude le finestre) |

### 🚀 Avvio Rapido (Eseguibile)
1. Scarica `VocalLog_MDB.exe` dalla sezione [Releases](../../releases).
2. Avvia `VocalLog_MDB.exe` (portabile, utilizzabile anche da chiavetta USB).
3. Premi **`Ctrl + N`** per creare un nuovo log `.mdb` vuoto, oppure **`Ctrl + O`** per aprirne uno esistente.
4. *(Opzionale)* Se su un PC senza Microsoft Office compare un errore sui driver Access, installa il pacchetto gratuito **Microsoft Access Database Engine Redistributable (64-bit)**.

**73 & Good DX!**
