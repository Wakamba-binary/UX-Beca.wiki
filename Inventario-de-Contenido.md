# Inventario de Contenido

## ¿Qué es un Inventario de Contenido?

Un inventario de contenido es un registro detallado de todo el contenido existente en un sitio web, plataforma o sistema de gestión de contenidos.
Su objetivo es _organizar, analizar y optimizar_ la información disponible para mejorar la estrategia de contenidos, la experiencia del usuario (UX) y el SEO.

En nuestro caso, para la Gestión de Becas se podrían tener los siguientes inventarios:

## Inventarios

Se describen los siguientes inventarios:

***

### Solicitudes de Becas

Registro de postulantes y datos básicos:

| ID Solicitud | Nombre Estudiante | Carné Identidad | Correo Electrónico | Teléfono   | Fecha Solicitud | Estado      | Prioridad | Observaciones           |
|--------------|-------------------|-----------------|--------------------|------------|-----------------|-------------|-----------|-------------------------|
| BEC-2024-001 | María Pérez       | 12345678A       | <maria@email.com>  | +123456789 | 10/05/2024      | En revisión | Alta      | Pendiente documentación |
| BEC-2024-002 | Juan López        | 87654321B       | <juan@email.com>   | +987654321 | 12/05/2024      | Aprobada    | Media     | -                       |

***

### Documentación

Control de archivos adjuntos por solicitante:

| ID Solicitud | Carné Identidad Verificado | Historial Académico |
|--------------|----------------------------|---------------------|
| BEC-2025-001 | No                         | Sí                  |
| BEC-2025-002 | Sí                         | Sí                  |

***

### Evaluación

Criterios de selección de puntuación:

| ID Solicitud | Rendimmiento Académico (/5) | Situación Económica (/10) | Participación Social (/5) | Total (/20) | Evaluador | Fecha Evaluación |
|--------------|-----------------------------|---------------------------|---------------------------|-------------|-----------|------------------|
| BEC-2025-001 | 4                           | 8                         | 4                         | 18          | Ana G.    | 15/02/2024       |
| BEC-2025-002 | 3                           | 9                         | 5                         | 18          | Luis M.   | 16/02/2024       |

***

### Seguimiento

Renovaciones o indicencias:

| ID Solicitud | Última Revisión | Progreso Académico | Incumplimientos | Renovación Aprobada | Próxima Revisión |
|--------------|-----------------|--------------------|-----------------|---------------------|------------------|
| BEC-2025-001 | 20/01/2025      | Cumple             | Ninguno         | Sí                  | 20/02/2025       |

***

## Información sobre algunos campos

**Solicitud**: Código único para rastrear cada caso (ej: BEC-AÑO-NÚMERO).

**Beca**: Académica, deportiva, por necesidad económica, etc.

**Urgencia** (Alta/Media/Baja) según vulnerabilidad del estudiante.

**Estado**: En revisión, Aprobada, Rechazada, Pendiente documentación.

**Condiciones**: Requisitos para mantener la beca (ej: notas mínimas).
