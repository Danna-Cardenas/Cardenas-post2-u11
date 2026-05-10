# Refactorizacion Avanzada U11 — Post 2

## Objetivo
Reducir la complejidad de condicionales usando Strategy y Guard Clauses.

## Metricas comparativas (SonarQube)
| Metrica | Antes | Despues |
|---------|-------|---------|
| CC calcularEnvio | X | X |
| CC aprobarCredito | X | X |
| Quality Gate | Failed/Passed | Passed |

## Evidencias SonarQube
![Dashboard antes](img/sonar-dashboard-antes.png)
![Dashboard despues](img/sonar-dashboard-despues.png)
![Quality Gate](img/sonar-quality-gate.png)

## Reflexion sobre Open/Closed
El uso de Strategy permite agregar nuevos tipos de envio creando una nueva
implementacion de `EstrategiaEnvio` sin modificar `EnvioService`. Esto mantiene
el codigo cerrado a cambios en el servicio central y abierto a extensiones a
traves de nuevas clases, reduciendo el riesgo de regresiones.

## Notas
- Coloca las capturas en `img/` con los nombres indicados.
