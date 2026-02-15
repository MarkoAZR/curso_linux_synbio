# Lección 1: Preparación del Entorno

## Objetivo
Estabelecer estructura de proyecto con control de versiones desde el inicio.

---

## Inicialización del Repositorio

### Opción A: Clonar repositorio existente
```bash
git clone https://github.com/usuario/curso_linux_synbio.git
cd curso_linux_synbio
```

**Función `git clone`**: Descargar repositorio remoto y crear copia local con historial completo.

### Opción B: Crear repositorio nuevo
```bash
mkdir proyecto_analisis
cd proyecto_analisis
git init
```

**Comando `mkdir`** (make directory): Crear directorio  
**Comando `git init`**: Inicializar repositorio local (crear directorio `.git/`)

---

## Estructura de Proyecto

Crear subdirectorio para trabajo individual:
```bash
mkdir trabajo_personal
cd trabajo_personal
```

Copiar archivos de datos:
```bash
cp ../data/vectores.fasta .
cp ../data/enzimas.txt .
```

**Comando `cp`** (copy): Copiar archivos  
**Operador `.`** (punto): Refiere a directorio actual (destino)  
**Operador `../`**: Accede al directorio padre

Verificar contenido:
```bash
ls
```

**Comando `ls`** (list): Listar archivos en directorio actual

Para más información sobre los archivos:
```bash
ls -lah
```

**Argumento `-l`** (long): Formato extendido  
**Argumento `-a`** (all): Incluir archivos ocultos  
**Argumento `-h`** (human-readable): Mostrar tamaños en formato legible (KB, MB)

---

## Registrar Estado Inicial con Git

Retornar al directorio raíz del proyecto:
```bash
cd ..
```

Verificar estado del repositorio:
```bash
git status
```

**Función**: Reportar archivos sin rastrear, cambios no preparados, cambios preparados.

Preparar cambios:
```bash
git add trabajo_personal/
```

**Función `git add`**: Transferir cambios al área de preparación (staging area)

Registrar commit:
```bash
git commit -m "Inicializar: crear estructura de proyecto y copiar datos"
```

**Función `git commit`**: Crear snapshot atómico del estado actual

Verificar historial:
```bash
git log --oneline
```

**Argumento `--oneline`**: Mostrar un commit por línea (formato compacto)

---

## Navegación de Directorios (Repaso)

Cambiar entre directorios:
```bash
cd trabajo_personal
cd ../
cd ../../
```

**`../`**: Acceso a directorio padre (sube un nivel)  
**`../../`**: Acceso dos niveles arriba

Ver ruta actual:
```bash
pwd
```

**Comando `pwd`** (print working directory): Mostrar ruta absoluta del directorio actual

Ir al directorio home:
```bash
cd ~
```

**`~`**: Refiere a directorio home del usuario actual

Retornar al directorio anterior visitado:
```bash
cd -
```

---

## Revisión de Contenido de Archivos

Ver primeras líneas de archivo:
```bash
head vectores.fasta
head -n 20 vectores.fasta
```

**Comando `head`**: Mostrar primeras líneas de archivo  
**Argumento `-n`**: Especificar número de líneas

Ver últimas líneas de archivo:
```bash
tail vectores.fasta
tail -n 5 vectores.fasta
```

**Comando `tail`**: Mostrar últimas líneas de archivo

Ver archivo completo:
```bash
cat vectores.fasta
```

**Comando `cat`** (concatenate): Mostrar contenido de archivo(s)

Contar líneas:
```bash
wc -l vectores.fasta
```

**Comando `wc`** (word count): Contar líneas, palabras, caracteres  
**Argumento `-l`**: Mostrar solo número de líneas

Para documentación de cada comando:
```bash
head --help
tail --help
wc --help
```

---

## Ejercicio Práctico

1. Crear directorio de trabajo:
   ```bash
   mkdir mi_analisis
   cd mi_analisis
   ```

2. Copiar datos necesarios:
   ```bash
   cp ../data/vectores.fasta .
   cp ../data/enzimas.txt .
   ls
   ```

3. Inspeccionar archivos:
   ```bash
   wc -l vectores.fasta
   head vectores.fasta
   cat enzimas.txt
   ```

4. Retornar y registrar con Git:
   ```bash
   cd ..
   git add mi_analisis/
   git commit -m "Agregar datos para análisis de restricción"
   ```

5. Verificar historial:
   ```bash
   git log --oneline
   ```

---

## Siguiente Paso

Avanza a [Lección 2: Inspección de Vectores](02_inspeccion.md) e implementa comandos para análisis de datos bioinformáticos.
