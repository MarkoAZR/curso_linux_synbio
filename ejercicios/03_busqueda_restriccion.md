# Lección 3: Búsqueda de Sitios de Restricción

## Objetivo
Identificar presencia de secuencias de restricción enzimática en archivos FASTA mediante búsqueda de patrones.

## Herramientas

**`grep`**: Busca líneas que coincidan con patrón especificado. En análisis bioinformático se utiliza para localizar secuencias nucleotídicas específicas dentro de archivos de secuencias.

---

## Pasos

1.  Navegar al directorio de trabajo:
    ```bash
    cd trabajo_personal
    ```

2.  Buscar sitio de restricción específico:
    ```bash
    grep "GAATTC" vectores.fasta
    ```

    **Función**: Mostrar líneas que contienen patrón `GAATTC` (sitio de reconocimiento de EcoRI)

3.  Resaltar coincidencias encontradas:
    ```bash
    grep --color "GAATTC" vectores.fasta
    ```

    **Argumento `--color`**: Resaltar patrón encontrado (requiere terminal con soporte de color)

4.  Mostrar contexto alrededor de sitios encontrados:
    ```bash
    grep -B 1 "GAATTC" vectores.fasta
    grep -A 1 "GAATTC" vectores.fasta
    grep -B 1 -A 1 "GAATTC" vectores.fasta
    ```

    **Argumento `-B N`** (before): Mostrar N líneas previas a coincidencia  
    **Argumento `-A N`** (after): Mostrar N líneas posteriores a coincidencia  
    **Uso bioinformático**: Muestra encabezado FASTA junto a secuencia que contiene sitio

5.  Contar total de sitios encontrados:
    ```bash
    grep -c "GAATTC" vectores.fasta
    ```

    **Argumento `-c`** (count): Reportar cantidad de líneas con coincidencia

6.  Ejercicio práctico con enzima adicional:
    ```bash
    cat ../data/enzimas.txt
    grep -c "GCGGCCGC" vectores.fasta
    grep -B 1 "GCGGCCGC" vectores.fasta
    ```

    **Comando `cat`**: Mostrar contenido de archivo de referencia  
    **Patrón**: Búsqueda de sitio NotI

---

## Opciones Avanzadas

Obtener solo las secuencias (sin encabezados):
```bash
grep "GAATTC" vectores.fasta | grep -v "^>"
```

**Argumento `-v`** (invert): Mostrar líneas que NO contienen patrón  
**Patrón `^>`**: Expresión regular que busca `>` al inicio de línea

Buscar múltiples patrones:
```bash
grep -E "GAATTC|GGATCC" vectores.fasta
```

**Argumento `-E`**: Activar expresiones regulares extendidas  
**Patrón con `|`**: Operador OR en expresiones regulares

---

## 💾 Registrar Progreso

```bash
cd ..
git add trabajo_personal/
git commit -m "Completar lección 3: búsqueda de sitios de restricción"
git log --oneline
```

---

## Siguiente Paso
Avanza a [Lección 4: Manipulación de Secuencias](04_manipulacion_secuencias.md).
