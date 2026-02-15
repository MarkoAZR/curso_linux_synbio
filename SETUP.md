# SETUP: Instalación y Configuración

## Introducción

Repositorio de taller práctico: Linux, Bash y bioinformática aplicada a biología sintética. Sigue estos pasos de instalación y configuración antes de comenzar.

---

## Paso 1: Instalar Git

Si aún no lo tienes:

### Windows
Descarga desde: https://git-scm.com/download/win  
Ejecuta el instalador con opciones por defecto.

### macOS
```bash
brew install git
```

### Linux (Debian/Ubuntu)
```bash
sudo apt update && sudo apt install git
```

### Verificar instalación
```bash
git --version
```

---

## Paso 2: Clonar este Repositorio

Abre tu terminal/PowerShell y ejecuta:

```bash
git clone https://github.com/[tu-usuario]/curso_linux_synbio.git
cd curso_linux_synbio
```

*(Reemplaza `[tu-usuario]` con tu usuario de GitHub si compartiste tu repositorio)*

Si es **la primera vez que usas Git**, configura tu perfil:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@universidad.edu"
```

---

## Paso 3: Explorar la Estructura

El repositorio tiene esta estructura:

```
curso_linux_synbio/
├── README.md              ← Descripción del curso
├── SETUP.md               ← Este archivo
├── .gitignore             ← Qué archivos NO versionamos
├── ejercicios/            ← Todas las lecciones
│   ├── 00_control_versiones.md    ← ¡COMIENZA AQUÍ!
│   ├── 01_preparacion.md
│   ├── 02_inspeccion.md
│   ├── 03_busqueda_restriccion.md
│   ├── 04_manipulacion_secuencias.md
│   └── 05_automatizacion_mapeo.md
└── data/                  ← Datos de ejemplo (FASTA, FASTQ, TXT)
    ├── vectores.fasta
    ├── insertos.fasta
    ├── secuenciacion.fastq
    └── enzimas.txt
```

---

## Paso 4: Comenzar las Lecciones

**Abre tu terminal en la carpeta del curso:**
```bash
cd curso_linux_synbio
```

### Orden recomendado:

1. **Lee** el [README.md](README.md) para entender los objetivos
2. **Comienza con** [Lección 0: Control de Versiones](ejercicios/00_control_versiones.md)
   - Aprenderás Git ANTES de hacer análisis (¡importante!)
   - Practicarás rastreando cambios
3. **Sigue** las lecciones 01-05 en orden

### Con cada lección:

- 📖 Lee la lección completa
- 💻 Sigue los pasos en tu terminal
- 🔍 Experimenta con comandos
- 💾 Haz commits regularmente (`git commit -m "..."`)
- ✅ Completa los retos/ejercicios

---

## Paso 5: Trabajar con tu Repositorio (para Profesores)

Si **compartiste este taller en GitHub**:

### Estudiantes clonan el repo
```bash
git clone https://github.com/[tu-usuario]/curso_linux_synbio.git
cd curso_linux_synbio
```

### Estudiantes crean su rama de trabajo (opcional, para evitar conflictos)
```bash
git checkout -b mi_nombre_apellido
```

### Los estudiantes siguen las lecciones y hacen sus propios commits
```bash
git add ejercicios/01_preparacion.md
git commit -m "Completar lección 1: crear estructura de proyecto"
```

### (Avanzado) Estudiantes envían su trabajo
Si habilitaste pull requests, pueden hacer:
```bash
git push origin mi_nombre_apellido
```

---

## Requisitos Mínimos

- **Terminal/PowerShell**: Para ejecutar comandos
- **Git**: Para control de versiones
- **Bash**: (Incluido en macOS/Linux; en Windows con Git Bash)
- **Editor de texto**: nano, vim, VS Code, o cualquiera

**NO necesitas**: compiladores, Python, herramientas bioinformáticas complejas (¡aún!)

---

## Troubleshooting

### "bash: git no encontrado"
→ Git no está instalado. Vuelve a Paso 1.

### "Permission denied" al hacer push
→ Verifica tu usuario/contraseña de GitHub. Usa SSH keys para seguridad:
```bash
ssh-keygen -t ed25519
# Sigue las instrucciones y agrega la clave pública a GitHub Settings
```

### "No such file or directory" en datos
→ Asegúrate de estar en la carpeta `curso_linux_synbio`:
```bash
pwd  # Verifica dónde estás
ls data/  # Verifica que los datos existen
```

### Cambios accidentales
→ Git te tiene cubierto:
```bash
git status  # Ver qué cambió
git checkout -- archivo.txt  # Deshacer cambios en un archivo
git log  # Ver historial
```

---

## Próximo Paso

```bash
# Abre la primera lección:
cat ejercicios/00_control_versiones.md

# O si prefieres en tu editor:
# VS Code
code ejercicios/00_control_versiones.md

# Nano
nano ejercicios/00_control_versiones.md
```

---

## ¿Preguntas?

- 📖 Lee el [README.md](README.md) para contexto del curso
- 💬 Pregunta a tu profesor/instructora
- 🔗 Consulta https://git-scm.com/ para documentación oficial de Git

¡Bienvenido al taller! 👨‍🔬👩‍💻
