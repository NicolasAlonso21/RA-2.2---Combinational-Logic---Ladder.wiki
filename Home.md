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

```
|---[/B3]---[/B2]---[/B1]---( H4 )---|
```
Los 3 sensores apagados = tanque vacío. Contactos NC en serie.

### Rung 2 — H2 (Nivel Bajo)
```
|---[/B3]---[/B2]---[ B1]---( H2 )---|
```
Solo el sensor del fondo activo = hay poco líquido.

### Rung 3 — H1 (Nivel Correcto)
```
|---[/B3]---[ B2]---[ B1]---( H1 )---|
```
B1 y B2 activos, B3 apagado = nivel normal de operación.

### Rung 4 — H3 (Nivel Alto)
```
|---[ B3]---[ B2]---[ B1]---( H3 )---|
```
Los 3 sensores activos = desbordamiento inminente.

### Rung 5 — H5 (Error Sensor)
```
|---[ B2]---[/B1]-----------( H5 )---|
|---[ B3]---[/B2]-------------------|
|---[ B3]---[/B1]-------------------|
```
Tres ramas en paralelo (OR) detectan las 4 combinaciones físicamente imposibles.

***
