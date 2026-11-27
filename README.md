# Embotelladora — Línea A07 (Gemelo Digital IoT / SCADA en Node-RED)

Simulación y sistema de supervisión industrial (**IoT / SCADA**) para una línea de embotellado automatizada (**Línea A07**), implementado en **Node-RED** con arquitectura desacoplada sobre **MQTT**, dashboard web propio por **WebSocket** y persistencia histórica en archivos.

---

## Arquitectura

El sistema está dividido en **4 capas independientes** (una por pestaña en Node-RED). La capa de presentación actúa como un cliente MQTT separado y **no accede directamente** al estado interno del simulador; toda la comunicación entre planta y supervisión pasa estrictamente por el broker MQTT.

```mermaid
flowchart LR
    subgraph Planta["Simulador y Control (Línea A07)"]
        S["1. Simulación<br/>Modelo físico (2 Hz / 50 ms)"] --> C["2. Control y Supervisión<br/>KPI · Alarmas · Enclavamientos"]
        C --> M["3. Comunicaciones MQTT<br/>Publicación y suscripción"]
        M -->|commands validados| C
        C -->|consignas| S
    end

    B(("Broker MQTT<br/>localhost:1883"))

    M <-->|telemetry, status, alarms,<br/>ack, commands| B
    B <-->|Cliente independiente<br/>utm-a07-dash-g8| D["4. Presentación<br/>Dashboard HTTP + WebSocket<br/>Persistencia CSV / JSONL"]
    D <-->|"/a07 · /ws/a07"| U["Navegador Web"]
```

### Capas del sistema

1. **Simulación (Modelo físico):**
   - Ejecuta un *tick* cada `0,5 s` (`2 Hz`) e integra con sub-pasos de `50 ms` usando `dt` real.
   - Modela rampa de velocidad limitada hacia la consigna, fase del ciclo ($d\phi/dt = v/60$) y llenado en zona de trabajo ($dL/dt = (Q/V_b)\cdot 100$).
   - Incorpora perturbaciones estocásticas realistas: variación de caudal (**proceso de Ornstein-Uhlenbeck**), micro-paradas del despaletizador y defectos aleatorios de tapa y etiqueta.
2. **Lógica de control y supervisión:**
   - **Cadena de telemetría:** instantánea del modelo → cálculo de **KPI** → **motor de alarmas** → empaquetado de comunicaciones.
   - **Cadena de comandos:** recibe comandos desde MQTT, aplica **deduplicación**, validación de rangos y **enclavamientos** (*interlocks*), y confirma aceptaciones, rechazos o duplicados en el tópico `ack`.
3. **Comunicaciones MQTT (Simulador):**
   - Único punto de contacto entre el simulador y el broker MQTT, con políticas de **QoS**, **Retain** y **Last Will and Testament (LWT)** (`online: false`).
4. **Presentación (Dashboard y Persistencia):**
   - Sirve una interfaz web propia en `http://localhost:1880/a07` (`/a07`, `/a07/app.css`, `/a07/app.js`) conectada en tiempo real mediante WebSocket (`/ws/a07`).
   - Persiste datos en `A07_DATA_DIR` (o `~/.node-red/a07-data` por defecto):
     - `alarmas.jsonl` — registro de alarmas.
     - `historico-AAAA-MM-DD.csv` — serie histórica diaria.
     - `eventos.jsonl` — bitácora de eventos y comandos.

---

## Contrato de tópicos MQTT

| Tópico | Dirección (Simulador) | QoS | Retain | Propósito |
| :--- | :---: | :---: | :---: | :--- |
| `utm/iot/A07/telemetry` | Publica | `0` | No | Telemetría en tiempo real a `2 Hz` (cada muestra reemplaza a la anterior). |
| `utm/iot/A07/status` | Publica | `1` | Sí | Estado actual de la línea + **LWT** (`online: false`) para clientes nuevos. |
| `utm/iot/A07/alarms` | Publica | `1` | No | Emisión de eventos individuales de alarma. |
| `utm/iot/A07/alarms/active` | Publica | `1` | Sí | Lista vigente de alarmas activas para sincronización inmediata. |
| `utm/iot/A07/ack` | Publica | `1` | No | Confirmación, rechazo o detección de duplicado de comandos. |
| `utm/iot/A07/commands` | Suscribe | `1` | No | Recepción de consignas y comandos operativos desde el dashboard/supervisión. |

---

## Puesta en marcha

### Requisitos
- **Node.js** 18+ y **Node-RED** instalado globalmente (`npm install -g node-red`).
- Un **broker MQTT** ejecutándose en `localhost:1883` (por ejemplo, [Eclipse Mosquitto](https://mosquitto.org/)).

### Ejecución
1. Inicia tu broker MQTT en `localhost:1883`.
2. Clona el repositorio o importa `flows.json` desde Node-RED:
   ```bash
   git clone https://github.com/tcuenca1/Embotelladora.git
   cd Embotelladora
   node-red flows.json
   ```
3. Abre el editor de Node-RED en `http://localhost:1880` (opcional) y el dashboard de supervisión en:
   ```text
   http://localhost:1880/a07
   ```
4. *(Opcional)* Define la variable de entorno `A07_DATA_DIR` si deseas cambiar la ruta donde se guardan los archivos CSV/JSONL.

---

## Estructura del repositorio

```text
Embotelladora/
├── flows.json        # Flujos completos de Node-RED (4 capas, 71 nodos)
├── flows_cred.json   # Archivo de credenciales de proyecto Node-RED
├── package.json      # Metadatos del proyecto Node-RED
└── README.md         # Documentación técnica
```
