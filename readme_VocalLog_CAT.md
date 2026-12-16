# VocalLog MDB @IK1APW

**Log di Stazione Radioamatoriale Accessibile (con Sintesi Vocale, Controllo CAT OmniRig e Alto Contrasto)**  
*Accessible Ham Radio Station Log (with Built-in Speech Synthesis, OmniRig CAT Control \& High Contrast)*





## 🇮🇹 Italiano

**VocalLog MDB** è un log di stazione radioamatoriale progettato specificamente per garantire la massima accessibilità agli operatori non vedenti e ipovedenti, mantenendo la piena compatibilità con il formato database Microsoft Access (`.mdb`).

### ✨ Caratteristiche Principali

* **Interfaccia Bilingue (Italiano / Inglese):** Cambio lingua immediato dalla scheda Impostazioni (`F4`) con selezione automatica della voce di sintesi corrispondente.
* **Sintesi Vocale Integrata (Windows SAPI):**

  * Lettura vocale completa di schede, pulsanti, campi, messaggi di stato e risultati di ricerca.
  * **Navigazione carattere per carattere:** Premi `Ctrl + Freccia Sinistra` o `Ctrl + Freccia Destra` all'interno di qualsiasi casella di testo per ascoltare ogni singolo carattere (con indicazione di lettere maiuscole e simboli).
  * Regolazione rapida della voce, della velocità di lettura e attivazione/disattivazione immediata (`Ctrl + M`) o arresto lettura (`ESC`).
* **Accessibilità Visiva per Ipovisione:**

  * **4 Temi ad Alto Contrasto** selezionabili al volo con `Ctrl + B`: Chiaro Standard (Nero su Bianco), Scuro/Notturno (Bianco su Nero), Giallo su Nero, Verde su Nero.
  * **Dimensione Caratteri Scalabile** (`11pt`, `14pt`, `17pt`, `20pt`) modificabile con `Ctrl + +` e `Ctrl + -`, con ridimensionamento automatico della finestra e scorrimento automatico (`auto-scroll`) sul campo attivo.
* **Controllo Radio CAT (OmniRig):**

  * Lettura automatica di **Frequenza** e **Modo** direttamente dal ricetrasmettitore tramite **OmniRig** (`Rig 1` o `Rig 2`) all'apertura di un nuovo QSO o premendo `F6`.
* **Ricerca Automatica su QRZ.com:**

  * Inserisci il nominativo e premi `F5` per scaricare e ascoltare automaticamente **Nome** e **QTH** dell'operatore tramite le API XML di QRZ.com.
* **Controllo Duplicati in Tempo Reale \& Controllo Rapido (`F3`):**

  * Avviso vocale automatico se il nominativo è nuovo oppure se è già stato collegato in passato (con numero di QSO, data, frequenza e modo dell'ultimo contatto).
* **Gestione Completa Database Access (`.mdb`):**

  * Creazione di un nuovo database `.mdb` vuoto (`Ctrl + N`) o apertura di un log esistente (`Ctrl + O`) con **backup automatico** ad ogni apertura nella cartella `Backup\\\\\\\\\\\\\\\_Log`.
  * Ricerca per nominativo, QTH o note/diploma (`F1`), modifica ed eliminazione dei QSO.
* **Importazione ed Esportazione (Diplomi e Contest):**

  * Esportazione in **ADIF 3.1.4 (`.adi`)** e **Cabrillo 3.0 (`.cbr`)**, con possibilità di filtrare i collegamenti per diploma o parole chiave nelle note.
  * Importazione da file **ADIF (`.adi`)** o unione da un altro database **Access (`.mdb`)** con controllo anti-duplicati.



### ⌨️ Scorciatoie da Tastiera

|Tasto / Combinazione|Funzione|
|-|-|
|**`F1`**|Vai alla scheda *Cerca e Modifica*|
|**`F2`**|Vai alla scheda *Nuovo QSO* (aggiorna ora GMT e legge radio CAT)|
|**`F3`**|Apre il *Controllo Rapido Nominativo*|
|**`F4`**|Vai alla scheda *Impostazioni* (Lingua, Voce, CAT, Alto Contrasto, QRZ)|
|**`F5`**|Cerca Nome e QTH del nominativo corrente su *QRZ.com*|
|**`F6`**|Legge Frequenza e Modo dalla radio tramite *OmniRig*|
|**`Ctrl + S`**|Salva il QSO corrente (o salva le modifiche nella finestra di editing)|
|**`Ctrl + T`**|Aggiorna data e ora GMT attuali e rilegge il CAT|
|**`Ctrl + O`**|Apri un file database Access (`.mdb` / `.accdb`)|
|**`Ctrl + N`**|Crea un nuovo database Access (`.mdb`) vuoto|
|**`Ctrl + I` / `Ctrl + E`**|Vai alla scheda *Importa ed Esporta*|
|**`Ctrl + M`**|Attiva / Disattiva la sintesi vocale|
|**`Ctrl + B`**|Cambia ciclicamente il tema ad alto contrasto|
|**`Ctrl + +` / `Ctrl + -`**|Aumenta / Riduci la dimensione dei caratteri|
|**`Ctrl + ←` / `Ctrl + →`**|Sposta il cursore di un carattere pronunciandolo vocalmente|
|**`ESC`**|Interrompe immediatamente la lettura vocale (o chiude le finestre di dialogo)|





### 🛠️ Requisiti e Installazione (da sorgente Python)

1. **Sistema Operativo:** Windows 10 / 11.
2. **Driver Database:** [Microsoft Access Database Engine](https://www.microsoft.com/en-us/download/details.aspx?id=54920) (assicurarsi che l'architettura 32-bit o 64-bit coincida con quella di Python installato).
3. **Controllo CAT (opzionale):** [OmniRig](http://www.dxatlas.com/omnirig/) installato e configurato.





## 🇬🇧 English

\*\*VocalLog MDB\*\* is an accessible ham radio station logging software specifically designed for blind and visually impaired amateur radio operators, maintaining full native compatibility with Microsoft Access (`.mdb`) log databases.



### ✨ Key Features

\* \*\*Bilingual Interface (English / Italian):\*\* Instant language switching from the Settings tab (`F4`) with automatic matching of the Windows SAPI speech voice.
\* \*\*Built-in Speech Synthesis (Windows SAPI):\*\*

\* Full spoken feedback for tabs, buttons, input fields, status messages, and search results.
\* \*\*Character-by-character navigation:\*\* Press `Ctrl + Left Arrow` or `Ctrl + Right Arrow` inside any text field to hear each character spoken aloud (including capital letters and punctuation).
\* Easy voice selection, speech rate slider, instant speech toggle (`Ctrl + M`), and speech interrupt (`ESC`).
\* \*\*Low-Vision Visual Accessibility:\*\*

\* \*\*4 High-Contrast Color Themes\*\* toggled on the fly with `Ctrl + B`: Standard Light (Black on White), Dark/Night (White on Black), Yellow on Black, Green on Black.
\* \*\*Scalable Font Sizes\*\* (`11pt`, `14pt`, `17pt`, `20pt`) adjusted via `Ctrl + +` and `Ctrl + -`, with automatic window scaling and focus-following auto-scroll.
\* \*\*OmniRig CAT Radio Control:\*\*

\* Automatic reading of \*\*Frequency\*\* and \*\*Mode\*\* directly from your transceiver via \*\*OmniRig\*\* (`Rig 1` or `Rig 2`) when starting a new QSO or pressing `F6`.
\* \*\*Automatic QRZ.com Lookup:\*\*

\* Enter a callsign and press `F5` to automatically fetch and hear the operator's \*\*Name\*\* and \*\*QTH\*\* via the QRZ.com XML API.
\* \*\*Real-Time Duplicate Check \\\& Quick Callsign Check (`F3`):\*\*

\* Automatic spoken alert indicating whether a callsign is new or previously worked (announcing total QSOs, date, frequency, and mode of the last contact).
\* \*\*Full Microsoft Access (`.mdb`) Log Management:\*\*

\* Create a new empty `.mdb` log (`Ctrl + N`) or open an existing database (`Ctrl + O`) with \*\*automatic timestamped backups\*\* in the `Backup\\\\\\\\\\\\\\\_Log` folder.
\* Search by callsign, QTH, or notes/awards (`F1`), edit, and delete QSOs.
\* \*\*Import \\\& Export for Awards and Contests:\*\*

\* Export to \*\*ADIF 3.1.4 (`.adi`)\*\* and \*\*Cabrillo 3.0 (`.cbr`)\*\*, with optional filtering by award name or keywords in the notes field.
\* Import from \*\*ADIF (`.adi`)\*\* files or merge from another \*\*Access (`.mdb`)\*\* database with automatic duplicate skipping.



### ⌨️ Keyboard Shortcuts

|Key / Shortcut|Action|
|-|-|
|\*\*`F1`\*\*|Switch to \*Search \\\& Edit\* tab|
|\*\*`F2`\*\*|Switch to \*New QSO\* tab (updates GMT time \\\& reads CAT radio)|
|\*\*`F3`\*\*|Open \*Quick Callsign Check\* dialog|
|\*\*`F4`\*\*|Switch to \*Settings\* tab (Language, Voice, CAT, High Contrast, QRZ)|
|\*\*`F5`\*\*|Lookup current callsign Name and QTH on \*QRZ.com\*|
|\*\*`F6`\*\*|Read Frequency and Mode from radio via \*OmniRig\*|
|\*\*`Ctrl + S`\*\*|Save current QSO (or save changes in the Edit window)|
|\*\*`Ctrl + T`\*\*|Refresh current GMT date/time and re-read CAT|
|\*\*`Ctrl + O`\*\*|Open an Access database file (`.mdb` / `.accdb`)|
|\*\*`Ctrl + N`\*\*|Create a new empty Access database (`.mdb`)|
|\*\*`Ctrl + I` / `Ctrl + E`\*\*|Switch to \*Import \\\& Export\* tab|
|\*\*`Ctrl + M`\*\*|Enable / Disable built-in speech synthesis|
|\*\*`Ctrl + B`\*\*|Cycle through high-contrast color themes|
|\*\*`Ctrl + +` / `Ctrl + -`\*\*|Increase / Decrease font size|
|\*\*`Ctrl + ←` / `Ctrl + →`\*\*|Move cursor by one character and speak it aloud|
|\*\*`ESC`\*\*|Stop speech immediately (or close active dialog windows)|



### 🛠️ Requirements \\\& Installation (from Python source)

1. \*\*Operating System:\*\* Windows 10 / 11.
2. \*\*Database Driver:\*\* \[Microsoft Access Database Engine](https://www.microsoft.com/en-us/download/details.aspx?id=54920) (make sure the 32-bit or 64-bit architecture matches your installed Python interpreter).
3. \*\*CAT Control (optional):\*\* \[OmniRig](http://www.dxatlas.com/omnirig/) installed and configured.



### 📄 License / Licenza

Distributed under the \*\*MIT License\*\*. 73 de \*\*VocalLog MDB\*\*!

