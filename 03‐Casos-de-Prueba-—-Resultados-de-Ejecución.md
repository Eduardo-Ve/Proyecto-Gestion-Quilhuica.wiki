
## Contexto
Resultados obtenidos tras la ejecución de los casos de prueba funcionales de los diferentes módulo, de forma automatizada o manual según corresponda.
Todas las evidencias serán documentadas en el Trello, Módulos testeados.
Toda referencia

---

## Registro de Resultados


### Application 

| ID | Resultado Obtenido | Estado (Cumple / No cumple) | Evidencia (captura/log) | Incidencia vinculada |
|----|--------------------|-----------------------------|--------------------------|----------------------|
| TC-APP-01 | Aplicación creada correctamente y stock afectado (–2 paquetes) |  Cumple | Log de test (`ApplicationTests.test_01_crear_aplicacion_producto`) | — |
| TC-APP-02 | Sistema impide vincular sector ajeno a caseta | Cumple | Log de test (`ApplicationTests.test_02_validar_sector_vs_caseta`) | — |
| TC-APP-03 | Cancelación exitosa de aplicación pendiente |  Cumple | Log de test (`ApplicationTests.test_03_cancelar_aplicacion`) | — |
| TC-APP-04 | Validación de campos obligatorios correcta |  Cumple | Log de test (`ApplicationTests.test_04_validar_campos_obligatorios`) | — |
| TC-APP-05 | Detección de stock insuficiente | Cumple | Log de test (`ApplicationTests.test_05_stock_insuficiente`) | — |


### Criterios de Aceptación Final Application
- Todos los casos de prueba funcionales cumplen los criterios establecidos en el plan de pruebas.
- No se detectaron incidencias activas en el flujo de aplicación de productos.
- Estado final: **Módulo Application aprobado**

---
### Smoke Test base

| ID | Resultado Obtenido | Estado (Cumple / No cumple) | Evidencia (captura/log) | Incidencia vinculada |
|----|--------------------|-----------------------------|--------------------------|----------------------|
| TC-BASE-01   | Flujo completamente funcional. |  Cumple | Evidencia en Trello | Error de ortografía encontrada y solucionada de forma inmediata |

### Criterios de Aceptación Final Smoke Test base
- Sin trazas de error en consola/servidor.

---

---
