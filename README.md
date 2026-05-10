# Refactorizacion Avanzada U11 — Post 1

## Objetivo
Eliminar code smells tipo Bloater aplicando Extract Method, Extract Class y Value Objects.

## Metricas iniciales (SonarQube)
| Metrica | Valor |
|---------|-------|
| CC procesarPedido | X |
| Code Smells | X |
| TDR | X |

## Metricas despues de refactorizar
| Metrica | Antes | Despues |
|---------|-------|---------|
| CC procesarPedido | X | X |
| Code Smells | X | X |
| TDR | X | X |

## Resultado esperado
- CC de `procesarPedido` entre 1 y 2.
- Reduccion notable de Code Smells respecto al analisis inicial.

## Tecnicas aplicadas
- Value Object: `DatosCliente` y `Direccion` para eliminar Primitive Obsession.
- Extract Method: separar validacion, calculo, descuento y persistencia.
- Extract Class: `NotificacionService` para sacar la responsabilidad de notificar.

## Evidencias SonarQube
![Dashboard antes](img/sonar-dashboard-antes.png)
![Dashboard despues](img/sonar-dashboard-despues.png)

## Notas
- Coloca las capturas en `img/` con los nombres indicados.
