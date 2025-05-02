Welcome to the proyecto-si889-2025-i-u1-docucode-ai wiki!

# DocuCode-AI Wiki  

Integrantes:

- Jose Luis Jarro Cachi - 2020067148
- Farley Rodrigo Eduardo Viveros Blanco - 2020066896
- Ronal Daniel Lupaca Mamani - 202006146

---

## 🚀 Introducción  
### 📌 ¿Qué es DocuCode-AI?  
**Propósito**: Automatizar la evaluación y documentación de código en entornos académicos mediante IA.  
**Problema que resuelve**: Reduce el tiempo de revisión manual de código por docentes y mejora la retroalimentación a estudiantes.  

**Características clave**:  
- Generación automática de comentarios y diagramas UML.  
- Detección de código duplicado y evaluación de calidad.  
- Soporte para Python y PHP.  

---

## 🛠️ Instalación y Configuración  
### 🔧 Requisitos previos  
- Python 3.8+ o PHP 7.4+.  
- Cuenta en [OpenAI API](https://platform.openai.com/).  
- Dependencias:  
  ```bash
  # Python
  pip install pylint astunparse
  
  # PHP
  composer require phpmd/phpmd
  ```  

### ⚙️ Configuración del entorno  
1. Clona el repositorio:  
   ```bash
   git clone https://github.com/tu-usuario/DocuCode-AI.git
   cd DocuCode-AI
   ```  
2. Configura las variables de entorno (crea un archivo `.env`):  
   ```env
   OPENAI_API_KEY=tu_api_key
   DATABASE_URL=mysql://user:password@localhost/docucode
   ```  

### ☁️ Despliegue en la nube  
- **AWS/Elastika**: Usa el script `deploy/cloud_setup.sh`.  
- **Local**: Ejecuta `docker-compose up` para levantar el entorno.  

---

## 📖 Manual de Usuario  
### 👩🏫 Para docentes  
1. **Subir código**:  
   - Arrastra tu proyecto a la plataforma o usa el comando:  
     ```bash
     python upload_code.py --path /ruta/de/tu/proyecto
     ```  
2. **Generar reporte**:  
   - Comentarios automáticos.  
   - Diagramas UML (clases, secuencias).  
   - Métricas de calidad.  

### 👨🎓 Para estudiantes  
- **Interpretar retroalimentación**:  
  - Errores destacados con sugerencias.  
  - Diagramas interactivos en la interfaz web.  

---

## 🏗️ Arquitectura del Sistema  
### 🛠 Tecnologías utilizadas  
| Componente       | Herramienta               |  
|------------------|---------------------------|  
| Backend          | Flask (Python), Laravel (PHP) |  
| IA               | OpenAI GPT-4 Turbo        |  
| Análisis de código | Pylint, PMD, AST          |  
| Diagramas UML    | PlantUML + Graphviz       |  

### 📂 Estructura del proyecto  
```plaintext
├── src/  
│   ├── analysis/       # Módulos de análisis  
│   ├── docs_generator/ # Generación de comentarios/UML  
│   └── evaluation/     # Evaluación de calidad  
├── frontend/           # Interfaz web (React)  
└── config/             # Variables de entorno  
```  

---

## 🔍 Módulos Principales  
| Módulo               | Descripción                          |  
|----------------------|--------------------------------------|  
| **Evaluación automática** | Detecta código duplicado y malas prácticas. |  
| **Generación de UML** | Crea diagramas de clases/secuencias. |  
| **Análisis de calidad** | Mide complejidad y organización.     |  

---

## 🤝 Contribuciones  
### 💻 Cómo colaborar  
1. Haz un fork del repositorio.  
2. Crea una rama:  
   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```  
3. Envía un **Pull Request** con una descripción detallada.  

### 📜 Normas de código  
- **Python**: Sigue PEP8.  
- **PHP**: Cumple con PSR-2.  
- **Tests**: Incluye pruebas unitarias en `tests/`.  

---

## ❓ FAQ  
### 🔍 ¿Qué lenguajes soporta?  
- Actualmente **Python** y **PHP**. Próximamente Java y JavaScript.  

### 🛠️ Error al conectar con OpenAI  
- Verifica tu API key en `.env` y la cuota de uso.  

### 📊 ¿Cómo se generan los diagramas UML?  
- Usamos PlantUML. Ejemplo:  
  ```plantuml
  @startuml
  class MiClase {
    - atributo: int
    + metodo(): void
  }
  @enduml
  ```  

---

## 🌟 Futuras Mejoras  
| Prioridad | Función                     | Estado       |  
|-----------|-----------------------------|--------------|  
| Alta      | Soporte para Java           | 🚧 En desarrollo |  
| Media     | Integración con Moodle      | ⏳ Planeado  |  
| Baja      | Versión offline             | 💡 Propuesto |  

---

## 📚 Recursos y Referencias  
- [Documentación de OpenAI API](https://platform.openai.com/docs)  
- [PlantUML](https://plantuml.com/)  
- [Pylint](https://pylint.org/)  

---

✨ **¡Contribuye!**  
¿Interesado en mejorar DocuCode-AI? ¡Revisa nuestras [issues abiertas](https://github.com/tu-usuario/DocuCode-AI/issues)!  

--- 

**Nota**: Reemplaza `tu-usuario` en los enlaces con el nombre de tu organización o usuario de GitHub.  