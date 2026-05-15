# Analisi della Telemetria F1 mediante Elaborazione dei Segnali e Machine Learning
[![DOI](https://zenodo.org/badge/1221437672.svg)](https://doi.org/10.5281/zenodo.20206179)
(https://doi.org/10.5281/zenodo.20206179)

Repository di codice associato alla tesi di laurea di **Antonio Colasurdo**.

> *Elaborazione e trasmissione di segnali telemetrici in tempo reale nel motorsport con tecniche di intelligenza artificiale.*

---

## 📋 Descrizione del progetto

Il progetto rappresenta la parte sperimentale della tesi e ha come obiettivo l'analisi dei dati di telemetria della Formula 1 utilizzando le tecniche teoriche introdotte nei capitoli precedenti: **campionamento secondo il Teorema di Nyquist-Shannon**, **analisi spettrale via FFT** e **applicazione di tecniche di Machine Learning**.

Il caso di studio scelto è il **Gran Premio d'Ungheria 2025**, con particolare attenzione al confronto telemetrico tra i due piloti della Scuderia Ferrari: **Charles Leclerc** e **Lewis Hamilton**.

---

## 🛠 Stack tecnologico

| Categoria | Strumento |
|-----------|-----------|
| Linguaggio | Python 3.10+ |
| Acquisizione dati | [FastF1](https://docs.fastf1.dev) |
| Calcolo numerico | NumPy, SciPy |
| Manipolazione dati | Pandas |
| Visualizzazione | Matplotlib, Seaborn |
| Machine Learning | scikit-learn |
| Ambiente di sviluppo | Jupyter Notebook |

---

## 📂 Struttura del repository

```
tesi-colasurdo-f1-telemetria/
├── README.md                       # Questo file
├── requirements.txt                # Dipendenze Python
├── .gitignore                      # File esclusi dal versionamento
│
├── notebooks/                      # Notebook Jupyter (analisi step-by-step)
│   ├── 01_acquisizione.ipynb       # Raccolta dati FastF1, verifica campionamento
│   ├── 02_analisi_segnali.ipynb    # Analisi tempo + frequenza (FFT)
│   └── 03_machine_learning.ipynb   # Regressione lap time
│
├── src/                            # Moduli Python riutilizzabili
│   ├── data_loader.py              # Funzioni di caricamento e pulizia dati
│   ├── signal_analysis.py          # Funzioni di analisi DSP (FFT, filtraggio)
│   └── ml_models.py                # Modelli ML e feature engineering
│
├── data/
│   └── cache/                      # Cache FastF1
│
└── figures/                        # Grafici esportati per la tesi
```

---

## 🚀 Installazione e utilizzo

### Prerequisiti
- Python 3.10 o superiore
- pip

### Setup

```bash
# Clona il repository
git clone https://github.com/antoniocolasurdo/telemetry_analysis_with_FastF1.git
cd telemetry_analysis_with_FastF1

# Crea un ambiente virtuale
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/Mac

# Installa le dipendenze
pip install -r requirements.txt
```

### Esecuzione dei notebook

```bash
jupyter notebook notebooks/
```

Esegui i notebook nell'ordine numerico (01 → 02 → 03).

> ⚠️ **Nota sul caching FastF1**: il primo caricamento dei dati richiede una connessione internet e può impiegare alcuni minuti. I dati vengono memorizzati in `data/cache/` per accessi successivi più rapidi.

---

## 📊 Contenuti dei notebook

### `01_acquisizione.ipynb`
- Inizializzazione di FastF1 e configurazione cache
- Caricamento sessione di Qualifica e Gara — GP Ungheria 2025
- Esplorazione della struttura dati (giri, telemetria, condizioni meteo)
- **Verifica della frequenza di campionamento dei canali** in relazione al Teorema di Nyquist

### `02_analisi_segnali.ipynb`
- **Analisi nel dominio del tempo**: confronto telemetrico Leclerc vs Hamilton sul giro più veloce in qualifica (Velocità, Accelerazione, Frenata vs distanza) e calcolo del delta time
- **Analisi nel dominio della frequenza**: applicazione della FFT al segnale di velocità, identificazione delle componenti spettrali, esempio di filtraggio passa-basso

### `03_machine_learning.ipynb`
- Definizione dell'attività: regressione del tempo sul giro
- Elementi da considerare: variabili sui pneumatici, condizioni meteo, settori, eventuali feature spettrali
- Confronto tra modello base (Linear Regression) rispetto a modello avanzato (Random Forest)
- Valutazione: MAE (Mean Absolute Error - Errore medio in valore assoluto), RMSE (Root Mean Square Error - Scarto quadratico medio), R² (Coefficiente di determinazione) + analisi delle caratteristiche principali

---

## 📚 Riferimenti

- **FastF1**: <https://docs.fastf1.dev>
- **Tesi**: *Elaborazione e trasmissione di segnali telemetrici in tempo reale nel motorsport con tecniche di intelligenza artificiale.*, Antonio Colasurdo, A.A. 2025/2026

---

## ⚖️ Licenza e disclaimer

Codice rilasciato sotto licenza MIT (vedi `LICENSE`).

Questo progetto **non è affiliato** in alcun modo alla Formula 1, alla FIA o alle scuderie. I dati sono ottenuti tramite la libreria FastF1, che a sua volta utilizza fonti pubbliche.

---

## 👤 Autore

**Antonio Colasurdo** — Tesi di laurea triennale in Scienze Tecnologiche e dell'Innovazione, A.A. 2025/2026
