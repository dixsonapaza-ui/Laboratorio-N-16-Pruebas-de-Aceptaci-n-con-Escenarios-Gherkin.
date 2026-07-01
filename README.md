# Laboratorio N° 16: Pruebas de Aceptación con Escenarios Gherkin

Este repositorio contiene los entregables formales y resultados obtenidos durante la ejecución de las **Pruebas de Aceptación del Usuario (UAT)** para el sistema **MiniShop**, aplicando la metodología de escenarios en lenguaje natural **Gherkin (Given-When-Then)**.

---

## 👥 Información General
* **Institución:** TECSUP - Departamento de Informática
* **Curso:** Construcción y Pruebas de Software (C37305)
* **Alumno:** Apaza Quilla Dixson Yonay
* **Grupo:** 5C24-C
* **Ciclo:** IV Ciclo
* **Docente:** Edwin Carlos
* **Fecha:** 28 de junio de 2026

---

## 🎯 Capacidad Terminal y Objetivos
* **Capacidad Terminal:** Aplica pruebas de aceptación en la entrega final de un producto de software.
* **Objetivos del Laboratorio:**
  1. Identificar e interpretar las historias de usuario prioritarias del backend de la aplicación.
  2. Diseñar criterios de aceptación rigurosos y traducirlos a escenarios Gherkin.
  3. Ejecutar pruebas manuales y registrar evidencias (HTTP requests/responses y capturas).
  4. Detectar fallos, documentar defectos en una tabla formal y emitir una decisión como Product Owner (PO).

---

## 📁 Estructura de Entregables
El repositorio está organizado de la siguiente manera:
```text
.
├── Laboratorio_16_Pruebas_Aceptacion_Gherkin_Dixson_Apaza.docx   # Documento Word oficial del laboratorio
└── docs/
    └── acceptance-tests/
        ├── acceptance-scenarios.feature                           # Especificación Gherkin de escenarios
        ├── acceptance-test-report.md                              # Reporte técnico en formato Markdown
        └── evidencias/                                            # Evidencias de ejecución (TXT e PNG)
            ├── evidencia-01-app-running.txt
            ├── evidencia_img_01.png
            └── ... (resto de evidencias por escenario)
```

---

## 📋 Resumen de Resultados
Se consolidaron los resultados de la ejecución manual de pruebas de aceptación:

| Historia | Total Escenarios | Aprobados | Fallidos | Parciales |
| :--- | :---: | :---: | :---: | :---: |
| **HU-01: Listar productos** | 2 | 2 | 0 | 0 |
| **HU-02: Consultar producto** | 1 | 1 | 0 | 0 |
| **HU-03: Crear pedido** | 1 | 0 | 1 | 0 |
| **HU-04: Manejo de errores** | 1 | 0 | 0 | 1 |
| **HU-05: Registrar producto** | 3 | 2 | 1 | 0 |
| **TOTAL** | **8** | **5** | **2** | **1** |

---

## 🐛 Registro de Defectos (Bugs)

| ID Defecto | Escenario | Descripción del Problema | Severidad | Acción Recomendada |
| :---: | :---: | :--- | :---: | :--- |
| **DEF-01** | CA-04-01 | El backend responde con `HTTP 500` en lugar de `HTTP 404` al buscar un producto inexistente. | Media | Reemplazar excepción genérica por excepción personalizada anotada con `@ResponseStatus(HttpStatus.NOT_FOUND)`. |
| **DEF-02** | CA-05-02 | Permite registrar productos con nombre vacío (`HTTP 201 Created`), violando la integridad de datos. | Alta | Agregar validaciones `@NotBlank` en la entidad y `@Valid` en el controlador. |

---

## 🏛️ Decisión Formal del Product Owner
El Product Owner ha determinado lo siguiente respecto al incremento de software actual:

* **Estado de la Entrega:** ❌ **Rechazado**
* **Justificación:** La entrega es rechazada principalmente debido a:
  1. **HU-03 (Crear Pedido):** Se encuentra totalmente **No Implementada** (el endpoint `/api/orders` devuelve 404 por no existir controlador).
  2. **DEF-02 (Registro de productos vacíos):** Defecto de severidad **Alta** que permite corromper el catálogo guardando nombres nulos o vacíos.
* **Acciones Futuras:** Planificar un sprint de estabilización y completitud para implementar la funcionalidad faltante de pedidos y aplicar validaciones robustas antes del paso a producción.
