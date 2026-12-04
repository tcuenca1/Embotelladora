# Embotelladora — Línea A07

[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-blue.svg?style=flat)](./LICENSE)
[![Node-RED](https://img.shields.io/badge/Node--RED-Flows-8F0000.svg?style=flat)](https://nodered.org/)
[![MQTT](https://img.shields.io/badge/Protocolo-MQTT-660066.svg?style=flat)](https://mqtt.org/)
[![WebSocket](https://img.shields.io/badge/Tiempo%20Real-WebSocket-010101.svg?style=flat)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

Gemelo digital y sistema de supervisión industrial (**IoT / SCADA**) para una línea de embotellado automatizada (**Línea A07**), implementado en **Node-RED** con arquitectura desacoplada sobre **MQTT**, dashboard web propio por **WebSocket** y persistencia histórica en archivos CSV y JSONL.

---

## Características principales

- **Modelo físico continuo en tiempo real:** integración cada `0,5 s` (`2 Hz`) con sub-pasos de `50 ms`, rampa limitada hacia consigna, fase del ciclo y llenado en zona de trabajo.
- **Perturbaciones estocásticas realistas:** variación de caudal mediante proceso de **Ornstein-Uhlenbeck**, micro-paradas del despaletizador y defectos aleatorios de tapa y etiqueta.
- **Control industrial y supervisión:** cálculo de KPI, motor de alarmas y validador de comandos con deduplicación, rangos, enclavamientos (*interlocks*) y confirmación vía `ack`.
- **Desacoplamiento estricto por MQTT:** la capa de dashboard corre como cliente MQTT independiente (`utm-a07-dash-g8`), sin acceso directo al estado interno del simulador.
- **Dashboard propio + persistencia:** interfaz web en `http://localhost:1880/a07` conectada por WebSocket (`/ws/a07`) y registro automático en `alarmas.jsonl`, `historico-AAAA-MM-DD.csv` y `eventos.jsonl`.

---

## Arquitectura

El sistema se organiza en **4 capas independientes** (una por pestaña en `flows.json`), comunicadas entre planta y supervisión exclusivamente a través del broker MQTT (`localhost:1883`):

| Capa (Pestaña Node-RED) | Rol | Responsabilidades clave |
| :--- | :--- | :--- |
| **1. Simulación (Modelo físico)** | Planta | Genera *ticks* a `2 Hz`, integra velocidad, fase ($d\phi/dt = v/60$) y llenado ($dL/dt = (Q/V_b)\cdot 100$) en sub-pasos de `50 ms` y aplica perturbaciones estocásticas. |
| **2. Control y supervisión** | Lógica industrial | Procesa telemetría (instantánea → KPI → motor de alarmas) y valida comandos entrantes (deduplicación, rangos, enclavamientos y emisión de `ack`). |
| **3. Comunicaciones MQTT** | Puente de planta | Único punto de contacto del simulador con el broker; aplica políticas de **QoS**, **Retain** y **Last Will and Testament (LWT)** (`online: false`). |
| **4. Presentación (Dashboard)** | SCADA / HMI | Cliente MQTT independiente que sirve `/a07`, `/a07/app.css` y `/a07/app.js`, enlaza el navegador por WebSocket (`/ws/a07`) y persiste histórico en `A07_DATA_DIR` o `~/.node-red/a07-data`. |

### Contrato de tópicos MQTT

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

- **Node.js 18+** y **Node-RED** (`npm install -g node-red`)
- Un **broker MQTT** ejecutándose en `localhost:1883` (por ejemplo, [Eclipse Mosquitto](https://mosquitto.org/))

### Ejecución

1. Inicia tu broker MQTT en `localhost:1883`.
2. Clona el repositorio y ejecuta Node-RED con `flows.json`:
   ```bash
   git clone https://github.com/tcuenca1/Embotelladora.git
   cd Embotelladora
   node-red flows.json
   ```
3. Abre el dashboard de supervisión en `http://localhost:1880/a07` *(y el editor de Node-RED en `http://localhost:1880` si deseas inspeccionar las 4 pestañas)*.
4. *(Opcional)* Define `A07_DATA_DIR` para cambiar la ruta de persistencia de los archivos CSV y JSONL.

---

## Estructura del proyecto

```text
Embotelladora/
├── flows.json        # Flujos completos de Node-RED (4 capas, 71 nodos)
├── flows_cred.json   # Archivo de credenciales de proyecto Node-RED
├── package.json      # Metadatos del proyecto Node-RED
├── LICENSE           # Licencia MIT
└── README.md         # Documentación técnica
```

---

## Licencia y autoría

Distribuido bajo licencia **MIT**. Consulta el archivo [LICENSE](./LICENSE) para más detalles.

Desarrollado por **Terry Cuenca** ([@tcuenca1](https://github.com/tcuenca1)) y **Juan**.
