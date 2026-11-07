<p align="center"><img src="figures/ofdm-transmitter-block-diagram.png" width="720" alt="OFDM transmitter block diagram"></p>
<h1 align="center">OFDM Digital Modem in GNU Radio</h1>
<p align="center"><b>File transmitter and receiver built on the GNU Radio OFDM blocks, with header/payload framing, CRC32 and synchronization.</b><br>
<img src="https://img.shields.io/badge/GNU%20Radio-Companion-1f6feb"> <img src="https://img.shields.io/badge/OFDM-64%20carriers-orange"> <img src="https://img.shields.io/badge/ZeroMQ-local%20link-green"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

### Overview
A text file is split into packets, protected with a CRC32, framed with an OFDM header and modulated onto 64 subcarriers with a cyclic prefix. The receiver detects the frame, estimates the channel, equalizes, decodes the header and payload, checks the CRC32 and writes the recovered bytes to a file. The two flowgraphs are adapted from an existing GNU Radio OFDM example and are connected through a local ZeroMQ link; the same signal was also observed around 915 MHz with an SDR spectrum browser.

### Highlights
- FFT length 64, cyclic prefix of fft_len/4 = 16 samples.
- 48 occupied carriers, with four pilot carriers at -21, -7, 7, 21 (pilot symbols 1, 1, 1, -1).
- BPSK for both the header and the payload (`digital.constellation_bpsk()`).
- Two synchronization words feed a Schmidl and Cox synchronizer (`digital_ofdm_sync_sc_cfb`) and the channel estimator at the receiver.
- Header generation/parsing plus CRC32 on the payload (`digital_crc32_bb`).
- Transmitter reads `input.txt` in a loop; receiver writes `received.bin`.

### System architecture
```mermaid
flowchart LR
  F[input.txt] --> C[CRC32] --> H[Header generator] --> M[BPSK mapper]
  M --> A[Carrier allocator + pilots + sync words] --> I[IFFT 64] --> P[Cyclic prefix 16] --> Z[ZeroMQ PUB]
  Z --> S[ZeroMQ SUB] --> Y[Schmidl-Cox sync + CFO correction] --> D[Header/payload demux]
  D --> E[FFT + channel estimation + equalizer] --> X[BPSK decoder + header parser + CRC32] --> R[received.bin]
```

### Hardware
| Component | Role |
|---|---|
| PC running GNU Radio | Transmitter and receiver flowgraphs, linked over `tcp://127.0.0.1:50001` (ZeroMQ) |
| HackRF One | Over-the-air transmitter at 915 MHz and 2 MS/s |
| Nooelec NESDR Mini 2+ (RTL2832U/R820T2) | Over-the-air receiver at 915 MHz and 2 MS/s; the spectrum capture used 49.5 dB LNA gain |

### Repository layout
```
ofdm-tx.grc     transmitter flowgraph (file source to ZeroMQ publisher)
ofdm-rx.grc     receiver flowgraph (ZeroMQ subscriber to received.bin)
input.txt       sample message transmitted in a loop
figures/        block diagram, flowgraph screenshots, spectra and constellations
```

### Getting started
1. Install GNU Radio 3.10 or later (with gr-zeromq and embedded Python blocks).
2. Open `ofdm-rx.grc` in GNU Radio Companion and run it, then open `ofdm-tx.grc` and run it, both from this folder (the transmitter reads `input.txt` from the working directory).
3. The recovered text is written to `received.bin` in the receiver's working directory.

Reported environment: Ubuntu 24.04.2 LTS; GNU Radio 3.10.9.2; Python 3.12.3; SciPy 1.11.4; SoapySDR 0.8.1; gr-osmosdr 0.2.5; rtl-sdr 2.0.1.

### Results
| Figure | Caption |
|---|---|
| <img src="figures/simulation-spectra-constellations.png" width="320"> | Simulation: transmitted spectrum and BPSK constellations of header and payload at the receiver (axis labels in Spanish) |
| <img src="figures/hardware-spectrum-915mhz.png" width="320"> | Spectrum captured with an SDR at a 915 MHz center frequency |
| <img src="figures/zmq-transmitter-flowgraph.png" width="320"> | Transmitter flowgraph |
| <img src="figures/zmq-receiver-flowgraph.png" width="320"> | Receiver flowgraph |

The block diagram at the top is labeled in Spanish.

The simulated/ZeroMQ chain reconstructed the transmitted data. In the first over-the-air test, with the HackRF One alone, the signal arrived too weak: it was barely distinguishable from noise and the receiver reported `Detected an invalid packet` and `Parser returned #f`. In later lab tests, using a transmitter with higher amplification, the over-the-air link worked and the receiver reconstructed the data. With the HackRF One alone the received signal remains very weak.

Next steps: add frequency-, time- and phase-offset compensation to make the link robust beyond lab distances.

### Demo videos
<p align="center">
<a href="https://www.youtube.com/watch?v=2MEZGW3d-iA"><img src="https://img.youtube.com/vi/2MEZGW3d-iA/mqdefault.jpg" width="240" alt="Digital modem, part 1"></a> <a href="https://www.youtube.com/watch?v=HB_WA36_n34"><img src="https://img.youtube.com/vi/HB_WA36_n34/mqdefault.jpg" width="240" alt="Digital modem, part 2"></a><br>
<sub>▶ SDR digital modem, parts 1 and 2, on YouTube (narration in Spanish)</sub></p>

### Team & credits
Developed by Elías Álvarez and Tania Romero at Universidad Católica "Nuestra Señora de la Asunción" (Paraguay), 2025. Flowgraphs adapted from an OFDM example by Eshan Ramesh.

## Español

### Descripción
Un archivo de texto se divide en paquetes, se protege con CRC32, se encabeza con una cabecera OFDM y se modula sobre 64 subportadoras con prefijo cíclico. El receptor detecta la trama, estima el canal, ecualiza, decodifica cabecera y carga útil, verifica el CRC32 y escribe los bytes recuperados en un archivo. Los dos flujogramas están adaptados de un ejemplo de GNU Radio y se conectan por un enlace ZeroMQ local; la misma señal también se observó cerca de 915 MHz con un analizador de espectro de SDR.

### Puntos destacados
- FFT de 64 puntos, prefijo cíclico de fft_len/4 = 16 muestras.
- 48 portadoras ocupadas, con cuatro pilotos en -21, -7, 7, 21 (símbolos 1, 1, 1, -1).
- BPSK en cabecera y carga útil.
- Dos palabras de sincronización alimentan el sincronizador Schmidl-Cox y el estimador de canal.
- Generación y análisis de cabecera, y CRC32 sobre la carga útil.

### Hardware

| Componente | Función |
|---|---|
| PC con GNU Radio | Flujogramas transmisor y receptor, enlazados mediante ZeroMQ en `tcp://127.0.0.1:50001` |
| HackRF One | Transmisor por aire a 915 MHz y 2 MS/s |
| Nooelec NESDR Mini 2+ (RTL2832U/R820T2) | Receptor por aire a 915 MHz y 2 MS/s; la captura de espectro usó una ganancia LNA de 49,5 dB |

### Uso
1. Instalar GNU Radio 3.10 o superior (con gr-zeromq).
2. Abrir y ejecutar `ofdm-rx.grc` y luego `ofdm-tx.grc` desde esta carpeta (el transmisor lee `input.txt`).
3. El texto recuperado se escribe en `received.bin`.

Entorno documentado: Ubuntu 24.04.2 LTS; GNU Radio 3.10.9.2; Python 3.12.3; SciPy 1.11.4; SoapySDR 0.8.1; gr-osmosdr 0.2.5; rtl-sdr 2.0.1.

### Resultados
La cadena simulada/ZeroMQ reconstruyó los datos transmitidos. En la primera prueba por aire, solo con el HackRF One, la señal llegó demasiado débil: apenas se distinguía del ruido y el receptor mostró `Detected an invalid packet` y `Parser returned #f`. En pruebas posteriores en el laboratorio, con un transmisor de mayor amplificación, el enlace por aire funcionó y el receptor reconstruyó los datos. Solo con el HackRF One la señal recibida sigue siendo muy débil.

Próximos pasos: incorporar compensación de desfases de frecuencia, tiempo y fase para que el enlace sea robusto más allá de distancias de laboratorio.

### Créditos
Desarrollado por Elías Álvarez y Tania Romero en la Universidad Católica "Nuestra Señora de la Asunción" (Paraguay), 2025. Flujogramas adaptados de un ejemplo OFDM de Eshan Ramesh.
