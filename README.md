# ATLAS-0: Zero-Trace Spatial & Episodic Key Derivation Standard (v1.0)

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Standard](https://img.shields.io/badge/Standard-ATLAS--0_v1.0-00e5ff.svg)](#)
[![Post-Quantum Resistance](https://img.shields.io/badge/Post--Quantum-160%2B_Bits_Entropy-00e676.svg)](#21-post-quantum-resistance-analysis--decryption-time)
[![Architecture](https://img.shields.io/badge/Runtime-100%25_Offline_Zero--Trace-orange.svg)](#4-cryptographic-derivation--zero-trace-execution)
[![DOI](https://zenodo.org/badge/github/1482854524.svg)](https://doi.org/10.5281/zenodo.24806944)

> **Author / Autor:** Cristian Ignacio Engelbert Inostroza  
> **Year / Año:** 2026  
> **License / Licencia:** CC0 1.0 Universal (Public Domain — Open Common Good / Dominio Público)  
> **Language / Idioma:** [English](#english-specification) | [Español](#especificación-en-español)

---

<a name="english-specification"></a>
## 🇬🇧 English Specification

### 1. Manifesto & Purpose
As artificial intelligence and advanced computing evolve, traditional digital security models expose a structural vulnerability: they rely on secrets stored on servers, cloud password managers, or physical devices that can be intercepted, leaked, or profiled through large-scale data analysis.

**ATLAS-0** is an open, patent-free, decentralized standard designed to return absolute sovereignty over master cryptographic keys to human beings. Its core principle is simple: **the only unbreachable vault is the intersection between physical coordinates on Earth and an individual's undigitized episodic memory**.

No data is transmitted, no files are written to disk, and no servers participate in key generation. The cryptographic seed exists exclusively in volatile memory at the exact moment the human mind reconstructs its spatial coordinates and private life events.

---

### 2. Protocol Architecture (The 3-Node Rule)
To withstand both AI-assisted biographical profiling and post-quantum brute-force attacks (Grover's algorithm), every **ATLAS-0** key enforces a minimum floor of **160 bits of effective entropy**.

This is achieved through the deterministic concatenation of **3 independent Geo-Episodic Nodes**, where each node contains exactly **3 mandatory layers**:

1. **Spatial Layer (Fixed Grid — `GRID`):**  
   A standardized geographic cell using a 10-digit **Open Location Code (Plus Code)** (~14 × 14 meters precision). Open grids eliminate human GPS precision drift (centimeter or meter deviations) and remove reliance on proprietary mapping providers.
2. **Narrative Layer (Private Event — `EVENT`):**  
   An intimate biographical event—**undocumented in public records, messages, or social media**—that occurred within that grid cell. To ensure exact reproducibility decades later without synonym or accent errors, it is normalized under strict ASCII lowercase syntax without articles: `[noun]-[infinitive_verb]` (e.g., `cigarette-smoke`).
3. **Sensory or Temporal Layer (Anchor — `ANCHOR`):**  
   An unrecorded private micro-detail linked to that specific moment (a color, a present object, exact age, or weather detail) normalized into a single alphanumeric token (e.g., `15` or `bluejacket`).

---

### 2.1 Post-Quantum Resistance Analysis & Decryption Time
To evaluate **ATLAS-0** against an Artificial Superintelligence equipped with fault-tolerant quantum computing, the theoretical bound of **Grover's Algorithm** is applied, reducing brute-force search complexity from $2^N$ classical operations to $2^{N/2}$ quantum operations.

Assuming an extreme adversarial scenario—where the AI automatically filters out oceans and uninhabited terrain, uses predictive language models to narrow biographical dictionaries, and operates at a sustained rate of **$10^{12}$ (one trillion) quantum operations per second**—estimated decryption times across compliance tiers are:

| Implementation Tier | Effective Entropy ($N$) | Quantum Operations ($2^{N/2}$) | Estimated Decryption Time | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Sub-Standard** (1–2 obvious nodes without anchors) | 80 bits | $2^{40} \approx 1.1 \times 10^{12}$ | ~1.1 seconds | **Vulnerable** |
| **Partial Standard** (3 basic nodes without sensory anchors) | 110 bits | $2^{55} \approx 3.6 \times 10^{16}$ | ~10 hours to 4 days | **Insufficient** |
| **Full ATLAS-0 Standard** (3 nodes + 3 private events + 3 anchors) | **≥ 160 bits** | **$2^{80} \approx 1.2 \times 10^{24}$** | **~38,000 years** | **Unbreakable** |

Requiring all **three layers per node** (`GRID` + `EVENT` + `ANCHOR`) pushes the mathematical barrier beyond the practical temporal reach of projected quantum computing while keeping the secret entirely inside biological memory.

---

### 3. Normalization & Canonical Construction Rules
To prevent the *avalanche effect* (where a single character mismatch produces a completely different cryptographic hash), every **ATLAS-0** implementation must apply deterministic sanitization before derivation:

* **Chronological Order:** Nodes must be ordered strictly from oldest to most recent event (`Node 1` → `Node 2` → `Node 3`).
* **Canonical String Format:**  
  `[GRID_1]:[EVENT_1]:[ANCHOR_1]|[GRID_2]:[EVENT_2]:[ANCHOR_2]|[GRID_3]:[EVENT_3]:[ANCHOR_3]`
* **Text Sanitization:** Convert all characters to standard lowercase ASCII, stripping diacritics, punctuation marks, and whitespace.
* **Operational Security Criteria:**
  * Never use registered home addresses, current workplaces, or locations posted on social media.
  * At least one of the three events must be known exclusively by the key holder (zero witnesses).

---

### 4. Cryptographic Derivation & Zero-Trace Execution
Once assembled in volatile memory (RAM), the canonical string is processed using a memory-hard or high-iteration Key Derivation Function (KDF):

* **Reference Implementation (`atlas-0-v1.html`):** Uses native Web Crypto API `PBKDF2-HMAC-SHA512` (600,000 iterations, public standard salt `ATLAS-0-STANDARD-V1`) or `Argon2id` (64 MB minimum memory, 3 iterations) to derive a **256-bit** or **512-bit** master seed compatible with cold wallets (BIP-39), disk encryption (VeraCrypt/LUKS), or local vaults (KeePass).
* **Zero-Trace Guarantee:** The reference tool is distributed as a single self-contained HTML/JS file with zero external dependencies, zero network requests, and an explicit `WIPE RAM` routine.

---

### 5. Quick Start (Air-Gapped Usage)
1. Download `atlas-0-v1.html` from this repository.
2. Transfer the file to an offline device or disconnect your network interfaces (Wi-Fi / Ethernet / Bluetooth).
3. Open `atlas-0-v1.html` in any modern web browser.
4. Enter your 3 Geo-Episodic Nodes, verify that effective entropy reaches **≥ 160 bits**, and run the **Memory Reconstruction Check** before relying on the derived master key.
5. Click **WIPE RAM** and close the browser tab when finished.

## Security Hardening: The Three Orthogonality Rules (v1.1 Draft)

To defend against targeted AI-assisted biographical profiling and social engineering dictionary attacks, compliant ATLAS-0 implementations and users MUST enforce three strict orthogonality rules when selecting Geo-Episodic Nodes:

### 1. Geographic Decoupling (The "Ghost Node" Requirement)
At least one of the three chronological nodes MUST correspond to a one-time transit location with zero digital footprint (no geotagged photos, no electronic payment records, no public registries, and no social graph correlation). Binding at least one node to an unrecorded physical grid square (~14x14m) prevents an adversary from collapsing the global Plus Code search space using known home, work, or travel histories.

### 2. Semantic Inversion (Zero Location-Event Correlation)
The normalized `noun-verb` narrative layer MUST NOT describe the expected functional purpose of the chosen location (e.g., avoiding `exam-passed` at a university or `wave-surfed` at a beach). Instead, users must encode a private, accidental anomaly that occurred at that spot (e.g., `shoe-ripped` or `coffee-spilled`), ensuring the event cannot be inferred from map semantics or public records.

### 3. Non-Visual Private Sensory Anchors
The third layer (Sensory/Temporal Anchor) MUST exclude visually observable attributes that could appear in photographs or surveillance footage (such as clothing colors or public objects). Anchors must be restricted to internal, unrecorded physiological or sensory states—such as an acute physical sensation, localized temperature, specific odor, or internal timing discrepancy (e.g., `cold-ankles`, `sulfur-smell`, `watch-slow`).

### Threat Model Summary
| Attack Vector | Naive Selection | ATLAS-0 Orthogonality Hardened |
| :--- | :--- | :--- |
| **Biographical Graph Scraping** | Vulnerable (known addresses) | Mitigated (requires >=1 zero-trace transit node) |
| **AI Semantic Prediction** | Vulnerable (location-linked verbs) | Mitigated (anomalous `noun-verb` decoupling) |
| **Photo / Metadata Leakage** | Vulnerable (visual clothing/object anchors) | Mitigated (non-visual internal sensory anchors) |
---

<a name="especificación-en-español"></a>
## 🇪🇸 Especificación en Español

### 1. Declaración de Propósito (El Manifiesto)
A medida que los sistemas de inteligencia artificial y la computación avanzada evolucionan, los modelos tradicionales de seguridad digital presentan una vulnerabilidad estructural: dependen de secretos almacenados en servidores, gestores en la nube o dispositivos físicos susceptibles de ser interceptados, filtrados o perfilados mediante análisis masivo de datos.

**ATLAS-0** nace como un estándar abierto, gratuito y descentralizado diseñado para devolver al ser humano la soberanía absoluta sobre sus llaves criptográficas maestras. Su principio rector es simple: **la única bóveda inviolable es la intersección entre el espacio físico del planeta y la memoria episódica no digitalizada de un individuo**.

Ningún dato se transmite, ningún archivo se guarda y ningún servidor participa en el proceso. La clave existe únicamente en el instante en que la mente humana reconstruye sus coordenadas y vivencias.

---

### 2. Arquitectura del Protocolo (La Regla de los 3 Nodos)
Para resistir tanto el perfilamiento biográfico asistido por inteligencia artificial como los ataques de fuerza bruta post-cuánticos (algoritmo de Grover), toda clave **ATLAS-0** exige un piso mínimo de **160 bits de entropía efectiva**.

Esto se logra mediante la concatenación determinista de **3 Nodos Geo-Episódicos independientes**, donde cada nodo contiene exactamente **3 capas**:

1. **Capa Espacial (Cuadrante Fijo — `GRID`):**  
   Una celda geográfica estandarizada mediante **Open Location Code (Plus Codes)** de 10 dígitos (precisión aproximada de 14 × 14 metros). El uso de cuadrículas abiertas elimina el error humano de precisión GPS (desviaciones de centímetros o metros) y evita la dependencia de plataformas comerciales propietarias.
2. **Capa Narrativa (Hecho Privado — `EVENT`):**  
   Un acontecimiento biográfico íntimo, **no documentado en registros públicos ni redes sociales**, ocurrido en ese cuadrante. Para garantizar reproducibilidad exacta décadas después sin errores de sinónimos o acentuación, se normaliza bajo sintaxis estricta en minúsculas, sin tildes ni artículos: `[sustantivo]-[verbo_infinitivo]` (ejemplo: `cigarro-fumar`).
3. **Capa Sensorial o Temporal (Ancla — `ANCHOR`):**  
   Un micro-dato privado asociado al momento (un color específico, un objeto presente, una edad exacta o una condición climática no registrada) normalizado en una sola palabra o número (ejemplo: `15` o `chaquetaazul`).

---

### 2.1 Análisis de Resistencia Post-Cuántica y Tiempos de Descifrado
Para evaluar la seguridad de **ATLAS-0** frente a una Superinteligencia Artificial equipada con computación cuántica tolerante a fallos, se aplica el límite teórico del **Algoritmo de Grover**, el cual reduce la complejidad de búsqueda por fuerza bruta de $2^N$ operaciones clásicas a $2^{N/2}$ operaciones cuánticas.

Asumiendo un escenario adversario extremo —donde la inteligencia artificial filtra océanos y zonas deshabitadas, utiliza modelos predictivos para reducir el diccionario biográfico del usuario y opera a una velocidad sostenida de **$10^{12}$ (un billón) de operaciones cuánticas por segundo**—, los tiempos estimados de ruptura según el nivel de cumplimiento del estándar son los siguientes:

| Nivel de Implementación | Entropía Efectiva ($N$) | Operaciones Cuánticas ($2^{N/2}$) | Tiempo Estimado de Descifrado | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **Sub-estándar** (1 o 2 nodos obvios sin ancla) | 80 bits | $2^{40} \approx 1.1 \times 10^{12}$ | ~1.1 segundos | **Vulnerable** |
| **Estándar Parcial** (3 nodos básicos sin ancla sensorial) | 110 bits | $2^{55} \approx 3.6 \times 10^{16}$ | ~10 horas a 4 días | **Insuficiente** |
| **Estándar ATLAS-0 Completo** (3 nodos + 3 eventos privados + 3 anclas) | **≥ 160 bits** | **$2^{80} \approx 1.2 \times 10^{24}$** | **~38.000 años** | **Invulnerable** |

Este cálculo demuestra que la inclusión obligatoria de las **tres capas por nodo** (`GRID` + `EVENT` + `ANCHOR`) eleva la barrera matemática más allá del alcance temporal práctico de la computación cuántica proyectada, manteniendo la clave íntegramente en la memoria biológica del titular.

---

### 3. Reglas de Normalización y Construcción
Para evitar el *efecto avalancha* (donde una sola letra distinta genera un hash completamente diferente), toda implementación compatible con **ATLAS-0** aplica las siguientes reglas de saneamiento antes de derivar la clave:

* **Orden estricto:** Los 3 nodos se ordenan cronológicamente desde el evento más antiguo hasta el más reciente (`Nodo 1` → `Nodo 2` → `Nodo 3`).
* **Formato de cadena canónica:**  
  `[GRID_1]:[EVENT_1]:[ANCHOR_1]|[GRID_2]:[EVENT_2]:[ANCHOR_2]|[GRID_3]:[EVENT_3]:[ANCHOR_3]`
* **Saneamiento:** Todo carácter se convierte a minúsculas ASCII estándar, eliminando tildes, signos de puntuación adicionales y espacios en blanco.
* **Criterios de seguridad operativa:**
  * Prohibido utilizar domicilios registrados, lugares de trabajo actuales o ubicaciones publicadas en fotografías o redes sociales.
  * Al menos uno de los tres eventos debe ser conocido exclusivamente por el titular (cero testigos).

---

### 4. Derivación Criptográfica y Ejecución Cero-Rastro
Una vez ensamblada la cadena canónica en memoria volátil (RAM), la herramienta de referencia la procesa mediante una función de derivación resistente a fuerza bruta:

* **Implementación de Referencia (`atlas-0-v1.html`):** Utiliza la API criptográfica nativa `PBKDF2-HMAC-SHA512` (600.000 iteraciones con *salt* público `ATLAS-0-STANDARD-V1`) o `Argon2id` (mínimo 64 MB de memoria, 3 iteraciones) para generar una semilla maestra de **256 o 512 bits** compatible con billeteras frías (BIP-39), cifrado de discos (VeraCrypt/LUKS) o bóvedas locales (KeePass).
* **Garantía Zero-Trace:** La aplicación oficial se distribuye en un único archivo HTML/JS autocontenido, sin dependencias externas, sin peticiones de red y con borrado explícito de memoria (`WIPE RAM`).

---

### 5. Guía Rápida de Uso Desconectado (Air-Gapped)
1. Descarga el archivo `atlas-0-v1.html` desde este repositorio.
2. Transfiere el archivo a un equipo sin conexión o desactiva tus interfaces de red (Wi-Fi / Ethernet / Bluetooth).
3. Abre `atlas-0-v1.html` en cualquier navegador web moderno.
4. Ingresa tus 3 Nodos Geo-Episódicos, verifica que la entropía efectiva alcance **≥ 160 bits** y ejecuta la **Prueba de Reconstrucción de Memoria** antes de usar la clave derivada.
5. Presiona **WIPE RAM** y cierra la pestaña al terminar.

---

### Citation / Cómo Citar este Estándar
```bibtex
@misc{engelbert2026atlas0,
  author       = {Engelbert Inostroza, Cristian Ignacio},
  title        = {ATLAS-0: Zero-Trace Spatial \& Episodic Key Derivation Standard (v1.0)},
  year         = {2026},
  publisher    = {GitHub / Zenodo},
  note         = {Public Domain Standard (CC0 1.0 Universal)}
}
