<p align="center"><img src="docs/img/banner.svg" width="100%" alt="Software-Defined Radio Experiments"></p>

<p align="center"><img src="https://img.shields.io/badge/Year-2025-555"> <img src="https://img.shields.io/badge/GNU%20Radio-Companion-1f6feb"> <img src="https://img.shields.io/badge/RTL--SDR-receiver-orange"> <img src="https://img.shields.io/badge/Python-NumPy%20%7C%20SciPy-3776ab"> <img src="https://img.shields.io/badge/License-MIT-green"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

### Overview
This repository contains eight self-contained experiments in software-defined radio and digital communications. Five are GNU Radio Companion flowgraphs: audio processing, an AM DSB-FC transmitter/receiver pair, a narrow-band FM transmitter/receiver pair, a wide-band FM broadcast receiver on an RTL-SDR dongle, and an OFDM digital modem. Three Python notebooks generate and analyze FM, memoryless (PAM/PSK/QAM) and memory (CPFSK/CPM/MSK) modulation, then plot their time-domain waveforms and spectra.

### Highlights
- AM DSB-FC and narrow-band FM transmitter and receiver flowgraphs, each split into separate `tx` and `rx` graphs.
- Broadcast FM receiver built around a Soapy RTL-SDR source and the `analog_wfm_rcv` block, 2.048 MS/s input, audio out at 48 kHz.
- FM notebook: modulation, spectrum, bandwidth, demodulation, and analytical versus numerical power computation.
- Memoryless digital modulation notebook: baseband and passband PAM, PSK, QAM, with spectra estimated by FFT and by Welch's method; it documents the phase discontinuities of memoryless schemes.
- Memory modulation notebook: CPFSK, CPM and MSK, including a Welch PSD of the MSK signal.

### Experiments
| Folder | Content | What it demonstrates |
|---|---|---|
| `01-audio-playback/` | `audio-playback.grc`, `audio-mic-bandpass.grc` | WAV playback with gain control and spectrum view; microphone input through a band-pass filter and tone mixing |
| `02-am-dsb-fc-transceiver/` | `am_dsb_fc_tx.grc`, `am_dsb_fc_rx.grc` | Double-sideband full-carrier AM transmitter and receiver |
| `03-nb-fm-transceiver/` | `nbfm_tx.grc`, `nbfm_rx.grc` | Narrow-band FM transmitter and receiver |
| `04-wb-fm-receiver-rtl-sdr/` | `wbfm_rx_rtlsdr.grc` | Broadcast WBFM receiver using an RTL-SDR (Soapy source) |
| `05-fm-modulation-demodulation/` | notebook | FM generation, spectrum, bandwidth, demodulation, power |
| `06-memoryless-digital-modulation/` | notebook | PAM, PSK, QAM modulators and spectra |
| `07-memory-digital-modulation/` | notebook | CPFSK, CPM, MSK modulators and spectra |
| `08-ofdm-digital-modem/` | `ofdm-tx.grc`, `ofdm-rx.grc` | OFDM modem (64 subcarriers, cyclic prefix, BPSK, CRC32, synchronization) with a ZeroMQ link; see [folder](08-ofdm-digital-modem/) |

### System architecture
```mermaid
flowchart LR
  A[Audio / WAV / mic] --> B[Modulator: AM DSB-FC or NBFM]
  B --> C[Channel model or SDR]
  C --> D[Demodulator]
  D --> E[Audio sink + spectrum / time sinks]
  R[RTL-SDR dongle] --> W[WBFM receiver] --> E
```

### Hardware
| Component | Role |
|---|---|
| RTL-SDR dongle (Soapy RTL-SDR source in the flowgraph) | Receiver for experiment 04 |
| PC audio input/output | Sound source and sink for experiments 01-04 |

The exact dongle model is not recorded in the files.

### Repository layout
```
01-audio-playback/                audio playback and mic filtering flowgraphs
02-am-dsb-fc-transceiver/         AM tx / rx flowgraphs
03-nb-fm-transceiver/             NBFM tx / rx flowgraphs
04-wb-fm-receiver-rtl-sdr/        broadcast FM receiver flowgraph
05-fm-modulation-demodulation/    notebook
06-memoryless-digital-modulation/ notebook
07-memory-digital-modulation/     notebook
08-ofdm-digital-modem/            OFDM tx / rx flowgraphs
docs/img/                         figures exported from notebook outputs
```

### Getting started
- Flowgraphs: install GNU Radio 3.10 or later, open a `.grc` file in GNU Radio Companion and press Run. Experiment 04 additionally needs gr-soapy with the SoapySDR RTL-SDR module and a connected dongle. The WAV file referenced by `audio-playback.grc` is not included; point the WAV File Source block to any WAV of your own.
- [GNU Radio on Ubuntu](https://www.youtube.com/watch?v=mpsbHPHyLGI) (setup video in Spanish).
- Notebooks: `pip install numpy scipy matplotlib jupyter`, then `jupyter notebook`. Notebook text is mostly in Spanish.

### Results
| Figure | Caption |
|---|---|
| <img src="docs/img/05-fig15.png" width="360"> | Frequency-modulated signal spectrum (FM notebook) |
| <img src="docs/img/06-fig10.png" width="360"> | PSK waveform showing the phase discontinuity between symbols |
| <img src="docs/img/07-fig7.png" width="360"> | Welch PSD of an MSK signal, f<sub>c</sub> = 25 Hz |

Plot labels are in Spanish.

### Team & credits
Developed by Elías David Álvarez Martínez at Universidad Católica "Nuestra Señora de la Asunción" (Paraguay), 2025.

### Demo videos
<p align="center">
<a href="https://www.youtube.com/watch?v=J2AJL3caxe8"><img src="https://img.youtube.com/vi/J2AJL3caxe8/mqdefault.jpg" width="240" alt="QPSK and BPSK in GNU Radio"></a> <a href="https://www.youtube.com/watch?v=fvhuyuJImtI"><img src="https://img.youtube.com/vi/fvhuyuJImtI/mqdefault.jpg" width="240" alt="FSK in GNU Radio"></a><br>
<a href="https://www.youtube.com/watch?v=2MEZGW3d-iA"><img src="https://img.youtube.com/vi/2MEZGW3d-iA/mqdefault.jpg" width="240" alt="Digital modem, part 1"></a> <a href="https://www.youtube.com/watch?v=HB_WA36_n34"><img src="https://img.youtube.com/vi/HB_WA36_n34/mqdefault.jpg" width="240" alt="Digital modem, part 2"></a><br>
<sub>▶ QPSK/BPSK · FSK · SDR digital modem (parts 1 and 2), on YouTube (narration in Spanish)</sub></p>


### License
MIT, see `LICENSE`. Figures are shared for reference.

## Español

### Descripción
Este repositorio contiene ocho experimentos independientes de radio definida por software y comunicaciones digitales. Cinco son diagramas de flujo de GNU Radio Companion: procesamiento de audio, un par transmisor/receptor AM DSB-FC, un par transmisor/receptor FM de banda angosta, un receptor de radiodifusión FM de banda ancha con un dongle RTL-SDR y un módem digital OFDM. Tres notebooks de Python generan y analizan modulación FM, modulación digital sin memoria (PAM/PSK/QAM) y con memoria (CPFSK/CPM/MSK), y luego representan sus formas de onda y espectros en el dominio del tiempo.

### Puntos destacados
- Transmisor y receptor AM DSB-FC y FM de banda angosta en flujogramas `tx` y `rx` separados.
- Receptor de FM comercial con fuente Soapy RTL-SDR y bloque `analog_wfm_rcv`, entrada de 2,048 MS/s y audio a 48 kHz.
- Notebook FM: modulación, espectro, ancho de banda, demodulación y potencia analítica vs. numérica.
- Modulación sin memoria: PAM, PSK y QAM, con espectros por FFT y por Welch; se documenta la discontinuidad de fase.
- Modulación con memoria: CPFSK, CPM y MSK, incluida una PSD de Welch de la señal MSK.

### Experimentos
| Carpeta | Contenido | Qué demuestra |
|---|---|---|
| `01-audio-playback/` | `audio-playback.grc`, `audio-mic-bandpass.grc` | Reproducción WAV con control de ganancia y vista espectral; entrada de micrófono mediante filtro pasabanda y mezcla de tonos |
| `02-am-dsb-fc-transceiver/` | `am_dsb_fc_tx.grc`, `am_dsb_fc_rx.grc` | Transmisor y receptor AM de doble banda lateral con portadora completa |
| `03-nb-fm-transceiver/` | `nbfm_tx.grc`, `nbfm_rx.grc` | Transmisor y receptor FM de banda angosta |
| `04-wb-fm-receiver-rtl-sdr/` | `wbfm_rx_rtlsdr.grc` | Receptor WBFM de radiodifusión mediante RTL-SDR (fuente Soapy) |
| `05-fm-modulation-demodulation/` | notebook | Generación FM, espectro, ancho de banda, demodulación, potencia |
| `06-memoryless-digital-modulation/` | notebook | Moduladores PAM, PSK y QAM y sus espectros |
| `07-memory-digital-modulation/` | notebook | Moduladores CPFSK, CPM y MSK y sus espectros |
| `08-ofdm-digital-modem/` | `ofdm-tx.grc`, `ofdm-rx.grc` | Módem OFDM (64 subportadoras, prefijo cíclico, BPSK, CRC32, sincronización) con enlace ZeroMQ; consultar la [carpeta](08-ofdm-digital-modem/) |

### Arquitectura del sistema
```mermaid
flowchart LR
  A[Audio / WAV / micrófono] --> B[Modulador: AM DSB-FC o NBFM]
  B --> C[Modelo de canal o SDR]
  C --> D[Demodulador]
  D --> E[Salida de audio + visualización espectral / temporal]
  R[Dongle RTL-SDR] --> W[Receptor WBFM] --> E
```

### Hardware
| Componente | Función |
|---|---|
| Dongle RTL-SDR (fuente Soapy RTL-SDR en el diagrama de flujo) | Receptor para el experimento 04 |
| Entrada/salida de audio de la PC | Fuente y salida de sonido para los experimentos 01-04 |

El modelo exacto del dongle no quedó registrado en los archivos.

### Estructura del repositorio
```
01-audio-playback/                diagramas de reproducción de audio y filtrado de micrófono
02-am-dsb-fc-transceiver/         diagramas AM tx / rx
03-nb-fm-transceiver/             diagramas NBFM tx / rx
04-wb-fm-receiver-rtl-sdr/        diagrama del receptor de radiodifusión FM
05-fm-modulation-demodulation/    notebook
06-memoryless-digital-modulation/ notebook
07-memory-digital-modulation/     notebook
08-ofdm-digital-modem/            diagramas OFDM tx / rx
docs/img/                         figuras exportadas desde las salidas de los notebooks
```

### Primeros pasos
- Diagramas de flujo: instalar GNU Radio 3.10 o posterior, abrir un archivo `.grc` en GNU Radio Companion y presionar Run. El experimento 04 también requiere gr-soapy con el módulo RTL-SDR de SoapySDR y un dongle conectado. El archivo WAV al que hace referencia `audio-playback.grc` no se incluye; configure el bloque WAV File Source para utilizar cualquier WAV propio.
- [GNU Radio en Ubuntu](https://www.youtube.com/watch?v=mpsbHPHyLGI) (video de instalación).
- Notebooks: ejecutar `pip install numpy scipy matplotlib jupyter` y luego `jupyter notebook`. El texto de los notebooks está mayormente en español.

### Resultados
| Figura | Descripción |
|---|---|
| <img src="docs/img/05-fig15.png" width="360"> | Espectro de la señal modulada en frecuencia (notebook FM) |
| <img src="docs/img/06-fig10.png" width="360"> | Forma de onda PSK que muestra la discontinuidad de fase entre símbolos |
| <img src="docs/img/07-fig7.png" width="360"> | PSD de Welch de una señal MSK, f<sub>c</sub> = 25 Hz |

Las etiquetas de los gráficos están en español.

### Créditos
Desarrollado por Elías David Álvarez Martínez en la Universidad Católica "Nuestra Señora de la Asunción" (Paraguay), 2025.

### Videos de demostración
<p align="center">
<a href="https://www.youtube.com/watch?v=J2AJL3caxe8"><img src="https://img.youtube.com/vi/J2AJL3caxe8/mqdefault.jpg" width="240" alt="QPSK y BPSK en GNU Radio"></a> <a href="https://www.youtube.com/watch?v=fvhuyuJImtI"><img src="https://img.youtube.com/vi/fvhuyuJImtI/mqdefault.jpg" width="240" alt="FSK en GNU Radio"></a><br>
<a href="https://www.youtube.com/watch?v=2MEZGW3d-iA"><img src="https://img.youtube.com/vi/2MEZGW3d-iA/mqdefault.jpg" width="240" alt="Módem digital, parte 1"></a> <a href="https://www.youtube.com/watch?v=HB_WA36_n34"><img src="https://img.youtube.com/vi/HB_WA36_n34/mqdefault.jpg" width="240" alt="Módem digital, parte 2"></a><br>
<sub>▶ QPSK/BPSK · FSK · módem digital SDR (partes 1 y 2), en YouTube (narración en español)</sub></p>

### Licencia
MIT, consultar `LICENSE`. Las figuras se comparten como referencia.
