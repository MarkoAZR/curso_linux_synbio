# Lección 2: Inspección de Vectores

## Objetivo
Desarrollar capacidad para caracterizar archivos de datos sin cargar completamente en memoria mediante herramientas de línea de comandos.

## Pasos

1.  Navegar al subdirectorio de trabajo personal:
    ```bash
    cd trabajo_personal
    ```

2.  Contar líneas del archivo:
    ```bash
    wc -l vectores.fasta
    ```

    **Comando `wc`** (word count): Contar líneas, palabras, caracteres  
    **Argumento `-l`**: Mostrar número de líneas

    **Nota**: Archivos FASTA contienen encabezados (líneas `>`) más secuencias distribuidas en múltiples líneas.

3.  Mostrar primeras líneas para examinar formato:
    ```bash
    head vectores.fasta
    head -n 20 vectores.fasta
    ```

    **Comando `head`**: Mostrar primeras líneas de archivo (por defecto 10)  
    **Argumento `-n`**: Especificar número de líneas

4.  Filtrar líneas que contienen patrón específico:
    ```bash
    grep ">" vectores.fasta
    ```

    **Comando `grep`**: Buscar líneas que contienen patrón (búsqueda de texto/regex)

5.  Contar coincidencias de patrón:
    ```bash
    grep -c ">" vectores.fasta
    ```

    **Argumento `-c`** (count): Mostrar número de líneas con patrón, no contenido
    
    Alternativa con pipe:
    ```bash
    grep ">" vectores.fasta | wc -l
    ```
    
    **Operador `|`** (pipe): Envía salida de comando anterior como entrada del siguiente

Para documentación de cualquier comando:
```bash
wc --help
head --help
grep --help
```

---

## 💾 Registrar Progreso con Git

```bash
cd ..
git status
git add trabajo_personal/
git commit -m "Completar lección 2: inspeccionar vectores FASTA"
git log --oneline
```

---

## Siguiente Paso
Avanza a [Lección 3: Búsqueda de Sitios de Restricción](03_busqueda_restriccion.md).
