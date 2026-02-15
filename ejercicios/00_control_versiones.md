# Lección 0: Control de Versiones con Git

## Objetivo
Dominar Git como herramienta fundamental para control de versiones en proyectos bioinformáticos.

---

## Definiciones

### Control de Versiones
Sistema que registra cambios en archivos y directorios a lo largo del tiempo, permitiendo:
- Consultar historial completo de modificaciones
- Identificar quién, cuándo y por qué se realizó cada cambio
- Revertir a versiones anteriores
- Fusionar cambios de múltiples colaboradores

### Git
Sistema de control de versiones distribuido (DVCS) que:
- Almacena historial completo localmente en directorio `.git/`
- Funciona de manera descentralizada (no requiere servidor centralizado)
- Opera mediante commits (snapshots atómicos de estado)
- Utiliza hashing criptográfico SHA-1 para garantizar integridad

### Repositorio
Estructura que contiene:
- Directorio `.git/`: metadatos, objetos de versión, referencias
- Archivos rastreados (versionados)
- Historial completo de cambios

### Commit
Unidad atómica de cambios caracterizada por:
- Identificador SHA-1 único
- Mensaje descriptivo
- Autor y timestamp
- Conjunto diferencial (diff) de cambios

---

## Relevancia en Bioinformática

1. **Reproducibilidad científica**: Recuperar exactamente estado de análisis en cualquier punto anterior
2. **Auditoría metodológica**: Documentación de decisiones analíticas mediante mensaje de commits
3. **Colaboración multiusuario**: Sincronización de cambios sin sobrescrituras
4. **Distribución de software**: La mayoría de herramientas bioinformáticas se distribuye vía Git/GitHub

---

## Instalación

### Windows
Descargar desde: https://git-scm.com/download/win  
Instalar con configuración por defecto.

### macOS
```bash
brew install git
```

### Linux (Debian/Ubuntu)
```bash
sudo apt update && sudo apt install git
```

Verificar:
```bash
git --version
```

---

## Configuración Inicial

Establecer identidad de usuario:
```bash
git config --global user.name "Nombre Completo"
git config --global user.email "usuario@institucion.edu"
```

**Explicación de argumentos:**
- `config`: Comando para establecer variables de configuración
- `--global`: Aplicar a nivel de usuario (todos los repositorios)
- `user.name`, `user.email`: Variables de configuración requeridas

Verificar:
```bash
git config --global user.name
git config --global user.email
```

Para documentación completa:
```bash
git config --help
```

---

## Inicializar Repositorio

### Crear estructura de directorios
```bash
mkdir proyecto_analisis
cd proyecto_analisis
```

**Comando `mkdir`** (make directory): Crear directorio  
**Comando `cd`** (change directory): Cambiar directorio actual

Ver directorio actual:
```bash
pwd
```

**Comando `pwd`** (print working directory): Mostrar ruta actual

### Inicializar Git
```bash
git init
```

**Función**: Crear directorio `.git/` con estructura interna del repositorio.

Verificar inicialización:
```bash
ls -a
```

**Comando `ls`** (list): Listar archivos  
**Argumento `-a`** (all): Incluir archivos ocultos (comienzan con `.`)

Para información adicional:
```bash
ls --help
```

### Crear archivo inicial
```bash
echo "Proyecto de análisis de restricción enzimática" > README.md
```

**Comando `echo`**: Imprimir texto a salida estándar  
**Operador `>`** (redirección): Enviar salida a archivo (sobrescribir si existe)

Verificar contenido:
```bash
cat README.md
```

**Comando `cat`** (concatenate): Mostrar contenido de archivo(s)

---

## Flujo Fundamental de Git

### Verificar estado del repositorio
```bash
git status
```

**Función**: Reportar estado actual
- Rama actual
- Archivos sin rastrear (untracked)
- Cambios sin preparar (unstaged)
- Cambios preparados (staged)

### Preparar cambios (staging)
```bash
git add README.md
```

**Función**: Agregar archivo al área de preparación  
- Cambios preparados están listos para commit
- Permite seleccionar específicamente qué cambios registrar

Múltiples archivos:
```bash
git add archivo1.txt archivo2.py
```

Todos los cambios en directorio actual:
```bash
git add .
```

**Operador `.`** (punto): Refiere al directorio actual

Combinar con pipes (encadenamiento de comandos):
```bash
ls | xargs git add
```

**Operador `|`** (pipe): Envía salida de un comando como entrada de otro comando  
**Comando `xargs`**: Ejecuta comando con argumentos desde entrada estándar

Navegar directorios:
```bash
cd ../
cd ../../
cd ~
```

**`../`** Ir directorio padre  
**`../../`** Ir dos niveles arriba  
**`~`** Directorio home del usuario

Ir a directorio anterior visitado:
```bash
cd -
```

### Registrar cambios (commit)
```bash
git commit -m "Mensaje descriptivo"
```

**Función**: Crear snapshot del estado actual
- Genera identificador SHA-1 único
- Vincula cambios diferenciales
- Registra metadatos (autor, timestamp)

**Argumento `-m`**: Especificar mensaje de commit directamente (sin abrir editor)

Registrar archivos rastreados sin preparar:
```bash
git commit -am "Mensaje"
```

**Combinación `-a`** (all): Incluye automáticamente archivos rastreados modificados (NO archivos nuevos)

Para información de argumentos:
```bash
git commit --help
```

### Consultar historial
```bash
git log
```

**Función**: Mostrar lista de commits en orden cronológico inverso
- SHA-1 (suficientes 7 caracteres para identificar)
- Autor
- Timestamp
- Mensaje

Formato compacto:
```bash
git log --oneline
```

**Argumento `--oneline`**: Una línea por commit

Últimos N commits:
```bash
git log -n 5
```

Historial de archivo específico:
```bash
git log -- archivo.txt
```

Filtrar commits con pipe:
```bash
git log --oneline | grep "restricción"
```

Redirigir a archivo:
```bash
git log --oneline > historial.txt
```

**Operador `>`**: Redireccionar salida a archivo (sobrescribir)

Anexar a archivo:
```bash
git log --oneline >> historial.txt
```

**Operador `>>`**: Redireccionar salida (anexar al final)

---

## Visualizar Cambios

### Cambios no preparados
```bash
git diff
```

**Función**: Mostrar diferencias línea por línea
- `-` líneas eliminadas
- `+` líneas agregadas

### Cambios preparados
```bash
git diff --cached
```

### Cambio específico por archivo
```bash
git diff archivo.txt
```

Documentación:
```bash
git diff --help
```

---

## Convenciones de Mensajes

Estructura recomendada:
```
[Verbo]: [Descripción] (máx 50 caracteres)

[Detalles adicionales si es necesario]
```

### Verbos recomendados
- **Crear/Agregar**: Crear, Agregar, Inicializar
- **Modificar**: Actualizar, Mejorar, Refactorizar, Optimizar
- **Corregir**: Reparar, Corregir, Arreglar
- **Eliminar**: Remover, Quitar, Suprimir
- **Analizar**: Analizar, Procesar, Evaluar

### Ejemplos aplicados
```bash
git commit -m "Agregar análisis de sitios de restricción"

git commit -m "Actualizar script de búsqueda

- Optimizar iteración de enzimas
- Validación de entrada mejorada"

git commit -m "Reparar formato FASTA en secuencias"
```

---

## Deshacer Cambios

### Descartar cambios no preparados
```bash
git checkout -- archivo.txt
```

**Advertencia**: Operación destructiva, no se puede recuperar.

### Deshacer commit preservando cambios
```bash
git reset --soft HEAD~1
```

**Argumento `--soft`**: Mantiene cambios en área de preparación  
**Referencia `HEAD~1`**: Commit anterior al actual

### Deshacer commit descartando cambios
```bash
git reset --hard HEAD~1
```

**Argumento `--hard`**: Descarta todos los cambios

Para más información:
```bash
git reset --help
```

---

## Ramas (Branches)

Rama: puntero movible a commit específico, permite desarrollo paralelo sin afectar rama principal.

Ver ramas:
```bash
git branch
```

Crear rama:
```bash
git branch nombre_rama
```

Cambiar a rama (forma clásica):
```bash
git checkout nombre_rama
```

Cambiar a rama (forma moderna):
```bash
git switch nombre_rama
```

Crear y cambiar en un comando:
```bash
git checkout -b nombre_rama
```

---

## Fusionar Ramas

Cuando cambios en rama feature están completos y probados:
```bash
git checkout main
git merge nombre_rama
```

**Función**: Integrar cambios de rama especificada en rama actual

Visualizar diferencias antes de fusionar:
```bash
git diff main nombre_rama
```

---

## Repositorio Remoto (GitHub)

Para compartir repositorio en línea:

1. Crear repositorio en https://github.com (sin inicializar)
2. Conectar repositorio local:
   ```bash
   git remote add origin https://github.com/usuario/reponame.git
   ```

3. Enviar código:
   ```bash
   git push -u origin main
   ```

4. Clonar repositorio existente:
   ```bash
   git clone https://github.com/usuario/reponame.git
   cd reponame
   ```

   **Comando `git clone`**: Descargar repositorio remoto y crear copia local

---

## Glosario

| Término | Definición |
|---------|-----------|
| **Repository** | Estructura conteniendo código, historial, metadatos |
| **Commit** | Snapshot atómico de cambios con SHA-1 |
| **Staging Area** | Zona intermedia antes de registrar commit |
| **Branch** | Puntero a commit, permite desarrollo paralelo |
| **HEAD** | Referencia a commit actual |
| **Merge** | Integración de cambios entre ramas |
| **Diff** | Visualización de cambios línea por línea |
| **Remote** | Repositorio remoto (servidor como GitHub) |

---

## Ejercicio Práctico

1. Crear repositorio:
   ```bash
   mkdir proyecto_synbio
   cd proyecto_synbio
   git init
   ```

2. Crear archivo:
   ```bash
   echo "Análisis de biología sintética" > README.md
   ```

3. Verificar estado:
   ```bash
   git status
   ```

4. Preparar y registrar:
   ```bash
   git add README.md
   git commit -m "Inicializar repositorio con descripción"
   ```

5. Crear segundo archivo:
   ```bash
   echo "Vector: pUC19" > vectores.txt
   echo "Enzimas: EcoRI, BamHI" >> vectores.txt
   ```

6. Visualizar cambios:
   ```bash
   git diff
   ```

7. Registrar:
   ```bash
   git add vectores.txt
   git commit -m "Agregar información de vectores plasmídicos"
   ```

8. Consultar historial:
   ```bash
   git log --oneline
   ```

9. Crear rama para experimento:
   ```bash
   git checkout -b experimento_1
   ```

10. Realizar cambios:
    ```bash
    echo "Ensayo: Vector + inserto" >> vectores.txt
    git commit -am "Documentar ensayo clonación"
    ```

11. Retornar a rama principal:
    ```bash
    git checkout main
    ```

12. Ver diferencias:
    ```bash
    git diff main experimento_1
    ```

---

## Siguiente Paso

Avanza a [Lección 1: Preparación del Entorno](01_preparacion.md) e implementa control de versiones desde el inicio del proyecto.
