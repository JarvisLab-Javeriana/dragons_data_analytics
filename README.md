# 🐉 DRAGONS Data Analytics

### Componente de Analítica de Datos, NLP e Inteligencia Artificial del proyecto DRAGONS

**Proyecto:** DRAGONS – *Diffusing biodiversity Response-able Action and awareness raising through citizen empowerment, inclusive engagement and innovative Governance of Nature and Society*
**Componente:** WP1 – Understanding societal perceptions, awareness, and engagement responses to biodiversity loss
**Institución:** Pontificia Universidad Javeriana
**Repositorio relacionado:** `dragons-data-etl`

---

## Objetivo

Desarrollar el componente de analítica de datos encargado de recuperar la información consolidada por `dragons-data-etl`, construir el dataset analítico o **vista minable**, y aplicar análisis estadísticos, temporales, lingüísticos y de procesamiento de lenguaje natural sobre los datos disponibles.

El propósito es identificar patrones, relaciones y características relevantes del discurso sobre biodiversidad, así como evaluar hasta qué punto el dataset construido permite responder las preguntas definidas por el proyecto.

El alcance de los análisis estará condicionado por la cobertura, calidad, estructura y disponibilidad real de los datos recolectados.

---

## Equipo del Proyecto

### Dirección del Proyecto

Responsables de orientar de manera conjunta la estrategia técnica, analítica, científica y temática del componente, asegurando la articulación entre la ingeniería de datos, la analítica y los objetivos de investigación en biodiversidad.

**Integrantes:**

- **PhD Luis Gabriel Moreno Sandoval**  
  **Technical & Data Analytics Lead**  
  Docente Jefe de Sección, Departamento de Ingeniería de Sistemas  
  Pontificia Universidad Javeriana  

  Responsable de la dirección técnica y metodológica del componente analítico, definición de la arquitectura de datos, estrategia de analítica e inteligencia artificial, orientación de los procesos de modelado y validación de los productos técnicos y analíticos.  
  📧 [morenoluis@javeriana.edu.co](mailto:morenoluis@javeriana.edu.co)

- **PhD Juan David Amaya Espinel**  
  **Biodiversity Research & Domain Lead**  
  Docente Asociado, Departamento de Ecología y Territorio  
  Pontificia Universidad Javeriana  

  Responsable del liderazgo científico y temático del componente de biodiversidad. Orienta la formulación de las preguntas de investigación, la definición de criterios conceptuales para el análisis y la interpretación de los resultados desde el conocimiento experto del dominio.  
  📧 [jamayae@javeriana.edu.co](mailto:jamayae@javeriana.edu.co)

---

### Coordinación del Proyecto

Responsables de coordinar transversalmente la ejecución del componente analítico, articulando las necesidades técnicas, los procesos de ciencia de datos y los criterios científicos del dominio de biodiversidad.

**Integrantes:**

- **Juan Pablo Arias Buitrago**  
  **Data Scientist & Technical Project Coordinator**  

  Responsable de la coordinación operativa y técnica del proyecto, seguimiento de actividades y entregables, articulación entre `dragons-data-etl` y `dragons-data-analytics`, construcción y validación de la vista minable, coordinación de los procesos analíticos e integración de los resultados generados por el equipo.  
  📧 [ariasj.u@javeriana.edu.co](mailto:ariasj.u@javeriana.edu.co)

- **Pabla Lozano Ramírez**  
  **Biodiversity Domain Lead & Research Project Coordinator**  

  Responsable de la coordinación científica y temática del componente, apoyando la definición y validación de categorías de análisis, la pertinencia de las variables utilizadas en la vista minable y la revisión de los resultados generados mediante analítica de datos y NLP. Asimismo, participa en la interpretación científica de los patrones identificados y en la articulación de los resultados con los objetivos de investigación en biodiversidad.  
  📧 [pabla-lozano@javeriana.edu.co](mailto:pabla-lozano@javeriana.edu.co)

---

### Ciencia de Datos y Analítica Avanzada

Responsable de liderar la preparación, exploración y análisis del dataset consolidado, así como la implementación y evaluación de los componentes de NLP e inteligencia artificial.

**Integrante:**

- **Sergio Pardo Hurtado**  
  **NLP Data Scientist & Lead Data Analyst**  

  Analista principal del componente `dragons-data-analytics`. Responsable de la construcción y validación del dataset analítico, análisis exploratorio y estadístico, procesamiento de lenguaje natural, análisis temporal y comparativo, evaluación de modelos de inteligencia artificial, generación de variables derivadas y producción de resultados analíticos, tablas y visualizaciones.  
  📧 [sergio_pardo@javeriana.edu.co](mailto:sergio_pardo@javeriana.edu.co)

---

### Ingeniería de Datos, Integración y Plataforma

Responsables de garantizar que los datos producidos por el componente ETL puedan ser consumidos de forma consistente, segura y reproducible por los procesos analíticos.

**Integrantes:**

- **Viviana Gómez León**  
  **Data Engineer & Platform Developer**  

  Responsable de apoyar la integración entre MongoDB y el componente analítico, definición de mecanismos de acceso a datos, estructuración de consultas, servicios de comunicación entre componentes y ajustes de plataforma requeridos para soportar los procesos de analítica.  
  📧 [gomezlv@javeriana.edu.co](mailto:gomezlv@javeriana.edu.co)

- **Marlon Jhoan Garcia Restrepo**  
  **Data Engineer & DevOps Engineer**  

  Responsable del soporte de infraestructura del componente analítico, configuración de ambientes, contenerización, automatización, integración continua, despliegue, disponibilidad de los servicios de datos y apoyo en la reproducibilidad de los procesos de análisis.  
  📧 [mjgarcia@javeriana.edu.co](mailto:mjgarcia@javeriana.edu.co)

---

### Coordinación de Dominio y Validación Científica

- **Pabla Lozano Ramírez**  
  **Biodiversity Domain Lead & Research Coordinator**
  
  Responsable de apoyar la definición y validación de categorías temáticas, revisar la pertinencia de las variables utilizadas en la vista minable, validar los resultados generados por los procesos de analítica y NLP, y contribuir a la interpretación científica de los patrones identificados en el dataset.
  📧 [pabla-lozano@javeriana.edu.co](mailto:pabla-lozano@javeriana.edu.co)

## Flujo General

```text
Recuperación de datos
   │
   ▼
Construcción del dataset
   │
   ▼
Vista minable
   │
   ▼
Analítica de datos
   │
   ├───────────────┐
   ▼               ▼
Estadística      NLP / IA
   │               │
   └───────┬───────┘
           ▼
Tablas y visualizaciones
           │
           ▼
Evaluación de preguntas
           │
           ▼
Validación e interpretación
```

---

## Tecnologías Principales

* **Lenguaje de programación:** Python.
* **Base de datos:** MongoDB.
* **Análisis interactivo:** Jupyter / Google Colab.
* **Control de versiones:** Git / GitHub.
* **Contenedores:** Docker, cuando sea requerido.

---

## Estructura del Proyecto

```text
dragons-data-analytics/
│
├── config/
│   ├── analytics/                # Parámetros de análisis
│   └── settings/                 # Configuración general
│
├── src/
│   ├── data/                     # Recuperación y preparación de datos
│   ├── analytics/                # Análisis descriptivo y estadístico
│   ├── nlp/                      # Procesamiento de lenguaje natural
│   ├── models/                   # Modelos y evaluación
│   ├── visualization/            # Tablas y gráficos
│   └── common/                   # Utilidades compartidas
│
├── notebooks/                    # Análisis exploratorios
├── outputs/
│   ├── figures/                  # Gráficos
│   ├── tables/                   # Resultados tabulares
│   └── reports/                  # Resultados consolidados
│
├── tests/                        # Pruebas
├── docs/                         # Documentación técnica
├── .env.example                  # Variables de entorno
├── .gitignore
├── pyproject.toml
├── LICENSE
└── README.md
```
---

## Licencia

Este proyecto se distribuye bajo la **Apache License 2.0**.

La licencia aplica al código fuente del repositorio. Los datos utilizados estarán sujetos a las condiciones de acceso, uso y licenciamiento definidas por sus fuentes originales.

---

## Contacto

**Technical & Data Analytics Lead**
**PhD Luis Gabriel Moreno Sandoval**
Pontificia Universidad Javeriana
📧 [morenoluis@javeriana.edu.co](mailto:morenoluis@javeriana.edu.co)
