<center>

**Integrantes:**

***Jose Luis Jarro Cachi - 2020067148  
Farley Rodrigo Eduardo Viveros Blanco - 2020066896  
Ronal Daniel Lupaca Mamani - 202006146***

</center>

# **Sistema DocuCode-AI**


## 1. **Introducción**

### 1.1 Propósito  
El propósito de DocuCode-AI es facilitar la revisión, evaluación y documentación del código fuente en entornos académicos. Su objetivo principal es ayudar a los docentes universitarios a analizar código de manera eficiente mediante Inteligencia Artificial, reduciendo el esfuerzo manual y mejorando la retroalimentación para los estudiantes.

### 1.2 Alcance  
DocuCode-AI está dirigido a docentes que enseñen algún curso de la carrera de ING.de sistemas o programación que necesitan evaluar código. El sistema ofrece generación automática de comentarios, diagramas UML, evaluación de calidad y detección de código duplicado o desorganizado.

### 1.3 Definiciones, Siglas y Abreviaturas  
- **IA**: Inteligencia Artificial  
- **UML**: Lenguaje Unificado de Modelado  
- **Código duplicado**: Fragmentos de código similares o idénticos en un proyecto  

### 1.4 Referencias  
- Documentos académicos sobre análisis de código  
- Estándares de calidad en desarrollo de software  

### 1.5 Visión General  
DocuCode-AI optimiza la revisión de código mediante algoritmos de análisis estático y técnicas de IA, reduciendo el tiempo de evaluación de horas a minutos.

## 2. **Posicionamiento**

### 2.1 Oportunidad de negocio  
Actualmente, los docentes gastan mucho tiempo en la revisión manual de código. DocuCode-AI resuelve este problema con un análisis automatizado, proporcionando documentación y mejoras al instante.

### 2.2 Definición del problema  
- La revisión de código es un proceso lento y manual.  
- Falta documentación clara en los proyectos de estudiantes.  
- No existe una herramienta accesible y automatizada para este proceso.

<div style="page-break-after: always; visibility: hidden">\pagebreak</div>

## 3. **Descripción de los interesados y usuarios**

### 3.1 Resumen de los interesados  
- **Docentes**: Necesitan herramientas eficientes para evaluar código y proporcionar retroalimentación detallada a los estudiantes. 
- **Estudiantes**: Beneficiados con retroalimentación detallada.

### 3.2 Resumen de los usuarios  
- Docentes de programación en universidades.  
- Estudiantes .

### 3.3 Entorno de usuario  
El sistema DocuCode-AI será una plataforma web accesible desde cualquier dispositivo con conexión a internet. Se diseñará con una interfaz intuitiva para facilitar su uso tanto por docentes como por estudiantes.

### 3.4 Perfiles de los interesados  
- Docentes con experiencia en programación: Encargados de evaluar y calificar los proyectos de los estudiantes.
- Estudiantes que estén cursando la carrera.

### 3.5 Perfiles de los Usuarios  
- Docentes: Profesionales de la enseñanza que requieren herramientas para agilizar la corrección de código.
- Estudiantes: Usuarios que buscan mejorar su código y comprender mejor sus errores mediante retroalimentación automatizada.
### 3.6 Necesidades de los interesados y usuarios  
- Docentes:
Ahorro de tiempo en la revisión de código.
Evaluación automatizada con generación de comentarios y análisis de calidad.
Identificación de código duplicado o mal estructurado.
- Estudiantes:
Recibir retroalimentación detallada y rápida sobre su código.
Aprender buenas prácticas de programación mediante comentarios automatizados.
Comprender mejor sus errores a través de una interfaz clara y educativa.


## 4. **Vista General del Producto**

### 4.1 Perspectiva del producto  
DocuCode-AI es un sistema web basado en Inteligencia Artificial que permite a los docentes evaluar y documentar código de manera automatizada. Su objetivo es agilizar el proceso de revisión al generar comentarios explicativos, diagramas UML y evaluar la calidad del código, reduciendo el tiempo que los docentes dedican a esta tarea.

### 4.2 Resumen de capacidades  
- Análisis de código con IA para identificar estructuras y patrones.
- Generación automática de comentarios en el código, facilitando su comprensión.
- Creación de diagramas UML (diagrama de secuencia, de clases) para visualizar la estructura del software.
- Evaluación de calidad del código, detectando código duplicado, desorganizado o con malas prácticas.

### 4.3 Suposiciones y dependencias  
- Lenguajes soportados: Python y PHP.
- Frameworks y librerías utilizadas:
- Para el análisis de código: AST (Abstract Syntax Tree), Pylint (Python), PMD (PHP).
- Para generación de comentarios: OpenAI API.
- Para diagramas UML: PlantUML, Graphviz.
- Dependencias del sistema:
- Requiere una conexión estable a internet.
- Acceso a un navegador web compatible con la plataforma.
- Servidor en la nube.

### 4.4 Costos y precios  
Costo estimado para el desarrollo y mantenimiento de **DocuCode-AI**:

| **Categoría**               | **Concepto**                                  | **Costo Estimado**             |
|-----------------------------|----------------------------------------------|--------------------------------|
| **Infraestructura y Servicios** | Servidor en la nube (Elastika)            | $10 USD/mes                    |
|                             | Base de datos (MySQL/PostgreSQL en la nube) | (alojado en el servidor Elastika) |
| **Consumo de APIs y IA**    | OpenAI API (GPT-4 Turbo para análisis de código) | $5 - $10 USD/mes (según uso) |
|                             | PlantUML (para generación de diagramas UML)  | **Gratis**                     |
| **Dominio y Hosting**       | Dominio web (ejemplo: docucodeai.com)       | $2.99 USD/año (primer año en Hostinger) |
| **Costo Total Estimado**    |   | **$15 - $20 USD/mes ** |

### 4.5 Licenciamiento e instalación  

- licenia en servidor elastika 
- token de openAi api


## 5. **Características del producto**
- **Generación de comentarios en código:** Análisis inteligente que explica fragmentos de código para mejorar su comprensión.  
- **Creación automática de diagramas UML:** Uso de herramientas como PlantUML para visualizar la arquitectura y flujo del código.  
- **Evaluación de calidad del código:** Análisis de métricas de calidad y detección de código duplicado o desorganizado.  
- **Compatibilidad con múltiples lenguajes:** Soporte para lenguajes de programación como Python e php. 

## 6. **Restricciones**
- **Dependencia de conexión a internet:** Requiere acceso a la nube para el procesamiento con IA y generación de diagramas.  
- **Uso de APIs externas:** Dependencia de OpenAI y otras herramientas para análisis y documentación.  

## 7. **Rangos de Calidad**
- **Precisión del análisis superior al 90%:** La IA debe proporcionar resultados precisos en la identificación de estructuras y errores.  
- **Bajo margen de error en detección de código duplicado:** Algoritmos de comparación optimizados para evitar falsos positivos.  
- **Generación de documentación estructurada:** Comentarios y diagramas generados deben seguir buenas prácticas de documentación.  

## 8. **Precedencia y Prioridad**
- **Desarrollo del análisis de código como prioridad principal.**  
- **Optimización de la generación de comentarios y diagramas UML.**  
- **Implementación de seguridad y cumplimiento de estándares.**  

## 9. **Otros requerimientos del producto**
- **Estándares de seguridad y privacidad:** Protección de datos de los usuarios y código analizado.  
- **Cumplimiento con normativas de software:** Buenas prácticas de desarrollo y documentación.  
- **Interfaz accesible y adaptable:** Compatible con diferentes navegadores y dispositivos.  

## 10. **Conclusiones**
DocuCode-AI optimiza la revisión de código en entornos educativos, reduciendo tiempos de evaluación y mejorando la enseñanza de programación. Su integración con IA permite automatizar procesos que antes eran manuales, brindando mayor eficiencia a docentes y estudiantes.  
