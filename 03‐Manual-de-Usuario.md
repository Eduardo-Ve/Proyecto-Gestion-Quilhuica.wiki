<div align="center">
    <img src="https://github.com/user-attachments/assets/f5b05539-69e9-49d1-af35-d4ccb1719682"
         alt="Portada Manual Gestión Quilhuica" 
         width="650">
</div>

---

> [!IMPORTANT]
> **El manual de usuario completo se encuentra adjuntado en formato PDF en esta página.**
> Esta sección es solo una visión general y representa solo una parte del contenido.
>
>  **[Descargar Manual de Usuario.pdf](https://github.com/user-attachments/files/23633979/Manual.de.Usuario.pdf)**

# Índice de Contenidos

1. [Introducción y Requisitos](#1-introducción-y-requisitos)
2. [Acceso y Navegación](#2-acceso-y-navegación)
3. [Gestión de Productos](#3-gestión-de-productos)
4. [Gestión de Casetas](#4-gestión-de-casetas)
5. [Operaciones: Aplicaciones y Movimientos](#5-operaciones-aplicaciones-y-movimientos)
6. [Auditoría y Reportes](#6-auditoría-y-reportes)
7. [Gestión de Personal](#7-gestión-de-personal-solo-admin)
8. [Solución de Problemas y FAQ](#8-solución-de-problemas-y-faq)

---

## 1. Introducción y Requisitos

**Gestión Quilhuica** es un sistema web orientado a facilitar el control, administración y trazabilidad de los productos y movimientos dentro del inventario de la organización. Su objetivo es centralizar la información operativa y optimizar los flujos de trabajo.

### Requisitos del Sistema
Para asegurar el funcionamiento óptimo, el sistema requiere:
* **Internet:** Velocidad mínima de 3 mb/s (3G o superior).
* **Navegadores:** Chrome, Edge, Brave, Opera.
* **Dispositivos:** Compatible con Computadores y Dispositivos Móviles (Diseño Responsivo).

---

## 2. Acceso y Navegación

### Entrada al Sistema 
1.  Ingrese a la dirección web proporcionada.
2.  Introduzca su **Usuario o Correo** y **Contraseña**.
3.  (Opcional) Marque la casilla "Recordarme" para mantener la sesión activa por 30 días.
4.  Haga clic en **Iniciar Sesión**.

<div align="center">
  <img src="https://github.com/user-attachments/assets/40991734-0a8a-4b6d-b4fa-a0b9571da26d" 
       width="700" 
       alt="Pantalla de Inicio de Sesión">
  <br>
  <sub>Figura 1. Pantalla de acceso al sistema</sub>
</div>
<br>

### Panel de Inventario (Dashboard) 
Al ingresar, verá el panel de métricas. Si es **Administrador**, verá todas las casetas; si es encargado, solo las asignadas.
* **Métricas:** Stock total, alertas, aplicaciones recientes.
* **Gráficos:** Stock por producto, aplicaciones últimos 30 días, etc.

<div align="center">
  <a href="https://github.com/user-attachments/assets/81107363-b2eb-4a58-9296-4f7ea9f7773d">
    <img src="https://github.com/user-attachments/assets/81107363-b2eb-4a58-9296-4f7ea9f7773d" 
         width="700" 
         alt="Vista del Dashboard">
  </a>
  <br>
  <sub>Figura 2. Vista del Dashboard</sub>
</div>
<br>

### Barra de Navegación 
* **Inicio:** Volver al dashboard.
* **Productos:** Ver inventario de casetas asignadas.
* **Casetas:** Información de casetas.
* **Auditoría y reportes:** Desplegable con acceso a Aplicaciones, Movimientos, Auditoría, Personal y Alertas.

---

## 3. Gestión de Productos

En esta sección se administran los insumos para las aplicaciones.

<div align="center">
  <a href="https://github.com/user-attachments/assets/f3a4e076-2bf8-4054-8b33-c24c2fd0af57">
    <img src="https://github.com/user-attachments/assets/f3a4e076-2bf8-4054-8b33-c24c2fd0af57" 
         width="700" 
         alt="Listado de Productos">
  </a>
  <br>
  <sub>Figura 3. Vista del inventario de productos</sub>
</div>
<br>

### Acciones Principales:
* **Crear Producto:** Clic en `[+ Nuevo Producto]`. Complete el formulario (Nombre, Categoría, Presentación, Stock Inicial, Vencimiento) y pulse **Guardar**.
* **Editar:** Clic en el botón `[Editar]` (verde) junto al producto.
* **Eliminar:** Clic en `[Eliminar]` (rojo). 
    >  **Nota:** Eliminar un producto no borra sus registros históricos de aplicaciones/movimientos, solo impide usarlo en el futuro.
* **Añadir Stock:** Clic en `[Añadir Stock]`, seleccione el producto e ingrese la cantidad que llegó a Bodega Principal.

---

## 4. Gestión de Casetas

Permite administrar los lugares físicos (Casetas) y sus subdivisiones (Equipos y Sectores).

<div align="center">
  <a href="https://github.com/user-attachments/assets/3fe2045d-c704-492c-89f8-31d6ce53c149">
    <img src="https://github.com/user-attachments/assets/3fe2045d-c704-492c-89f8-31d6ce53c149" 
         width="700" 
         alt="Gestión de Casetas">
  </a>
  <br>
  <sub>Figura 4. Administración de casetas y sectores</sub>
</div>
<br>

### Crear Nueva Caseta 
1.  Clic en `[+ Nueva Caseta]`.
2.  Ingrese Nombre y Descripción.
3.  **Configuración de Equipos:** Defina la cantidad de Equipos y Sectores por equipo.
4.  Pulse `[+ Agregar Equipos]` para generar la estructura automática. Puede ajustar manualmente si es necesario.
5.  Clic en **Guardar Caseta**.

### Desactivar Caseta 
Clic en `[Desactivar]`. 
>  **ADVERTENCIA:** Las casetas **NO se pueden reactivar**. Si desactiva una por error, tendrá que crear una nueva. Los datos históricos no se pierden, pero la caseta deja de estar operativa.

---

## 5. Operaciones: Aplicaciones y Movimientos

### Aplicación de Productos
*Ruta: Auditoría y reportes > Aplicación de Productos*

Esta función descuenta stock del inventario para usarlo en campo.
1.  **Datos:** Seleccione la **Caseta**, el **Equipo** y el **Sector**.
2.  **Productos:** Seleccione el producto y la cantidad a aplicar (no puede exceder el stock disponible). Use `[Añadir otro producto]` si aplicará varios insumos a la vez.
3.  **Confirmación:** Revise el resumen (Stock disponible vs. Stock resultante) y pulse **Confirmar y Guardar**.

<div align="center">
  <a href="https://github.com/user-attachments/assets/a079e5be-d994-45d8-9c63-b20b68e91229">
    <img src="https://github.com/user-attachments/assets/a079e5be-d994-45d8-9c63-b20b68e91229" 
         width="700" 
         alt="Aplicación de Productos">
  </a>
  <br>
  <sub>Figura 5. Administración de Aplicaciones de Productos por caseta y sectores</sub>
</div>
<br>

### Movimiento de Productos (Traslados)
*Ruta: Auditoría y reportes > Movimiento de productos*
*(Solo Administrador o Supervisor)*

1.  Seleccione **Caseta de Origen** (o Bodega Principal) y **Caseta de Destino**.
2.  Añada una descripción del traslado.
3.  Seleccione los productos y cantidades a mover.
4.  Clic en **Guardar**.

---

## 6. Auditoría y Reportes

*Ruta: Auditoría y reportes > Auditoría*

Genere documentación clave filtrando por **Fecha, Usuario, Caseta y Tipo de Reporte**.

<div align="center">
  <a href="https://github.com/user-attachments/assets/cf19d8f9-cee5-425d-a452-a40edac3ecd5">
    <img src="https://github.com/user-attachments/assets/cf19d8f9-cee5-425d-a452-a40edac3ecd5" 
         width="700" 
         alt="Gestión de Auditoría">
  </a>
  <br>
  <sub>Figura 6. Administración de Auditoría y Reportes</sub>
</div>
<br>

### Tipos de Reporte:
1.  **Movimientos:** Entradas, traslados y salidas. Muestra Origen/Destino.
2.  **Aplicaciones:** Registro de qué se aplicó, dónde (Sector) y quién lo hizo.
3.  **Inventario:** Stock actual en todas las bodegas y casetas.

**Descarga:** Los reportes se pueden exportar en **CSV, XLSX (Excel) o PDF**.

---

## 7. Gestión de Personal (Solo Admin)

*Ruta: Auditoría y reportes > Nuevo Personal*

Permite registrar nuevos usuarios en el sistema.
1.  Ingrese **Nombre/Alias**, **Correo válido**, **Teléfono**.
2.  Seleccione el **Rol** (Administrador, Supervisor, Encargado, etc.).
3.  Si no es Admin, asigne las **Casetas** correspondientes.
4.  Al guardar, el usuario recibirá un correo de bienvenida con una contraseña temporal.

---

## 8. Solución de Problemas y FAQ

### ¿Olvidaste tu contraseña?
1.  En el Login, clic en **"¿Olvidaste tu contraseña?"**.
2.  Ingrese su correo registrado.
3.  Recibirá un email de `quilhuica.dontreply` con un enlace válido por 24 horas.
4.  Cree su nueva contraseña.

### Reportar un Problema (Bug) 
Si encuentra un fallo, use el botón **"Reportar Problema"** al pie de página.
* Indique el módulo afectado y un título descriptivo.
* Describa los pasos para reproducir el error (ej: "Hice clic en Guardar y no pasó nada").
* Seleccione la prioridad.