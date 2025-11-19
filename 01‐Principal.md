# Proyecto Gestión Quilhuica

**Sistema Web de Control de Inventario, Aplicación de Productos y Trazabilidad Agrícola.**  
Desarrollado en **Django 4.2 / PostgreSQL**, bajo la metodología **Scrum**, para la empresa **Agrícola Quilhuica**.

---

## Acerca del Proyecto

Gestión Quilhuica es una aplicación web desarrollada en Django que tiene como propósito optimizar la administración de insumos agrícolas y el control de inventarios en diferentes zonas de almacenamiento. La plataforma permite organizar productos como fertilizantes y otros insumos, registrar su movimiento entre casetas, llevar un control de su aplicación en terreno y mantener un inventario actualizado en todo momento. Además, facilita la generación de reportes que apoyan la trazabilidad y la toma de decisiones, contribuyendo a una gestión agrícola más eficiente y confiable.  

---

## Módulos Principales del Sistema

| Módulo | Descripción |
|--------|--------------|
| **Login y Roles** | Acceso autenticado con jerarquías (Administrador, Encargado de Caseta, Supervisor, etc). |
| **Productos** | Registro, edición y seguimiento de insumos (categorías, presentaciones, stock). |
| **Bodegas / Casetas** | Administración jerárquica de casetas, equipos y sectores. |
| **Aplicaciones** | Registro de aplicaciones de productos en campo (con control FEFO). |
| **Notificaciones** | Alertas automáticas por stock bajo o vencimiento próximo (Twilio / WhatsApp). |
| **Reportes** | Exportación a CSV, XLSX y PDF con filtros por usuario, fecha y caseta. |
| **Dashboard** | Visualización general del sistema con métricas y gráficos dinámicos. |

---

## Estado Actual del Proyecto General
Para mas detalle Trello 

| Sprint | Enfoque | Estado |
|--------|----------|--------|
| **Sprint 1** | Diseño del sistema | ✅ Completado |
| **Sprint 2** | Implementación de módulos principales | ✅ Completado |
| **Sprint 3** | Ajustes, testing y validación final | 🔄 En curso |

 **Última actualización:** 2025-11-06  
 **Equipo:** Eduardo Velásquez, Felipe Alvarado, Marco Oviedo  

---

## QA y Entregables

- **Plan de Pruebas**: completado y cargado al Wiki.  
- **Reporte de KPIs y cobertura QA**: en desarrollo.  
- **Evidencias (capturas, logs, reportes PDF)**: disponibles en carpeta compartida o drive.  

---

## Navegación rápida

- [Plan de Pruebas Integral](./02‐Plan-de-Casos-de-Prueba-Integral-—-Gestión-Quilhuica)
- [Resultados de Pruebas y KPIs](https://trello.com/invite/b/6839069c6b5f0afa7f66d23e/ATTIc00fabc5e664aff23746d92e0417956693A99E1B/sprint-3)
- [Manual de Usuario](./Manual-de-Usuario)
- [Arquitectura del Sistema](./Arquitectura-del-Sistema)
- [Instalación y Despliegue](./Instalación-y-Despliegue) / en proceso

---

 **Repositorio principal:**  
© 2025 — Equipo de Desarrollo DUOC UC

