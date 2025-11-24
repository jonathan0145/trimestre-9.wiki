# Wiki del Proyecto 'inmotech'

## Índice
- [Introducción](#introducción)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Backend](#backend)
- [Frontend](#frontend)
- [Modelos y Normas de Calidad](#modelos-y-normas-de-calidad)
- [Herramientas Utilizadas](#herramientas-utilizadas)
- [Checklist de Calidad](#checklist-de-calidad)
- [Reportes y Análisis](#reportes-y-análisis)
- [Recursos y Documentación](#recursos-y-documentación)
- [Plantilla Integral de Implantación](#plantilla-integral-de-implantación)
  - [1. Introducción](#1-introducción)
  - [2. Análisis de Condiciones del Sistema](#2-análisis-de-condiciones-del-sistema-fase-1--módulo-2)
  - [3. Estrategia de Implantación](#3-estrategia-de-implantación-fase-2--módulo-3)
  - [4. Cronograma y Hitos](#4-cronograma-y-hitos-fase-2--módulo-3)
  - [5. Asignación de Recursos](#5-asignación-de-recursos-fase-2)
  - [6. Planificación Técnica](#6-planificación-técnica-fase-2--módulo-4)
    - [6.1 Plan de Migración de Datos](#61-plan-de-migración-de-datos-ver-documento)
    - [6.2 Plan de Pruebas y Rollback](#62-plan-de-pruebas-y-rollback-ver-documento)
    - [6.3 Matriz de Riesgos y Planes de Contingencia](#63-matriz-de-riesgos-y-planes-de-contingencia)
  - [7. Ejecución y Monitoreo](#7-ejecución-y-monitoreo-fase-3--módulo-5)
    - [Checklist de Implantación y Validación Final](#checklist-de-implantación-y-validación-final)
  - [8. Soporte Post-Implantación](#8-soporte-post-implantación-fase-4--módulo-6)
  - [9. Integración y Presentación](#9-integración-y-presentación-módulo-7)
  - [Inmotech Móvil](#inmotech-móvil)

---

## Introducción [Diapositiva](https://www.canva.com/design/DAG2EjO9gGM/TMCXZntBM6VVzkRXnW-j0Q/edit?) 
Este proyecto integra un sistema de gestión de propiedades con backend en Node.js y frontend en React, siguiendo buenas prácticas y modelos de calidad reconocidos.

## Estructura del Proyecto
- **backend/**: Servicios, controladores, modelos, rutas y utilidades.
- **frontend/**: Componentes, páginas, servicios y estilos.
- **documentacion/**: Requisitos, arquitectura, roles, casos de uso y API.
- **base-de-datos/**: Recursos para la gestión de datos.

## Backend
- Node.js y Express
- Controladores para entidades principales (usuarios, propiedades, ofertas, etc.)
- Autenticación y autorización
- Pruebas automatizadas (Jest)
- Documentación de API (Swagger)

## Frontend
- React
- Componentes reutilizables
- Páginas para gestión de usuarios, propiedades y ofertas
- Consumo de API REST
- Estilos y diseño responsivo

## Modelos y Normas de Calidad
- **ISO/IEC 25010**: Evaluación de calidad del software
- **Buenas prácticas de desarrollo**: Modularidad, documentación, pruebas

## Herramientas Utilizadas
- **Google Forms**: Checklist de calidad
- **Google Sheets**: Reportes automáticos
- **SonarQube**: Análisis estático de código (opcional)
- **JIRA/TestRail**: Gestión de incidencias y pruebas (opcional)

## Checklist de Calidad
- Preguntas basadas en ISO 25010 para backend y frontend [¿por que ISO 25010?](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/12102025/actividad-1/actividad-1-analisis-modelos-calidad.md)
- Evaluación de funcionalidad, fiabilidad, usabilidad, seguridad, mantenibilidad y portabilidad
- [Ver checklist](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/12102025/actividad-3/checklist-calidad-ISO25010.md)

## Reportes y Análisis
- Resultados del checklist exportados y graficados
- Análisis de resultados y conclusiones
- [Ver análisis](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/12102025/actividad-3/analisis-resultados-ISO25010.md)

## Recursos y Documentación
- [Requisitos del sistema](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/19102025/fase%202/documentacion/01-requisitos-del-sistema.md)
- [Arquitectura técnica](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/19102025/fase%202/documentacion/02-arquitectura-tecnica.md)
- [Roles y permisos](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/19102025/fase%202/documentacion/03-roles-y-permisos.md)
- [Casos de uso](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/19102025/fase%202/documentacion/04-casos-de-uso.md)
- [API documentación](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/19102025/fase%202/documentacion/05-api-documentacion.md)
- [Diagrama flujo proceso pruebas](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/12102025/actividad-2/actividad-2-Documentaci%C3%B3n-con-Herramientas-en-Linea.md)

---

> Para más detalles, consulta los archivos en cada carpeta y la documentación específica de cada módulo.

----------------------------------------------------------------------------------------------------------------------------------------------

# Plantilla Integral de Implantación de Software - Proyecto Inmotech 
[ver documentacion](https://github.com/jonathan0145/trimestre-9/blob/main/Clase/19102025/plantilla-integral-implantacion.md)



## 1. Introducción

- **Objetivo del documento:**  
	Describir el proceso integral de implantación del sistema Inmotech, detallando la arquitectura, los componentes desarrollados y la evidencia de calidad y operación.

- **Proyecto:**  
	Inmotech


- **Alcance del proyecto:**  
		El proyecto Inmotech incluye el desarrollo, despliegue, integración y documentación de los siguientes componentes principales:

		- **Backend:**  
			- API RESTful para gestión de usuarios, propiedades, ofertas, notificaciones, chat y verificación.
			- Servicios de autenticación y autorización.
			- Integración con bases de datos relacionales y servicios externos (Firebase, correo electrónico).
			- Scripts de automatización para roles, permisos y migraciones.
			- Pruebas automatizadas (Jest, Supertest) y reportes de calidad.
			- Configuración de despliegue y migración de datos.

		- **Frontend:**  
			- Aplicación web responsiva para usuarios finales, agentes y administradores.
			- Módulos de autenticación, gestión de propiedades, chat, notificaciones y verificación.
			- Integración con la API backend y servicios de sockets en tiempo real.
			- Pruebas de interfaz y validación de funcionalidades.
			- Configuración de entorno y despliegue.

		- **Documentación:**  
			- Manuales técnicos y de usuario.
			- Reportes de pruebas, ejecución y cierre de defectos.
			- Evidencias de calidad, checklist de implantación y monitoreo.
			- Especificaciones de casos de prueba, arquitectura y cronograma.
			- Guías de instalación, operación y soporte post-implantación.

		- **Infraestructura y DevOps:**  
			- Pipeline de CI/CD para integración y despliegue continuo.
			- Scripts de despliegue automatizado.
			- Monitoreo en tiempo real y dashboard de KPIs.
			- Reportes de análisis estático de código y aseguramiento de la calidad.

- **Equipo responsable:**  
	- **Jonathan Ivan Rendon Bermeo**
	- **Nadia Fernanda Masmela**
	- **Anderson Stiff Mora**

> **Consulta la arquitectura técnica del sistema en el siguiente documento:**
> [Documento de Arquitectura del Sistema (DAS)](./Arquitectura%20tecnica%20del%20sistema/documento-arquitectura-sistema.md)

## 2. Análisis de Condiciones del Sistema (Fase 1 / Módulo 2)

> **Consulta y completa el inventario detallado en el siguiente archivo:**
> [Plantilla 1: Inventario de Condiciones del Software](./fase%201/plantilla-inventario-condiciones-software.md)

### 2.1 Inventario de Hardware
- Servidores (CPU, RAM, almacenamiento)
- Estaciones de trabajo
- Periféricos (impresoras, escáneres)

### 2.2 Auditoría de Software
- Sistemas operativos (versiones y ediciones)
- Aplicaciones existentes (conflictos/integraciones)
- Bases de datos

### 2.3 Evaluación de Infraestructura de Red
- Ancho de banda, latencia, estabilidad
- Acceso remoto (VPN)

### 2.4 Análisis de Seguridad
- Firewalls, antivirus, permisos de usuario
- Cumplimiento normativo (LOPD, ISO 27001)

## 3. Estrategia de Implantación (Fase 2 / Módulo 3)
- Piloto: implementación en área pequeña ([ver documento](./fase%202/modulo%203%20estrategia%20de%20implantacion/Piloto%20implementaci%C3%B3n%20en%20%C3%A1rea%20peque%C3%B1a.md))
- Por fases: despliegue modular ([ver documento](./fase%202/modulo%203%20estrategia%20de%20implantacion/por%20fases%20despliegue%20modular.md))
- Big Bang: despliegue total ([ver documento](./fase%202/modulo%203%20estrategia%20de%20implantacion/big%20bang%20despliegue%20total.md))
- Matriz de decisión y justificación ([ver documento](./fase%202/modulo%203%20estrategia%20de%20implantacion/matriz%20de%20decision%20y%20justificacion.md))


## 4. Cronograma y Hitos (Fase 2 / Módulo 3)

> **Consulta y completa el cronograma detallado en la siguiente plantilla:**
> [Plantilla 2: Plan de Implantación - Cronograma](./capturas/2%20plan%20de%20implantacion%20cronograma/plantilla-plan-implantacion-cronograma.md)

- Fechas clave: instalación, migración, pruebas, entrenamiento ([ver documento](./fase%202/modulo%203%20cronograma%20e%20hitos/cronograma-y-hitos.md))
- Diagrama de Gantt ([ver documento](./fase%202/modulo%203%20cronograma%20e%20hitos/diagrama-gantt.md))

## 5. Asignación de Recursos (Fase 2)
- Equipo del proyecto (roles y responsables) ([ver documento](./fase%202/asignacion%20de%20recursos/equipo-del-proyecto.md))
- Presupuesto estimado ([ver documento](./fase%202/asignacion%20de%20recursos/presupuesto-estimado.md))

## 6. Planificación Técnica (Fase 2 / Módulo 4)

### 6.1 Plan de Migración de Datos ([ver documento](./fase%202/modulo%204%20planificacion%20tecnica/plan%20de%20migracion%20de%20datos/plan-migracion-datos.md))
> **Consulta y completa el plan detallado en la siguiente plantilla:**
> [Plantilla 5: Plan de Migración de Datos](./capturas/5%20plan%20de%20migracion%20de%20datos/plantilla-plan-migracion-datos.md)
- Estrategia (manual, automatizada, híbrida)
- Limpieza y validación
- Checklist de migración



### 6.2 Plan de Pruebas y Rollback ([ver documento](./fase%202/modulo%204%20planificacion%20tecnica/plan%20de%20pruebas%20y%20rollback/plan-pruebas-rollback.md))
> **Consulta y completa el plan detallado en la siguiente plantilla:**
> [Plantilla 6: Plan de Pruebas](./capturas/6%20plan%20de%20pruebas/plantilla-plan-pruebas.md)
- Pruebas técnicas: rendimiento, estrés, seguridad
- Pruebas funcionales: usuarios finales
- Procedimiento de reversión
- Checklist de pruebas

> **Consulta y completa el reporte de análisis estático de código en el siguiente archivo:**
> [Reporte-Artefacto-Analisis-Estatico-Codigo.md](./fase%202/plan%20de%20pruebas%20y%20rollback/Reporte-Artefacto-Analisis-Estatico-Codigo.md)

### 6.3 Matriz de Riesgos y Planes de Contingencia
> **Consulta y completa la matriz detallada en la siguiente plantilla:**
> [Plantilla 3: Matriz de Riesgos](./capturas/3%20matriz%20de%20riesgo/plantilla-matriz-riesgos.md)




## 7. Ejecución y Monitoreo (Fase 3 / Módulo 5)
Cada una de las estrategias de implantación (Piloto, Por Fases, Big Bang) cuenta con documentación y evidencias específicas para los siguientes procesos:

- **Preparación del entorno:** Manuales, cronogramas y listas de verificación para asegurar que todo el entorno esté listo antes de la implantación.
- **Instalación y configuración:** Guías técnicas, registros de incidencias y checklist para la correcta instalación y configuración de los sistemas.
- **Migración de datos controlada:** Planes de migración, procedimientos de rollback y reportes de ejecución para garantizar la integridad de los datos.
- **Monitoreo continuo (KPIs, dashboard):** Documentos de métricas, reportes de rendimiento y dashboards para el seguimiento en tiempo real.
- **Gestión del cambio y comunicación:** Planes de comunicación, matrices de stakeholders, registros de incidencias y reportes de feedback para asegurar la correcta gestión del cambio y la comunicación con todos los involucrados.

Cada carpeta de estrategia contiene los archivos y evidencias que respaldan estos procesos, permitiendo una trazabilidad completa y validación de la implantación.

### Checklist de Implantación y Validación Final
> **Consulta y completa el checklist detallado en la siguiente plantilla:**
> [Plantilla 4: Checklist de Implantación](./capturas/4%20checklist%20de%20implantacion/plantilla-checklist-implantacion.md)



## 8. Soporte Post-Implantación (Fase 4 / Módulo 6)
Para cada uno de los siguientes puntos existen documentos y evidencias en las carpetas de las tres estrategias de implantación (piloto, big bang y por fases):

- **Capacitación a usuarios finales:** Manuales, guías rápidas, presentaciones y registros de capacitación, además del [Plan de Capacitación y Formación](../25102025/plantillas/capturas/Plantilla%20para%20el%20Plan%20de%20Capacitaci%C3%B3n%20y%20Formaci%C3%B3n/plan-capacitacion-formacion.md), disponibles en piloto, big bang y por fases.
- **Manuales y guías rápidas:** Documentos específicos para usuarios y soporte, disponibles en piloto, big bang y por fases.
- **Canal de soporte (mesa de ayuda):** Procedimientos, manuales de respuesta a incidentes y registros de incidencias, disponibles en piloto, big bang y por fases.
- **Evaluación y retroalimentación:** Encuestas, reportes de feedback, resultados de capacitación y reportes de incidencias, disponibles en piloto, big bang y por fases.
- **Mantenimiento continuo (parches, actualizaciones, backups):** Planes de seguimiento, procedimientos de rollback, checklist de validación y reportes de mantenimiento, disponibles en piloto, big bang y por fases.

Esto garantiza que el soporte post-implantación está documentado y respaldado en cada una de las estrategias.

## 9. Integración y Presentación (Módulo 7)
- Documentación final
- Presentación del plan
- Feedback y mejora continua

---

## Inmotech Móvil

Para la aplicación móvil de Inmotech, consulta el siguiente manual de instalación:

> [Manual de Instalación - Inmotech Móvil](../25102025/plantillas/capturas/Plantilla%20para%20el%20Manual%20de%20Instalaci%C3%B3n/manual-instalacion.md)

---

> Esta plantilla integra los requerimientos de las fases del proyecto y los módulos del taller, facilitando la documentación y ejecución de la implantación de software.

