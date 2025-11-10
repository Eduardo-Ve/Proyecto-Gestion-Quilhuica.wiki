
**Fecha:** 2025-11-06  
**Alcance:** Cobertura funcional y no funcional del sistema completo (módulos y flujos principales).  
**Entorno recomendado:** Python 3.11, Django 4.2.x, PostgreSQL, Bootstrap 5.x. & requeriments.txt

## Objetivos
- Validar que las funcionalidades cumplan con los **requerimientos del cliente** y buenas prácticas.
- Detectar defectos antes de la entrega final y **medir KPIs de calidad**.
- Asegurar **seguridad, rendimiento y usabilidad** en los flujos críticos.

## Estrategia de Pruebas
- **Pruebas Funcionales:** por módulo y flujo de negocio.
- **Pruebas No Funcionales:** rendimiento, seguridad, compatibilidad, UX.
- **Regresión:** basadas en incidencias reportadas.
- **Datos de Prueba:** productos, categorías, casetas, equipos, sectores, usuarios con roles (Admin, Encargado).

## Métricas y KPIs
**Métricas Scrum (Sprint en curso):**
- **Tasa de éxito de pruebas (%):** casos 'Cumple' / casos ejecutados.
- **Porcentaje realizado:** % medir cuántos artefactos ya están completamente validados.

### Login — Casos de Prueba Funcionales

| ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación |
|---|---|---|---|---|
| TC-LOGIN-01 | Login con credenciales válidas | Navegar a `/login/`<br>Ingresar usuario y contraseña válidos<br>Enviar formulario | Redirige a `dashboard/` mostrando su respectiva vista. | Se accede al panel sin errores y se crea sesión. |
| TC-LOGIN-02 | Login inválido (credenciales incorrectas) | `/login/`<br>Ingresar usuario válido con contraseña incorrecta<br>Enviar | Permanece en login con mensaje de error visible. | No crea sesión; URL protegidas siguen inaccesibles. |
| TC-LOGIN-03 | Acceso a URL protegida sin sesión | Abrir una URL protegida (p.ej. `/product/list/`) sin estar autenticado | Redirige a `/login/` con `next` configurado. | No se muestra contenido sensible. |
| TC-LOGIN-04 | Logout | Click en 'Salir' o `/logout/` | Finaliza sesión y devuelve a login. | No permite acceder a URLs protegidas sin reautenticación. |
| TC-LOGIN-05 | Token Guardar contraseña |Login con credenciales válidas, seleccionar recordarme  | token guardado en cookies del navegador |  token guardado en cookies del navegador |

### Product — Casos de Prueba Funcionales

| ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación |
|---|---|---|---|---|
| TC-PROD-01 | Crear producto | `/product/new/`<br>Completar formulario<br>Guardar | Mensaje de éxito y producto visible en listado con datos correctos. | Validaciones de campos obligatorios; evita duplicados según reglas. |
| TC-PROD-02 | Editar producto existente | `/product/` listado<br>Acceder a 'Editar' producto<br>Modificar y guardar | Actualiza registro y refleja cambios en listado/detalle. | Mantiene integridad de relaciones (presentación, categoría, etc.). |
| TC-PROD-03 | Eliminar producto (con o sin stock asociado) | Abrir detalle<br>Eliminar | Se elimina el producto | Historial/movimientos no quedan huérfanos. |
| TC-PROD-04 | Crear Categoria | Usar el checkbox de 'Crear Categoria' al crear producto | lista desplegable no se renderiza y aparece form para creación de categoria. | Se crea la categoria conjunto el producto |
| TC-PROD-05 | Crear Presentacion | Usar el checkbox de 'Crear Presentacion' al crear producto | lista desplegable no se renderiza y aparece form para creación de presentacion. | Se crea la presentacion conjunto el producto |
### Warehouse — Casos de Prueba Funcionales

ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación
-- | -- | -- | -- | --
TC-WARE-01 | Login como Administrador y creación de caseta | /warehouse/new/ → Completar campos → Guardar | Caseta creada con type='shed' por defecto y registrada correctamente. | Caseta visible en el listado; fechas correctas.
TC-WARE-02 | Asignar equipos y sectores (UX de “Agregar N equipos”) | En formulario de caseta, usar “Agregar N equipos” → Definir sectores por equipo → Guardar | Se crean objetos Equipment y Sector asociados. Numeración consistente. | Se agregan casetas según el número de equipos y sectores definidos.
TC-WARE-03 | Permisos de roles (filtro entre sus casetas) | Login como Encargado de Caseta → Ver listados → Probar filtro | Solo ve o filtra las casetas asignadas a su usuario. | No se muestran casetas de otros usuarios.
TC-WARE-04 | Editar casetas existentes | Login como Administrador → Ver listado → Editar → Guardar cambios | La caseta, sus equipos y sectores se actualizan correctamente. | Cambios reflejados en el listado general.
TC-WARE-05 | Eliminar casetas | Login como Administrador → Ver listado → Eliminar | Se eliminan la caseta y sus equipos y sectores asociados. | Caseta eliminada del sistema.
TC-WARE-06 | Acceso restringido según rol | Login como Encargado de Caseta → Intentar acceder a /warehouse/new/ o /warehouse/delete/ | El sistema bloquea el acceso (HTTP 403 o redirección). | Usuarios sin permisos no pueden crear ni eliminar casetas.
TC-WARE-07 | Traslado de producto entre bodegas | Login como Supervisor → /warehouse/transfer-product/ → Seleccionar producto y cantidad → Guardar | Descuenta stock en bodega principal, aumenta stock en caseta y crea registro en Movement. | Movimiento reflejado correctamente en inventarios y listado de movimientos.

### Application — Casos de Prueba Funcionales

| ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación |
|---|---|---|---|---|
| TC-APP-01 | Crear aplicación de producto | `/application/new/`<br>Seleccionar caseta → equipo/sector válidos<br>Agregar productos y dosis<br>Guardar | Aplicación creada; detalle asociado (ApplicationDetail). | Stock afectado según reglas si corresponde. |
| TC-APP-02 | Validación sector vs caseta | Tratar de seleccionar un Sector al cual no pertenece el equipo<br>Guardar | el formulario no lo permite | No se crea registro. |
| TC-APP-03 | Cancelar Aplicacion | Crear aplicación e ir hacia la confirmación<br>Cancelar | No se registra la aplicación, no se elimina stock y no se crea registro en los reportes | Aplicación no creada, redirige a aplicación |
| TC-APP-04 | Validar campos obligatorios |Dejar sin seleccionar producto, caseta o sector<br>Guardar| Mensajes de error en los campos requeridos | El sistema impide continuar hasta completar datos obligatorios |
| TC-APP-05 | Reglas de stock insuficiente | Seleccionar producto con stock menor a dosis requerida<br>Guardar| Mensajes de error en los campos requeridos Error: "Stock insuficiente en bodega" | El sistema impide continuar|

### Notification — Casos de Prueba Funcionales

| ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación |
|---|---|---|---|---|
| **TC-NOTIF-01** | Notificación de stock bajo | Configurar umbral `LOW_STOCK_THRESHOLD`.<br>Reducir stock por debajo del límite.<br>Ejecutar función `create_notifications()`. | Se crea una instancia de `Notification` tipo `'low_stock'` asociada al producto afectado y al usuario administrador. | La notificación se visualiza en el panel y puede marcarse como leída o posponerse. |
| **TC-NOTIF-02** | Notificación por vencimiento próximo | Crear productos con `expire_at` dentro del rango `EXPIRING_DAYS`.<br>Ejecutar `create_notifications()`. | Se generan notificaciones tipo `'expiring'` con la fecha de vencimiento correspondiente. | Las alertas aparecen correctamente en la interfaz y pueden marcarse como leídas. |
| **TC-NOTIF-03** | Marcar notificaciones como leídas | Crear una `Notification` de prueba.<br>Enviar `POST` al endpoint `/notification/mark_read/`. | El campo `read` cambia a `True` y se registra `read_at` con la fecha/hora actual. | El usuario puede marcar una notificación como leída y esta desaparece de la vista de pendientes. |
| **TC-NOTIF-04** | Listar notificaciones del usuario | Crear una notificación de tipo `'expiring'`.<br>Acceder a la vista `/notification/list/`. | La vista renderiza las notificaciones correspondientes al usuario autenticado. | Se muestra el mensaje en la UI (tabla o card) con estado correcto. |
| **TC-NOTIF-05** | Prevención de notificaciones duplicadas | Crear una `Notification` existente (no leída).<br>Ejecutar `create_notifications()`. | No se genera una segunda notificación del mismo tipo y producto. | Se mantiene solo una notificación activa por combinación `(user, product, notif_type)`. |
| **TC-NOTIF-06** | Endpoint `/check/` devuelve JSON correcto | Ejecutar `create_notifications()`.<br>Realizar `GET` a `/notification/check/`. | El endpoint retorna JSON con claves `low_stock` y `expiring` y sus respectivos mensajes. | El cliente JavaScript puede interpretar y mostrar las alertas en tiempo real. |
| **TC-NOTIF-07** | Ejecución manual de alerta de stock bajo (modo debug) | Abrir consola Django: `python manage.py shell`.<br>Ejecutar:<br>`from notification.utils import send_low_stock_alert_debug`<br>`send_low_stock_alert_debug(threshold=100)`.<br>Verificar salida por consola o logs. | Se imprimen mensajes en consola indicando:<br>– Productos con stock bajo.<br>– Casetas afectadas.<br>– Simulación o envío real de correo y WhatsApp.<br>Sin errores ni duplicaciones. | El sistema ejecuta la alerta manualmente (forzada) sin requerir el scheduler ni condiciones reales. Se usa en entorno `DEBUG=True`. |


### Reports — Casos de Prueba Funcionales

| ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación |
|---|---|---|---|---|
| TC-REP-01 | Descargar reportes | `/reports/`<br>Dejar Filtros vacios | Exporta CSV, XLSX y PDF sin error  | Fechas correctas; encoding UTF-8; separador esperado, Reporte almacenado |
| TC-REP-02 | Manejo de parámetros | Invocar export con `user=` y `warehouse=` ademas de `Fechas` con valores de la lista desplegable | Genera la lista con los datos filtrados | No aparece `ValueError: Field  |
| TC-REP-03 | Fechas Invalidas | Seleccionar fechas dentro de rangos que no haya datos<br>Filtrar | Muestra que no hay datos disponibles | No renderiza datos ni muestra errores de campos

### Dashboard — Casos de Prueba Funcionales

| ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación |
|---|---|---|---|---|
| TC-DASH-01 | Render del panel con filtros (admin vs encargado) | Login admin → abrir dashboard<br>Login encargado → abrir dashboard | Admin ve Bodega Principal y filtros globales; encargado ve solo su caseta. | Consultas y gráficos cargan sin errores JS. |
| TC-DASH-02 | Responsividad y estilos | Reducir viewport<br>Comprobar tablas y tarjetas | No hay desbordes; estilos aplican (Bootstrap/estilos custom). | Sin solapamientos; tooltips si corresponde. |
### Base — Casos de Prueba Funcionales

| ID | Caso | Pasos | Resultado Esperado (automático) | Criterio de Aceptación |
|---|---|---|---|---|
| TC-BASE-01 | Smoke Test base | Abrir vista principal del módulo base<br>Recorrer opciones del menú<br>Volver al home | Sin errores 5xx/4xx; navegación fluida. | Sin trazas de error en consola/servidor. |

## Pruebas No Funcionales

### Rendimiento y Carga
- **NF-PERF-01**: Tiempo de respuesta de vistas críticas (`/login/`, `/product/list/`, `/dashboard/`) < 800 ms (promedio).
- **NF-PERF-02**: Exportaciones a CSV registros en < 5 s;

### Seguridad
- **NF-SEC-01**: Rutas protegidas requieren autenticación (middleware).
- **NF-SEC-02**: Autorización por rol (Admin, Encargado de Caseta): acceso y visibilidad correctos.
- **NF-SEC-03**: CSRF habilitado en formularios; cabeceras seguras (X-Frame-Options, etc.).
- **NF-SEC-04**: Validación de entradas (server-side) evita inyección SQL/XSS.

### Usabilidad (UX)
- **NF-UX-01**: Formularios claros, validaciones inline, mensajes de confirmación.
- **NF-UX-02**: Flujos críticos ≤ 3–4 clics promedio.
- **NF-UX-03**: Responsive correcto (móvil/tablet/escritorio).

### Compatibilidad
- **NF-COMP-01**: Chrome, Edge y Firefox en resoluciones 1366×768, 1920×1080.
- **NF-COMP-02**: Soporte de idioma/español; formatos de fecha `YYYY-MM-DD`.

### Confiabilidad y Mantenibilidad
- **NF-REL-01**: Manejo de errores controlado; páginas 404/500 personalizadas.
- **NF-MAINT-01**: Logs con contexto; sin stacktraces crudos al usuario.

## Pruebas de Regresión (Incidencias Conocidas)

- **REG-01**: Export CSV con `user=` y `warehouse=` vacíos no debe lanzar `ValueError` por `None`.
- **REG-02**: Reporte 'aplicaciones' no debe acceder a `equipo_num` si no existe en `Equipment`.
- **REG-03**: Template `application_form_optimized.html` debe existir o la vista debe apuntar al template correcto (evitar `TemplateDoesNotExist`).
- **REG-04**: Reemplazo de WeasyPrint por librería actual debe compilar PDFs sin errores de dependencias.
- **REG-05**: Filtro Encargado de Caseta muestra solo casetas asignadas y permite filtrar entre ellas.

## Apéndice: Endpoints detectados (heurístico) 

comentario Eduardo: Esto encontre y hay que revisar a si lo hice bien o no

| Archivo | Endpoint |
|---|---|
| /mnt/data/gestion_extracted/dashboard/urls.py | `dashboard/activity-feed/` |
| /mnt/data/gestion_extracted/dashboard/urls.py | `test-error/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `admin/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `login/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `register/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `products/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `warehouse/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `base_desing/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `application/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `notification/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `reports/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `cambiar-contrasena-inicial/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `reset_password/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `reset_password_sent/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `reset/<uidb64>/<token>/` |
| /mnt/data/gestion_extracted/gestion/urls.py | `reset_password_complete/` |
| /mnt/data/gestion_extracted/login/urls.py | `logout/` |
| /mnt/data/gestion_extracted/notification/urls.py | `check/` |
| /mnt/data/gestion_extracted/notification/urls.py | `mark-read/` |
| /mnt/data/gestion_extracted/product/urls.py | `new/` |
| /mnt/data/gestion_extracted/product/urls.py | `<int:pk>/edit/` |
| /mnt/data/gestion_extracted/product/urls.py | `<int:pk>/delete/` |
| /mnt/data/gestion_extracted/product/urls.py | `add_stock/` |
| /mnt/data/gestion_extracted/reports/urls.py | `export/` |
| /mnt/data/gestion_extracted/warehouse/urls.py | `new/` |
| /mnt/data/gestion_extracted/warehouse/urls.py | `edit/<int:pk>/` |
| /mnt/data/gestion_extracted/warehouse/urls.py | `delete/<int:pk>/` |
| /mnt/data/gestion_extracted/warehouse/urls.py | `transfer-product/` |
| /mnt/data/gestion_extracted/warehouse/urls.py | `inventario/` |
| /mnt/data/gestion_extracted/warehouse/urls.py | `inventario/` |
| /mnt/data/gestion_extracted/warehouse/urls.py | `ajax/products/<int:warehouse_id>/` |
| /mnt/data/gestion_extracted/application/urls.py | `new/` |
| /mnt/data/gestion_extracted/application/urls.py | `confirm/` |
| /mnt/data/gestion_extracted/application/urls.py | `cancel/` |
| /mnt/data/gestion_extracted/application/urls.py | `api/products/` |
| /mnt/data/gestion_extracted/application/urls.py | `ajax/sectores_by_caseta/` |
| /mnt/data/gestion_extracted/base/urls.py | `base/` |

## Registro de Resultados

Use la siguiente tabla para consolidar la ejecución:

| ID | Resultado Obtenido | Estado (Cumple / No cumple) | Evidencia (captura/log) | Incidencia vinculada |
|----|--------------------|-----------------------------|--------------------------|----------------------|
|    |                    |                             |                          |                      |

## Criterios de Aceptación Final
- 0 defectos bloqueantes abiertos.
- ≤ 3 defectos menores abiertos con plan de corrección.
- ≥ 95% de casos ejecutados y ≥ 90% de éxito.
- Cobertura de regresión en incidencias conocidas.

---
© Plan de Pruebas — Gestión Quilhuica