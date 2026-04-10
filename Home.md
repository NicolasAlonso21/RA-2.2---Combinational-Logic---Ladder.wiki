# Sistema de Monitoreo de Tanque Químico

**Curso:** Automatización y Control de Procesos
**Estudiane:** Nicolas Santiago Alonso Torres  
**Universidad:** Universidad de La Sabana  
**Proyecto:** RA3 — Lógica Combinacional con PLC  

***
El proyecto busca automatizar el monitoreo de niveles de un tanque de líquido químico usando lógica combinacional programada en un PLC, reduciendo el consumo de energía y el desperdicio de líquido.

El sistema utiliza **3 sensores de nivel** para determinar el estado del tanque y activar **5 indicadores visuales** según la condición detectada.

***
## 2. Arquitectura del Sistema

```
         ┌─────────────┐
  B3 ────│             │──── H1 (Nivel correcto)
  B2 ────│   Arduino   │──── H2 (Nivel bajo)
  B1 ────│  Uno + PLC  │──── H3 (Nivel alto)
         │  (OpenPLC)  │──── H4 (Tanque vacío)
         └─────────────┘──── H5 (Error sensor)
```

### Entradas — Sensores

| Sensor | Ubicación en el tanque | Pin Arduino | Dirección OpenPLC |
|--------|------------------------|-------------|-------------------|
| B1 | Parte inferior (tanque vacío) | Pin 2 | `%IX0.0` |
| B2 | Parte media (nivel mínimo) | Pin 3 | `%IX0.1` |
| B3 | Parte superior (desbordamiento) | Pin 4 | `%IX0.2` |

### Salidas — Indicadores

| Indicador | Descripción | Pin Arduino | Dirección OpenPLC | Color LED |
|-----------|-------------|-------------|-------------------|-----------|
| H1 | Nivel correcto | Pin 7 | `%QX0.3` | 🟢 Verde |
| H2 | Nivel bajo | Pin 8 | `%QX0.4` | 🟡 Amarillo |
| H3 | Nivel alto / desbordamiento | Pin 12 | `%QX0.5` | 🔴 Rojo |
| H4 | Tanque vacío | Pin 13 | `%QX0.6` | ⚪ Blanco |
| H5 | Error — sensor defectuoso | Pin 6 | `%QX0.2` | 🔵 Azul |

## 3. Diseño Lógico
### 3.1 Tabla de Verdad

La regla física fundamental es: si el líquido toca B3 (sensor superior), obligatoriamente también toca B2 y B1. Las combinaciones que violan esta regla son físicamente imposibles y activan H5 (error).

| # | B3 | B2 | B1 | H1 | H2 | H3 | H4 | H5 | Descripción |
|---|----|----|-----|----|----|----|----|-----|-------------|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | **1** | 0 | Tanque vacío |
| 1 | 0 | 0 | 1 | 0 | **1** | 0 | 0 | 0 | Nivel bajo |
| 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | **1** | ❌ Error |
| 3 | 0 | 1 | 1 | **1** | 0 | 0 | 0 | 0 | Nivel correcto |
| 4 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | **1** | ❌ Error |
| 5 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | **1** | ❌ Error |
| 6 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | **1** | ❌ Error |
| 7 | 1 | 1 | 1 | 0 | 0 | **1** | 0 | 0 | Nivel alto |


**H4 — Tanque vacío** (fila 0):
```
H4 = NOT(B3) · NOT(B2) · NOT(B1)
```

**H2 — Nivel bajo** (fila 1):
```
H2 = NOT(B3) · NOT(B2) · B1
```

**H1 — Nivel correcto** (fila 3):
```
H1 = NOT(B3) · B2 · B1
```

**H3 — Nivel alto** (fila 7):
```
H3 = B3 · B2 · B1
```

**H5 — Error sensor** (filas 2, 4, 5, 6):
```
H5 = B2 · NOT(B1) + B3 · NOT(B2)
```

***
## 4. Diagrama Ladder

El Ladder fue programado en **CODESYS V3.5** (simulación) y **OpenPLC Editor** (hardware real con Arduino Uno).

### Rung 1 — H4 (Tanque Vacío)
<img width="727" height="156" alt="image" src="https://github.com/user-attachments/assets/f1c49d39-205b-46f6-9fd1-dfdc63cf7c61" />

Los 3 sensores apagados = tanque vacío. Contactos NC en serie.

### Rung 2 — H2 (Nivel Bajo)
<img width="693" height="150" alt="image" src="https://github.com/user-attachments/assets/883771bc-1127-41ff-8b73-4baaa38b5d84" />

Solo el sensor del fondo activo = hay poco líquido.

### Rung 3 — H1 (Nivel Correcto)
<img width="658" height="156" alt="image" src="https://github.com/user-attachments/assets/723b4cbd-b77f-48c2-b6a0-84bd1449bb91" />

B1 y B2 activos, B3 apagado = nivel normal de operación.

### Rung 4 — H3 (Nivel Alto)
<img width="672" height="151" alt="image" src="https://github.com/user-attachments/assets/4a24d964-c2e2-4693-a463-93dd4a42fd95" />

Los 3 sensores activos = desbordamiento inminente.

### Rung 5 — H5 (Error Sensor)
<img width="640" height="351" alt="image" src="https://github.com/user-attachments/assets/7bffe403-cd57-481d-b4bf-6d4a656e95ca" />

Tres ramas en paralelo (OR) detectan las 3 combinaciones físicamente imposibles.

***
## 6. Implementación en Software

### 6.1 Simulación — CODESYS V3.5

**Herramienta:** CODESYS Control Win V3 x64 (PLC virtual en PC)

**Pasos realizados:**
1. Creación del proyecto `TanqueQuimico` con programa `PLC_PRG` en Ladder Diagram (LD)
2. Declaración de variables B1, B2, B3 (entradas BOOL) y H1–H5 (salidas BOOL)
3. Programación de los 5 rungs de lógica combinacional
4. Creación de HMI con switches tipo Toggle para B1/B2/B3 y lámparas de colores para H1–H5
5. Validación de las 8 combinaciones posibles en modo simulación

**Configuración HMI:**

| Elemento | Variable | Tipo | Color encendido |
|----------|----------|------|-----------------|
| Switch B1 | `PLC_PRG.B1` | Toggle (Interruptor de palanca) | — |
| Switch B2 | `PLC_PRG.B2` | Toggle (Interruptor de palanca) | — |
| Switch B3 | `PLC_PRG.B3` | Toggle (Interruptor de palanca) | — |
| Lámpara H1 | `.H1` | Lámpara | Green |
| Lámpara H2 | `.H2` | Lámpara | Yellow |
| Lámpara H3 | `.H3` | Lámpara | Red |
| Lámpara H4 | `.H4` | Lámpara | White |
| Lámpara H5 | `.H5` | Lámpara | Blue |

<img width="655" height="353" alt="image" src="https://github.com/user-attachments/assets/2760a9dd-2664-4d3e-9693-6672e0ef903a" />

### 6.2 Hardware Real — OpenPLC Editor + Arduino Uno

**Herramienta:** OpenPLC Editor v4 con Arduino Uno (ATmega328P)

**Pasos realizados:**
1. Creación del proyecto en OpenPLC Editor con lenguaje Ladder Diagram
2. Declaración de variables con dirección de pin (`AT %IX0.0`, `AT %QX0.3`, etc.)
3. Redibujado de los 5 rungs idénticos a CODESYS
4. Configuración del dispositivo: `Arduino Uno`, puerto `COM 12`
5. Transferencia del programa (`Transfer to PLC` → `Done uploading!`)
6. Validación física con pulsadores y LEDs en protoboard

**Declaración de variables en OpenPLC:**
```
VAR
    B1  AT %IX0.0 : BOOL;   (* Pin 2  - Sensor fondo *)
    B2  AT %IX0.1 : BOOL;   (* Pin 3  - Sensor medio *)
    B3  AT %IX0.2 : BOOL;   (* Pin 4  - Sensor tope  *)
    H1  AT %QX0.3 : BOOL;   (* Pin 7  - Nivel correcto *)
    H2  AT %QX0.4 : BOOL;   (* Pin 8  - Nivel bajo    *)
    H3  AT %QX0.5 : BOOL;   (* Pin 12 - Nivel alto    *)
    H4  AT %QX0.6 : BOOL;   (* Pin 13 - Vacío         *)
    H5  AT %QX0.2 : BOOL;   (* Pin 6  - Error         *)
END_VAR
```
![IMG_20260409_20330568](https://github.com/user-attachments/assets/151f5151-a751-4534-8dde-dd81168b6620)

## 7. Pruebas y Resultados

Se validaron las 8 combinaciones posibles de sensores tanto en simulación (CODESYS) como en hardware real (Arduino Uno + OpenPLC).

| # | B3 | B2 | B1 | Salida esperada | Resultado CODESYS | Resultado Hardware |
|---|----|----|-----|-----------------|-------------------|-------------------|
| 1 | 0 | 0 | 0 | H4 ⚪ Vacío | ✅ | ✅ |
| 2 | 0 | 0 | 1 | H2 🟡 Bajo | ✅ | ✅ |
| 3 | 0 | 1 | 1 | H1 🟢 Correcto | ✅ | ✅ |
| 4 | 1 | 1 | 1 | H3 🔴 Alto | ✅ | ✅ |
| 5 | 0 | 1 | 0 | H5 🔵 Error | ✅ | ✅ |
| 6 | 1 | 0 | 0 | H5 🔵 Error | ✅ | ✅ |
| 7 | 1 | 0 | 1 | H5 🔵 Error | ✅ | ✅ |
| 8 | 1 | 1 | 0 | H5 🔵 Error | ✅ | ✅ |

**Resultado:** 8/8 combinaciones funcionaron correctamente en ambas plataformas.

***

## 8. Herramientas Utilizadas

| Herramienta | Versión | Uso |
|-------------|---------|-----|
| CODESYS | V3.5 | Simulación y HMI |
| OpenPLC Editor | v4 | Programación para Arduino |
| Arduino IDE | 1.8.7 | Carga del runtime al Arduino |
| Arduino Uno | ATmega328P | Hardware PLC físico |
| Perplexity | 2026 | Herramienta de apoyo y orientacion |

***

## 9. Conclusiones

- La lógica combinacional permite implementar un sistema completo de monitoreo de nivel con solo 3 entradas y 5 salidas.
- La detección de errores de sensor (H5) es posible mediante la identificación de combinaciones físicamente imposibles.
- CODESYS permite validar el comportamiento lógico antes de implementar en hardware real.
- OpenPLC convierte el Arduino Uno en un PLC funcional, ejecutando el Ladder de forma autónoma.
- Las 8 combinaciones del sistema funcionaron correctamente tanto en simulación como en hardware real.

***

