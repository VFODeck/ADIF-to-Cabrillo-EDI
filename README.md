<img width="691" height="377" alt="image" src="https://github.com/user-attachments/assets/29c3b197-0981-422a-888a-e6b1d191b49c" />


# 📄 ADIF to Cabrillo & EDI by VFODeck

🌐 **English** | [🇮🇹 Italiano](#-italiano)


A 100% client-side, offline-ready **Amateur Radio Contest Log Converter** that transforms standard **ADIF 2.x / 3.x (`.adi` / `.adif`)** logs into robot-ready **Cabrillo 3.0 (`.cbr` / `.log`)** and **IARU Region 1 VHF/UHF/SHF EDI (`REG1TEST`, `.edi`)** files [0.1.3]. Built entirely with vanilla HTML5, CSS3, and JavaScript—no installation, backend, or log uploads required [0.1.3].

---

## ✨ Key Features

### 1. Dual Contest Output Formats
* **Cabrillo 3.0 (`.cbr` / `.log`):** Full header support for HF and VHF/UHF contests (`CALLSIGN`, `CONTEST`, `CATEGORY-OPERATOR`, `ASSISTED`, `BAND`, `MODE`, `POWER`, `STATION`, `TRANSMITTER`, `OVERLAY`, `GRID-LOCATOR`, `CLUB`, `SOAPBOX`, and address fields) [0.1.3].
* **VHF/UHF/SHF EDI (`REG1TEST`, `.edi`):** Automatic distance calculation in km between 6-character Maidenhead locators, **WWL multiplier count**, **ODX (Longest Distance QSO)** detection, and configurable scoring rules (`1`, `2`, `3`, or `4 pts/km`) [0.1.3].

### 2. Flexible Band Filtering & Exchange Mapping
* **Compatible with All Major Loggers:** Supports `.adi` and `.adif` exports from **WSJT-X, N1MM Logger+, Log4OM, QARTest, Tucnak**, and more [0.1.3].
* **Band Filter:** Export all QSOs or filter a single contest band from **160m up to 3cm (10 GHz)** [0.1.3].
* **Smart Exchange & Serial Formatting:**
  * Automatic or custom mapping for Sent (`STX_STRING`, `STX`, `MY_GRIDSQUARE`, fixed string) and Received exchanges (`SRX_STRING`, `SRX`, `GRIDSQUARE`, `STATE`, `CQZ`, `ITUZ`) [0.1.3].
  * Optional serial number zero-padding (`None`, `3 Digits 001`, `4 Digits 0001`) and toggleable RST inclusion for grid-only VHF contests [0.1.3].
  * Sequential (`001..N`) or ADIF `STX` serial numbering for EDI logs [0.1.3].

### 3. Station Station Details & Instant Export
* **Auto-Save Station Profile:** Automatically stores your callsign, 6-character grid locator, rig/antenna details, club, and contact info in browser `localStorage` (with one-click reset) [0.1.3].
* **Light / Dark Theme Toggle:** Switch comfortably between dark shack mode and daylight mode [0.1.3].
* **100% Private & Offline:** All parsing and conversion happen locally inside your browser; no QSO data ever leaves your computer [0.1.3].

---

## 🚀 How to Use (PC, Mac, Tablet & Smartphone)

### 1. Run Locally (Works Offline)
1. Download `index.html` from this repository.
2. Double-click the file to open it in any modern browser (**Chrome, Edge, Safari, Firefox, Brave**).

### 2. Use Online (Instant Live App)
Open the web app directly in your browser without downloading anything:
👉 **https://vfodeck.github.io/ADIF-to-Cabrillo-EDI/**

---

## 📄 License
Released under the **MIT License** for the amateur radio community. Free to use, modify, and share. **73!**

---
---

# 🇮🇹 Italiano


Un **Convertitore di Log Contest per Radioamatori** funzionante al 100% in locale e offline nel browser, che trasforma file **ADIF 2.x / 3.x (`.adi` / `.adif`)** in file pronti per l'invio ai robot contest in formato **Cabrillo 3.0 (`.cbr` / `.log`)** e **IARU Regione 1 VHF/UHF/SHF EDI (`REG1TEST`, `.edi`)** [0.1.3]. Sviluppato interamente in HTML5, CSS3 e JavaScript puro senza installazioni né caricamento dati su server esterni [0.1.3].

---

## ✨ Caratteristiche Principali

### 1. Doppio Formato di Esportazione Contest
* **Cabrillo 3.0 (`.cbr` / `.log`):** Supporto completo per tutte le intestazioni HF e VHF/UHF (`CALLSIGN`, `CONTEST`, `CATEGORY-OPERATOR`, `ASSISTED`, `BAND`, `MODE`, `POWER`, `STATION`, `TRANSMITTER`, `OVERLAY`, `GRID-LOCATOR`, `CLUB`, `SOAPBOX` e dati operatore) [0.1.3].
* **VHF/UHF/SHF EDI (`REG1TEST`, `.edi`):** Calcolo automatico delle distanze in km tra locatori Maidenhead a 6 caratteri, conteggio **moltiplicatori WWL**, individuazione **ODX (collegamento più distante)** e regola punteggio selezionabile (`1`, `2`, `3` o `4 punti/km`) [0.1.3].

### 2. Filtro Banda e Mappatura Scambi Flessibile
* **Compatibile con i Principali Logger:** Supporta file `.adi` e `.adif` generati da **WSJT-X, N1MM Logger+, Log4OM, QARTest, Tucnak**, ecc. [0.1.3]
* **Filtro per Banda:** Esporta tutto il log oppure filtra una singola banda contest dai **160m fino ai 3cm (10 GHz)** [0.1.3].
* **Gestione Intelligente Scambi e Progressivi:**
  * Mappatura automatica o personalizzata per lo scambio inviato (`STX_STRING`, `STX`, `MY_GRIDSQUARE`, testo fisso) e ricevuto (`SRX_STRING`, `SRX`, `GRIDSQUARE`, `STATE`, `CQZ`, `ITUZ`) [0.1.3].
  * Formattazione progressivi a zeri (`Nessuno`, `3 cifre 001`, `4 cifre 0001`) e possibilità di escludere l'RST nei contest VHF solo locatore [0.1.3].
  * Numerazione progressiva sequenziale (`001..N`) o da campo ADIF `STX` per i file EDI [0.1.3].

### 3. Salvataggio Dati Stazione ed Esportazione Immediata
* **Auto-Save Profilo Stazione:** Salva automaticamente nominativo, locatore a 6 caratteri, apparati/antenne, sezione/club e recapiti nella memoria locale del browser (`localStorage`) con tasto di reset rapido [0.1.3].
* **Tema Chiaro / Scuro:** Interfaccia commutabile tra modalità scura e chiara [0.1.3].
* **100% Privato e Offline:** Tutta l'elaborazione avviene localmente sul tuo dispositivo; nessun log viene mai inviato in rete [0.1.3].

---

## 🚀 Come Utilizzarlo (PC, Mac, Tablet e Smartphone)

### 1. Uso in Locale (Funziona anche Offline)
1. Scarica il file `index.html` da questo repository.
2. Fai doppio clic sul file per aprirlo direttamente nel tuo browser (**Chrome, Edge, Safari, Firefox, Brave**).

### 2. Uso Online (Applicazione Web Immediata)
Apri l'applicazione direttamente dal browser senza scaricare nulla:
👉 **https://vfodeck.github.io/ADIF-to-Cabrillo-EDI/**

---

## 📄 Licenza
Rilasciato sotto **Licenza MIT** per la comunità radioamatoriale. Libero da usare, modificare e condividere. **73!**
