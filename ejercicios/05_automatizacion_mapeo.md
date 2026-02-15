# Lección 5: Automatización - El Poder de los Scripts

## Objetivo
Automatizar análisis repetitivos mediante scripts de Bash que ejecuten múltiples comandos de forma coordinada.

---

## Concepto Fundamental

**Script**: Archivo de texto que contiene secuencia de comandos ejecutables. Permite:
- Reproducibilidad: ejecutar mismo análisis múltiples veces
- Automatización: procesar múltiples archivos sin intervención manual
- Dokumentación: registrar exactamente qué pasos se ejecutaron
- Paralelización: ejecutar parte de análisis en segundo plano

---

## Crear Script Simple

### Crear archivo de script:
```bash
cd trabajo_personal
nano buscador.sh
```

**Comando `nano`**: Editor de texto de línea de comandos  
(Si no está disponible: `touch buscador.sh` y editar en editor gráfico)

### Contenido del script:
```bash
#!/bin/bash

# Script para búsqueda de sitios de restricción
# Autor: Tu Nombre
# Fecha: 2026-02-15

echo "Iniciando análisis de restricción"
echo "=================================="

ARCHIVO="vectores.fasta"
SITIO="GAATTC"

echo "Buscando sitio $SITIO en $ARCHIVO"
echo ""

# Mostrar líneas que contienen sitio
grep -B 1 "$SITIO" "$ARCHIVO"

echo ""
echo "Total de coincidencias: $(grep -c "$SITIO" "$ARCHIVO")"
echo "Análisis completado"
```

**Primera línea `#!/bin/bash`**: Shebang - especifica intérprete a usar

### Salvar y salir (en nano):
```
Ctrl+O  (guardar)
Enter   (confirmar)
Ctrl+X  (salir)
```

### Ejecutar script:
```bash
bash buscador.sh
```

**Comando `bash`**: Ejecutar archivo como script Bash

---

## Script Parametrizado

Permitir que usuario especifique sitio a buscar:

```bash
nano buscador_parametrizado.sh
```

Contenido:
```bash
#!/bin/bash

# Script parametrizado para búsqueda de restricción
# Uso: bash buscador_parametrizado.sh SECUENCIA ARCHIVO

if [ $# -ne 2 ]; then
    echo "Error: faltan argumentos"
    echo "Uso: bash $0 SECUENCIA ARCHIVO"
    exit 1
fi

SECUENCIA=$1
ARCHIVO=$2

echo "Buscando $SECUENCIA en $ARCHIVO"
echo "Total coincidencias: $(grep -c "$SECUENCIA" "$ARCHIVO")"
grep -B 1 "$SECUENCIA" "$ARCHIVO"
```

**Sintaxis `$#`**: Número de argumentos pasados  
**Sintaxis `$1`, `$2`**: Primer y segundo argumento  
**Comando `if [ ... ]; then`**: Estructura condicional

Ejecutar:
```bash
bash buscador_parametrizado.sh "GAATTC" vectores.fasta
bash buscador_parametrizado.sh "GGATCC" vectores.fasta
```

---

## Script Iterativo

Procesar múltiples enzimas desde archivo de referencia:

```bash
nano multibuscador.sh
```

Contenido:
```bash
#!/bin/bash

# Script para análisis de múltiples sitios de restricción
# Lee enzimas desde archivo y busca en múltiples vectores

VECTOR="vectores.fasta"
ENZIMAS="../data/enzimas.txt"

echo "Reporte de Sitios de Restricción"
echo "=================================="
echo ""

# Leer archivo línea por línea
while read linea; do
    # Saltar líneas vacías
    [ -z "$linea" ] && continue
    
    # Extraer nombre y secuencia (formato: NOMBRE SECUENCIA)
    NOMBRE=$(echo "$linea" | awk '{print $1}')
    SECUENCIA=$(echo "$linea" | awk '{print $2}')
    
    echo "Enzima: $NOMBRE"
    echo "Sitio: $SECUENCIA"
    
    # Contar coincidencias
    CONTEO=$(grep -c "$SECUENCIA" "$VECTOR")
    echo "Total encontrado: $CONTEO"
    echo "---"
    
done < "$ENZIMAS"

echo "Análisis completado"
```

**Comando `while read linea; do ... done < archivo`**: Loop iterativo sobre líneas de archivo  
**Comando `awk`**: Procesar campos de texto (extrae columnas)

Ejecutar:
```bash
bash multibuscador.sh
```

---

## Mejoras Prácticas

### Agregar validación:
```bash
#!/bin/bash

set -e  # Salir si hay error
set -u  # Error si variable no definida

if [ ! -f "$VECTOR" ]; then
    echo "Error: archivo $VECTOR no existe"
    exit 1
fi

# ... resto del script
```

**Opción `set -e`**: Detener ejecución si un comando falla  
**Opción `set -u`**: Error si se referencia variable indefinida

### Capturar errores:
```bash
RESULTADO=$(grep "$SITIO" "$VECTOR" 2>/dev/null)

if [ $? -eq 0 ]; then
    echo "Búsqueda exitosa"
else
    echo "Patrón no encontrado"
fi
```

**Variable `$?`**: Código de salida del último comando

---

## Análisis Completo

Crear script que combine todas las operaciones:

```bash
nano analisis_completo.sh
```

```bash
#!/bin/bash

# Análisis integral de secuencias
# 1. Limpia formatos
# 2. Busca sitios de restricción
# 3. Genera reportes

ENTRADA="../data/insertos.fasta"
SALIDA_DIR="resultados"

mkdir -p "$SALIDA_DIR"

# Limpiar formato
echo "Limpiando formato FASTA..."
cat "$ENTRADA" | tr 'a-z' 'A-Z' > "$SALIDA_DIR/insertos_limpios.fasta"

# Extraer IDs
echo "Extrayendo identificadores..."
grep ">" "$SALIDA_DIR/insertos_limpios.fasta" | tr -d ">" > "$SALIDA_DIR/genes.txt"

# Búsqueda de restricción
echo "Buscando sitios de restricción..."
while read gen; do
    grep -c "GAATTC" "$SALIDA_DIR/insertos_limpios.fasta" >> "$SALIDA_DIR/restriccion.txt"
done < "$SALIDA_DIR/genes.txt"

echo "Análisis completado. Resultados en $SALIDA_DIR/"
```

---

## 💾 Registrar Scripts con Git

```bash
cd ..
git add trabajo_personal/
git commit -m "Agregar scripts de automatización

- buscador.sh: búsqueda simple de sitio específico
- buscador_parametrizado.sh: búsqueda parametrizada
- multibuscador.sh: análisis de múltiples enzimas
- analisis_completo.sh: pipeline completo"

git log --oneline
```

---

## Conclusión

Has completado el taller de bioinformática computacional. Dominas:
- ✅ Navegación y manipulación de sistema de archivos
- ✅ Inspección y procesamiento de datos bioinformáticos  
- ✅ Búsqueda de patrones biológicos
- ✅ Transformación de secuencias
- ✅ Automatización de análisis
- ✅ Control de versiones para reproducibilidad

---

## Próximos Pasos Sugeridos

1. **Ampliar herramientas**:
   - Lenguajes de programación: Python, Perl
   - Herramientas especializadas: BLAST, samtools, bedtools
   - Gestores de workflows: Snakemake, Nextflow

2. **Técnicas avanzadas**:
   - Expresiones regulares complejas (regex)
   - Procesamiento de datos masivos (Big Data)
   - Integración con bases de datos biológicas

3. **Colaboración científica**:
   - Publicar scripts en GitHub
   - Documentación y versionado
   - Contribuir a proyectos open-source

---

## Recursos Adicionales

Contactar documentación:
```bash
man bash
bash --help
man grep
man awk
```

Comunidades:
- Stack Exchange (bioinformatics)
- GitHub (repositorios de ejemplos)
- BioConda (distribución de software bioinformático)
