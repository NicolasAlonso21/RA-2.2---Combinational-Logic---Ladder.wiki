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
| H4 | Tanque vacío | Pin 13 | `%QX0.6` | 🔵 Azul |
| H5 | Error — sensor defectuoso | Pin 6 | `%QX0.2` | 🟠 Naranja |
