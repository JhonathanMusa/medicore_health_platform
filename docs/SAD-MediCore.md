# Software Architecture Document (SAD)

## Sistema Hospitalario Digital — MediCore HealthPlatform

**Documento:** Software Architecture Document (SAD) — Especificación Arquitectónica  
**Metodología:** Rational Unified Process (RUP)  
**Modelo arquitectónico:** 4+1 Vistas de Kruchten  
**Repositorio:** `medicore_health_platform`

---

# Portada

| Campo | Información |
|---|---|
| **Proyecto** | Sistema Hospitalario Digital — MediCore HealthPlatform |
| **Documento** | Software Architecture Document (SAD) |
| **Metodología** | Rational Unified Process (RUP) |
| **Modelo de vistas** | 4+1 de Kruchten |
| **Caso de estudio** | Sistema hospitalario digital |
| **Asignatura** | Arquitectura de Software |
| **Integrantes** | Jhonathan Salazar Muñoz |
| **Repositorio** | `medicore_health_platform` |

> **Nota:** Este documento constituye la especificación arquitectónica académica del proyecto. Las tecnologías, proveedores cloud, versiones y cantidades de réplicas descritas son decisiones de diseño propuestas.

---

# 1. Introducción

MediCore HealthPlatform es una propuesta de solución de salud digital dirigida a instituciones hospitalarias de alta complejidad.

El sistema busca centralizar la información clínica, gestionar citas médicas, procesar órdenes y resultados de laboratorio y facilitar la integración con sistemas externos de salud.

El SAD se organiza siguiendo los lineamientos de **Rational Unified Process (RUP)** y el **modelo 4+1 de vistas arquitectónicas de Kruchten**, proporcionando trazabilidad desde los requisitos y atributos de calidad hasta las decisiones arquitectónicas, componentes de software e infraestructura de despliegue.

---

# 2. Fase 1: Documento de Visión y Especificación de Requisitos

## 2.1 Descripción del problema

Las instituciones hospitalarias enfrentan desafíos críticos de interoperabilidad entre departamentos como consulta externa, laboratorios, urgencias y hospitalización.

La fragmentación de historias clínicas, la latencia en resultados de laboratorio y la necesidad de canales seguros pueden provocar riesgos en la seguridad del paciente y cuellos de botella operativos.

MediCore propone centralizar la información clínica y desacoplar los principales dominios funcionales para mejorar interoperabilidad, disponibilidad, escalabilidad y trazabilidad.

## 2.2 Objetivos del sistema

- Centralizar la gestión del historial clínico interoperable.
- Automatizar el ciclo de vida de las citas médicas.
- Procesar órdenes y resultados de laboratorio.
- Garantizar seguridad, confidencialidad e inmutabilidad de información médica.
- Facilitar integración con sistemas externos mediante estándares de salud.
- Soportar alta disponibilidad, escalabilidad y tolerancia a fallos.

## 2.3 Alcance

El sistema comprende:

- Gestión de pacientes e identidad.
- Historias clínicas electrónicas.
- Agenda y citas médicas.
- Órdenes de laboratorio.
- Integración con sistemas LIS.
- Seguridad y auditoría.
- Integración con PACS/DICOM.
- Integración con servicios externos de pago y notificaciones.

## 2.4 Stakeholders

| Stakeholder | Rol | Interés |
|---|---|---|
| Paciente | Usuario final | Agendamiento, historial y confidencialidad |
| Personal médico/enfermería | Usuario operativo | Acceso a historia clínica y resultados |
| Personal de laboratorio | Usuario operativo | Recepción de órdenes y carga de resultados |
| Oficial de seguridad/auditor | Supervisión | Trazabilidad y cumplimiento |
| Equipo TI/Infraestructura | Técnico | Disponibilidad, escalabilidad y tolerancia a fallos |

## 2.5 Módulos funcionales

1. Gestión de Pacientes.
2. Historia Clínica.
3. Gestión de Citas.
4. Integración de Laboratorio.
5. Seguridad y Auditoría.

## 2.6 Requisitos funcionales

| Módulo | ID | Requisito |
|---|---|---|
| Gestión de Pacientes | RF01 | Registrar, actualizar y unificar el expediente demográfico e identificación única del paciente. |
| Gestión de Pacientes | RF02 | Permitir al paciente gestionar datos de contacto y tutores legales. |
| Historia Clínica | RF03 | Registrar evoluciones, diagnósticos CIE-11 y prescripciones con firma digital. |
| Historia Clínica | RF04 | Mantener un registro cronológico e inalterable de antecedentes y atenciones. |
| Gestión de Citas | RF05 | Permitir agendamiento, cancelación y reprogramación en tiempo real. |
| Gestión de Citas | RF06 | Enviar recordatorios automáticos vía SMS/Email. |
| Laboratorio | RF07 | Emitir órdenes de laboratorio vinculadas a la historia clínica. |
| Laboratorio | RF08 | Integrar resultados de LIS mediante HL7/FHIR. |
| Seguridad | RF09 | Validar acceso mediante RBAC y MFA. |
| Seguridad | RF10 | Auditar de forma inmutable lecturas, modificaciones y exportaciones de datos de salud. |

## 2.7 Requisitos no funcionales

| ID | Atributo | Requisito |
|---|---|---|
| RNF01 | Disponibilidad | 99.99%, 24/7 |
| RNF02 | Rendimiento | ≤ 1.5 s en p95 para consultas clínicas y citas |
| RNF03 | Seguridad | TLS 1.3 en tránsito y AES-256 en reposo |
| RNF04 | Escalabilidad | Escalamiento horizontal automático |
| RNF05 | Tolerancia a fallos | Circuit Breaker y mensajería resiliente |

## 2.8 Restricciones técnicas y organizacionales

- Uso de estándares HL7 v2/v3, FHIR R4 y DICOM.
- Despliegue en nube.
- Cumplimiento de requisitos de soberanía de datos aplicables al contexto del despliegue.
- Protección de información médica.
- Necesidad de interoperabilidad con sistemas externos.

---

# 3. Fase 2: Modelo Conceptual del Dominio y Decisiones Arquitectónicas

## 3.1 Modelo conceptual del dominio

El modelo conceptual identifica las principales entidades y relaciones del dominio hospitalario.

El diagrama formal se mantiene en:

`diagrams/src/modelo-dominio.puml`

### Entidades principales

- `Paciente`
- `HistoriaClinica`
- `RegistroAtencion`
- `CitaMedica`
- `OrdenLaboratorio`
- `ResultadoLaboratorio`
- `Medico`

### Relaciones principales

- Un paciente posee una historia clínica.
- Una historia clínica contiene registros de atención.
- Un paciente solicita citas.
- Un médico atiende citas.
- Un médico redacta registros de atención.
- Un registro de atención puede generar órdenes de laboratorio.
- Una orden de laboratorio produce un resultado.

## 3.2 Modelo conceptual UML

![Modelo Conceptual del Dominio](../diagrams/renders/modelo-dominio.png)

**Fuente:** `diagrams/src/modelo-dominio.puml`

## 3.3 Decisiones arquitectónicas

### Estilo seleccionado

**Microservicios Orientados a Eventos (Event-Driven Microservices).**

### Justificación

| Criterio | Justificación |
|---|---|
| Desacoplamiento | Los dominios pueden evolucionar y fallar de manera independiente. |
| Escalabilidad | Cada microservicio puede escalar según su demanda. |
| Interoperabilidad | El procesamiento asíncrono facilita la integración HL7/FHIR. |
| Resiliencia | Kafka y mecanismos de resiliencia reducen el acoplamiento con sistemas externos. |
| Mantenibilidad | Los límites por dominio facilitan evolución y mantenimiento. |

---

# 4. Fase 3: Representación de las Vistas Arquitectónicas

Los diagramas de esta fase se mantienen como fuentes **PlantUML** en `diagrams/src/`. Esto permite versionar los modelos y generar posteriormente sus representaciones PNG/SVG en `diagrams/renders/`.

## 4.1 Vista de Contexto

### Objetivo

Representar:

- Límite de MediCore.
- Actores externos.
- Sistemas externos.
- Protocolos principales de integración.

### Actores

- Paciente.
- Médico/Enfermero.
- Operador/Auditor.

### Sistemas externos

- LIS.
- PACS/DICOM.
- Pasarela de pagos.
- Servicio de notificaciones.

![Vista Contexto](../diagrams/renders/vista-contexto.png)

**Fuente:** `diagrams/src/vista-contexto.puml`

---

## 4.2 Vista Conceptual

### Dominios

- Dominio de Acceso y Portal.
- Dominio Clínico Central.
- Dominio de Integración e Interoperabilidad.

![Vista Contexto](../diagrams/renders/vista-conceptual.png)`

**Fuente:** `diagrams/src/vista-conceptual.puml`

---

## 4.3 Vista de Casos de Uso

### Casos arquitectónicamente significativos

| ID | Caso de uso |
|---|---|
| CU01 | Agendar cita médica |
| CU02 | Consultar historia clínica |
| CU03 | Registrar atención y prescripción |
| CU04 | Ingestar resultado FHIR |
| CU05 | Auditar accesos sensibles |
| CU06 | Autenticar con MFA |

![Vista Contexto](../diagrams/renders/vista-casos-uso.png)

**Fuente:** `diagrams/src/vista-casos-uso.puml`

---

## 4.4 Vista Lógica

### Capas

1. Presentación.
2. Gateway y seguridad.
3. Microservicios.
4. Bus de eventos.
5. Persistencia.

![Vista Contexto](../diagrams/renders/vista-logica.png)

**Fuente:** `diagrams/src/vista-logica.puml`

---

## 4.5 Vista de Implementación — Componentes UML

La vista de implementación representa los componentes de software y sus dependencias.

![Vista Contexto](../diagrams/renders/vista-componentes.png)

**Fuente:** `diagrams/src/vista-componentes.puml`

---

## 4.6 Vista Física — Despliegue

### Estrategia

La solución propone un despliegue Kubernetes distribuido en múltiples zonas de disponibilidad.

![Vista Contexto](../diagrams/renders/vista-despliegue.png)

**Fuente:** `diagrams/src/vista-despliegue.puml`

---

# 5. Fase 4: Consolidación de la Especificación Arquitectónica

## 5.1 Coherencia arquitectónica

La propuesta mantiene una relación entre:

**Requisitos → Decisiones arquitectónicas → Componentes → Infraestructura**

Los principales atributos de calidad se satisfacen mediante:

### Disponibilidad

RNF01 se aborda mediante:

- Kubernetes.
- Despliegue Multi-AZ.
- Réplicas de servicios.
- Bases de datos gestionadas.
- Balanceo de carga.

### Rendimiento

RNF02 se aborda mediante:

- Microservicios independientes.
- Procesamiento asíncrono.
- Escalamiento horizontal.
- Separación de cargas por dominio.

### Seguridad

RNF03 se aborda mediante:

- TLS 1.3.
- AES-256.
- OAuth2/OIDC.
- RBAC.
- MFA.
- OPA.
- Audit Log.

### Escalabilidad

RNF04 se aborda mediante:

- Microservicios.
- Kubernetes.
- Réplicas independientes.
- Escalamiento horizontal.

### Tolerancia a fallos

RNF05 se aborda mediante:

- Apache Kafka.
- Procesamiento asíncrono.
- Circuit Breaker.
- Desacoplamiento entre sistemas externos y componentes internos.

## 5.2 Matriz de trazabilidad arquitectónica

| ID | Requisito | Decisión | Componente | Vista |
|---|---|---|---|---|
| RF01 | Gestión de pacientes | Separación por dominio | MS Pacientes | Lógica |
| RF02 | Datos de contacto/tutores | Servicio de pacientes | MS Pacientes | Lógica |
| RF03 | Registro clínico | Microservicio clínico | MS Historia Clínica | Lógica |
| RF04 | Historial inalterable | Persistencia clínica + auditoría | MS HC / Audit | Lógica/Física |
| RF05 | Citas | Servicio independiente | MS Agendamiento | Lógica |
| RF06 | Notificaciones | Procesamiento mediante eventos | Kafka + Notificaciones | Contexto/Lógica |
| RF07 | Órdenes | Integración desacoplada | MS Laboratorio | Lógica |
| RF08 | FHIR | Adaptador FHIR | FHIR Adapter / HAPI-FHIR | Contexto/Implementación |
| RF09 | RBAC/MFA | Seguridad centralizada | API Gateway | Lógica |
| RF10 | Auditoría | Servicio independiente | MS Audit | Lógica/Física |
| RNF01 | 99.99% | Multi-AZ + réplicas | Kubernetes/DB | Física |
| RNF02 | ≤ 1.5 s p95 | Escalamiento y desacoplamiento | Microservicios | Lógica/Física |
| RNF03 | TLS/AES | Seguridad centralizada | Gateway/Infraestructura | Lógica/Física |
| RNF04 | Escalabilidad | Kubernetes + microservicios | Cluster | Física |
| RNF05 | Tolerancia a fallos | Kafka + Circuit Breaker | Event Backbone | Lógica/Física |

## 5.3 Estructura final del repositorio

```text
medicore-health-platform/
├── README.md
│
├── docs/
│   └── SAD-MediCore.md
│
├── diagrams/
│   ├── src/
│   │   ├── modelo-dominio.puml
│   │   ├── vista-contexto.puml
│   │   ├── vista-conceptual.puml
│   │   ├── vista-casos-uso.puml
│   │   ├── vista-logica.puml
│   │   ├── vista-componentes.puml
│   │   └── vista-despliegue.puml
│   │
│   └── renders/
│       ├── modelo-dominio.png
│       ├── vista-contexto.png
│       ├── vista-conceptual.png
│       ├── vista-casos-uso.png
│       ├── vista-logica.png
│       ├── vista-componentes.png
│       └── vista-despliegue.png
│
└── LICENSE
```

### Convención de diagramas

Los archivos `.puml` son la fuente versionable de cada diagrama UML. Los archivos `.png`/`.svg` de `renders/` corresponden a las representaciones generadas a partir de esas fuentes.

---

# 6. Conclusiones

1. La utilización de **RUP** y el **modelo 4+1 de Kruchten** permite organizar la especificación de manera incremental y relacionar los requisitos con las diferentes vistas arquitectónicas.
2. La arquitectura de **Microservicios Orientados a Eventos** permite desacoplar los dominios funcionales y facilita escalabilidad, interoperabilidad y tolerancia a fallos.
3. La utilización de **HL7/FHIR y DICOM** permite plantear una plataforma interoperable con sistemas externos de salud.
4. La separación entre los servicios clínicos, integración y auditoría permite abordar los atributos de seguridad, trazabilidad y disponibilidad.
5. La matriz de trazabilidad permite verificar la coherencia entre requisitos, decisiones arquitectónicas, componentes y vistas.
6. La utilización de fuentes **PlantUML** permite mantener los diagramas UML versionados y reproducibles dentro del repositorio.

---

# 7. Referencias Bibliográficas

- Kruchten, P. (1995). *Architectural Blueprints—The “4+1” View Model of Software Architecture*. IEEE Software, 12(6), 42–50.
- Bass, L., Clements, P., & Kazman, R. (2012). *Software Architecture in Practice* (3rd ed.). Addison-Wesley Professional.
- HL7 International. (2023). *FHIR v4.0.1 Specification*.
- Fowler, M. (2014). *Microservices: a definition of this new architectural term*.

---
