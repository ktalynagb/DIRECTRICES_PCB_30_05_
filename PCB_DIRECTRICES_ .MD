---

# Documentación de Hardware: Control Motor N20 con L298N (Opción A)

**Proyecto:** Sistema de Control Valeria
**Diseño de PCB por:** Kta
**Especificaciones por:** Flux

---

## 1. Conexiones Generales del Sistema

El sistema completo se compone de tres bloques principales de procesamiento y potencia que se comunican a través de la PCB de distribución:

* **Bloque Lógico (Arduino Uno):** Se encarga de leer el encoder y generar las señales PWM. Se alimenta vía USB. *Nota para el ensamblaje: Los pines D9 (IN1) y D10 (IN2) del Arduino se conectarán directamente a las entradas IN1 e IN2 del módulo L298N mediante jumpers externos (no pasan por la PCB).*
* **Bloque de Potencia (L298N Estándar):** Recibe 12V de la PCB, recibe las señales de control del Arduino y envía la potencia regulada (M1, M2) de vuelta a la PCB para alimentar el motor.
* **Actuador/Sensor (Motor N20):** Se conecta de forma centralizada a la PCB mediante un único conector JST de 6 pines, el cual recibe la potencia del L298N y envía/recibe la lógica del encoder hacia el Arduino.

---

## 2. Diagrama de Enrutamiento de la PCB (Para Diseño)

El siguiente diagrama ilustra cómo la PCB actúa como el "hub" central. Kta, guíate con este esquema para entender qué señales deben unirse en el ruteo de las pistas (Nets):

```mermaid
flowchart LR
    %% Definición de estilos
    classDef power fill:#f9d0c4,stroke:#e06666,stroke-width:2px;
    classDef signal fill:#d9ead3,stroke:#93c47d,stroke-width:2px;
    classDef motor fill:#cfe2f3,stroke:#6fa8dc,stroke-width:2px;
    classDef pcb fill:#fff2cc,stroke:#d6b656,stroke-width:3px,stroke-dasharray: 5 5;

    %% Nodos Externos
    subgraph EXTERNO ["Dispositivos Externos"]
        F12[Fuente 12V]:::power
        ARD[Arduino Uno]:::signal
        L298_P[L298N Potencia]:::power
        L298_M[L298N Salida Motor]:::motor
    end

    %% Nodos de la PCB
    subgraph PCB ["Placa PCB (Distribución)"]
        H_IN[Header: Entrada 12V]:::power
        H_L298[Header: A L298N]:::power
        H_ARD[Header: Arduino I/O]:::signal
        H_OUT[Header: Desde L298N]:::motor
        JST[Conector JST PH2.0 Motor]:::pcb
    end

    %% Conexiones Fuente
    F12 -- "12V + GND" --> H_IN
    H_IN -- "Pista 12V" --> H_L298
    H_IN -- "Plano GND" --> H_L298
    H_L298 -- "12V + GND" --> L298_P

    %% Conexiones Arduino / Encoder
    ARD -- "5V + GND + C1 + C2" --> H_ARD
    H_ARD -- "Pista 5V" --> JST
    H_ARD -- "Plano GND" --> JST
    H_ARD -- "Pista C1" --> JST
    H_ARD -- "Pista C2" --> JST

    %% Conexiones Motor
    L298_M -- "M1 + M2" --> H_OUT
    H_OUT -- "Pista M1 (Potencia)" --> JST
    H_OUT -- "Pista M2 (Potencia)" --> JST
    
    %% Motor Físico
    JST -- "Cable 6 hilos" --> M_N20((Motor N20)):::pcb

```

---

## 3. Especificaciones y Tabla de Conexiones de la PCB

**Notas de diseño para Kta:**

* **Plano de Tierra:** Todas las señales `GND` de todos los conectores deben estar unidas a un plano de tierra común en la PCB.
* **Ancho de Pistas:** Las pistas correspondientes a `12V`, `M1` y `M2` deben ser más gruesas (calculadas para al menos 1A-2A), ya que transportan la potencia del motor. Las pistas `5V`, `C1` y `C2` son lógicas y pueden ser delgadas.

| Conector en PCB | Tipo de Conector / Pines | Pin Físico | Etiqueta / Señal | Destino Interno (Ruteo en PCB) |
| --- | --- | --- | --- | --- |
| **Entrada Potencia** | Header Pin  **2 Pines** | Pin 1 | `12V_IN` | Conectar a `12V_OUT` del Header del L298N |
|  |  | Pin 2 | `GND` | Plano de Tierra General |
| **Alim. Puente H** | Header Pin Hembra / **2 Pines** | Pin 1 | `12V_OUT` | Viene directo desde `12V_IN` |
|  |  | Pin 2 | `GND` | Plano de Tierra General |
| **I/O Arduino** | Header Pin Hembra / **4 Pines** | Pin 1 | `5V` | Conectar al Pin 5 (`VCC`) del JST |
|  |  | Pin 2 | `GND` | Plano de Tierra General |
|  |  | Pin 3 | `C1` (Canal A) | Conectar al Pin 3 (`C1`) del JST |
|  |  | Pin 4 | `C2` (Canal B) | Conectar al Pin 4 (`C2`) del JST |
| **Salidas Puente H** | Header Pin Hembra / **2 Pines** | Pin 1 | `M1_IN` | Conectar al Pin 1 (`M1`) del JST |
|  |  | Pin 2 | `M2_IN` | Conectar al Pin 6 (`M2`) del JST |
| **Salida a Motor N20** | **Molex JST PH2.0** / **6 Pines** | Pin 1 | `M1` | Viene desde `M1_IN` (Salida Puente H) |
|  |  | Pin 2 | `GND` | Plano de Tierra General |
|  |  | Pin 3 | `C1` (Canal A) | Viene desde `C1` (I/O Arduino) |
|  |  | Pin 4 | `C2` (Canal B) | Viene desde `C2` (I/O Arduino) |
|  |  | Pin 5 | `VCC` (5V Encoder) | Viene desde `5V` (I/O Arduino) |
|  |  | Pin 6 | `M2` | Viene desde `M2_IN` (Salida Puente H) |