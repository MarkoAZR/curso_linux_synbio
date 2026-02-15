# Curso Básico de Linux para Bioinformática y Biología Sintética (SynBio)

Taller teórico-práctico sobre herramientas computacionales fundamentales para análisis de secuencias biológicas y diseño de sistemas biológicos sintéticos.

---

## Conceptos Fundamentales

### Linux
Sistema operativo de código abierto basado en núcleo Unix. Características:
- Modular y escalable
- Opera en infraestructura científica de alto rendimiento (HPC)
- Acceso directo a hardware mediante interfaz de línea de comandos
- Estándar de facto en bioinformática computacional

### Bash
Intérprete de comandos (shell) POSIX-compatible. Características:
- Interfaz textual para interacción con núcleo del sistema operativo
- Lenguaje de scripting que permite automación de tareas
- Disponible de manera estándar en sistemas Linux y Unix
- Base para procesamiento de datos bioinformáticos en línea de comandos

### Relevancia en Bioinformática y Biología Sintética

1.  **Procesamiento eficiente de datos**: Manipulación de archivos de gran volumen (genomas, repositorios de secuencias) sin requerimientos de memoria RAM proporcionales al tamaño del archivo.

2.  **Automatización de análisis**: Procesamiento batch de múltiples muestras, bibliotecas de clones o datasets sin intervención manual, minimizando errores introducidos por operador.

3.  **Ecosistema de herramientas**: La mayoría del software bioinformático moderno (BLAST, ensambladores de genomas, alineadores de secuencias) se desarrolla nativamente para entornos Unix-like.

4.  **Reproducibilidad computacional**: Uso de scripts permite documentar exactamente qué pasos analíticos se ejecutaron, facilitando replicación por terceros y auditoría de métodos.

5.  **Colaboración e integración**: Estándar en laboratorios computacionales, clusters de computación de alto rendimiento, y repositorios biológicos públicos (NCBI, EBI, UniProt).

---

## Contenido del Curso

0.  **Control de Versiones**: Fundamentos de Git para documentación y reproducibilidad
1.  **Preparación del Entorno**: Inicialización de repositorios y estructura de proyectos
2.  **Inspección de Datos**: Caracterización de archivos bioinformáticos
3.  **Búsqueda de Patrones**: Identificación de motivos biológicos en secuencias
4.  **Manipulación de Secuencias**: Transformaciones de datos nucleotídicos y proteicos
5.  **Automatización**: Desarrollo de scripts para análisis reproducibles

---

## Cómo Utilizar este Curso

1. Leer [SETUP.md](SETUP.md) para instrucciones de instalación y configuración
2. Comenzar con [Lección 0: Control de Versiones](ejercicios/00_control_versiones.md)
3. Seguir lecciones en orden numérico
4. Efectuar commits con Git al completar cada lección
5. Consultar documentación de comandos con `comando --help`

---

## Requisitos

- Bash/Linux (o emulador en Windows)
- Git
- Editor de texto (nano, vim, VS Code, etc.)
- **NO requiere**: compiladores, librerías especializadas, o conocimiento previo de programación
