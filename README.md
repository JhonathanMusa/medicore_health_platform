# 🏥 MediCore HealthPlatform

**Software Architecture Document (SAD)**  
*Especificación Arquitectónica de Software bajo RUP y Modelo 4+1 de Kruchten*

---

## 📋 Información del Proyecto

- **Sistema:** Sistema Hospitalario Digital — MediCore HealthPlatform
- **Autor:** Jhonathan Salazar Muñoz
- **Asignatura:** Arquitectura de Software
- **Metodología:** Rational Unified Process (RUP)
- **Modelo de Vistas:** Modelo 4+1 de Kruchten
- **Repositorio:** `medicore_health_platform`

---

## 📄 Documentación Principal

El Documento de Especificación Arquitectónica (SAD) completo con todas las fases (Visión, Modelo de Dominio, Decisiones Arquitectónicas, Vistas 4+1 y Trazabilidad) se encuentra en:

👉 [`docs/SAD-MediCore.md`](docs/SAD-MediCore.md)

---

## 📂 Estructura del Repositorio

```text
medicore-health-platform/
├── README.md                   <-- Documento de presentación principal
├── LICENSE                     <-- Licencia del repositorio (MIT)
│
├── docs/
│   └── SAD-MediCore.md         <-- Documento de Especificación Arquitectónica completo
│
└── diagrams/
    ├── src/                    <-- Fuentes PlantUML (.puml)
    │   ├── modelo-dominio.puml
    │   ├── vista-contexto.puml
    │   ├── vista-conceptual.puml
    │   ├── vista-casos-uso.puml
    │   ├── vista-logica.puml
    │   ├── vista-componentes.puml
    │   └── vista-despliegue.puml
    │
    └── renders/                <-- Imágenes renderizadas (.png)
        ├── modelo-dominio.png
        ├── vista-contexto.png
        ├── vista-conceptual.png
        ├── vista-casos-uso.png
        ├── vista-logica.png
        ├── vista-componentes.png
        └── vista-despliegue.png
```

---

## 📐 Vistas Arquitectónicas y Diagramas UML

Los diagramas fuente se encuentran en la carpeta `diagrams/src/` escritos en formato **PlantUML (`.puml`)**.

1. **Modelo Conceptual del Dominio:** `diagrams/src/modelo-dominio.puml`
2. **Vista de Contexto:** `diagrams/src/vista-contexto.puml`
3. **Vista Conceptual:** `diagrams/src/vista-conceptual.puml`
4. **Vista de Casos de Uso:** `diagrams/src/vista-casos-uso.puml`
5. **Vista Lógica:** `diagrams/src/vista-logica.puml`
6. **Vista de Implementación (Componentes):** `diagrams/src/vista-componentes.puml`
7. **Vista Física (Despliegue):** `diagrams/src/vista-despliegue.puml`

---

## 🚀 Instrucciones de Despliegue / Visualización

Para previsualizar y editar los diagramas de este proyecto:

1. Instala la extensión **Mermaid Preview** en Visual Studio Code o utiliza [Mermaid Live Editor](https://mermaid.live).
2. Clona el repositorio:
   ```bash
   git clone https://github.com/JhonathanMusa/medicore_health_platform.git
   cd medicore-health-platform
   ```
3. Realiza tus modificaciones y sube tus commits siguiendo la convención [Conventional Commits](https://www.conventionalcommits.org/).

---

## 📜 Licencia

Este proyecto se distribuye bajo los términos de la licencia MIT.
