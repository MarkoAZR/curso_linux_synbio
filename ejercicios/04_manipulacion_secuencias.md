# Lección 4: Manipulación de Secuencias

## Objetivo
Aplicar transformaciones a secuencias biológicas (cambios de caso, inversión, complementación) mediante herramientas de procesamiento de texto.

---

## Operaciones Básicas

### Cambiar mayúsculas a minúsculas y viceversa
```bash
cd trabajo_personal
cat ../data/insertos.fasta | tr 'a-z' 'A-Z' > insertos_mayusculas.fasta
```

**Comando `tr`** (translate): Transliterar caracteres  
**Sintaxis**: `tr 'conjunto_origen' 'conjunto_destino'`  
**Operador `>`**: Redirigir salida a nuevo archivo

Verificar resultado:
```bash
head insertos_mayusculas.fasta
```

### Operación inversa (mayúsculas a minúsculas)
```bash
tr 'A-Z' 'a-z' < insertos.fasta > insertos_minusculas.fasta
```

**Operador `<`**: Redirigir entrada desde archivo (alternativa a pipe)

---

## Secuencias Complementarias

### Extraer primera secuencia:
```bash
head -n 2 insertos_mayusculas.fasta | tail -n 1 > seq_temp.txt
cat seq_temp.txt
```

**Combinación de `head` y `tail`**: Extraer línea específica

### Invertir secuencia:
```bash
cat seq_temp.txt | rev > seq_invertida.txt
cat seq_invertida.txt
```

**Comando `rev`** (reverse): Invertir orden de caracteres en línea

### Complementar secuencia (A↔T, G↔C):
```bash
cat seq_invertida.txt | tr 'ATGC' 'TAGC'
```

**Función**: Transliterar bases nucleotídicas según complementariedad Watson-Crick

### Complemento inverso completo:
```bash
cat seq_temp.txt | rev | tr 'ATGC' 'TAGC'
```

Capturar resultado:
```bash
cat seq_temp.txt | rev | tr 'ATGC' 'TAGC' > seq_rev_comp.txt
cat seq_rev_comp.txt
```

---

## Procesamiento de Encabezados FASTA

### Extraer solo identificadores:
```bash
grep ">" ../data/insertos.fasta
```

### Remover símbolo `>`:
```bash
grep ">" ../data/insertos.fasta | tr -d ">"
```

**Argumento `-d`** (delete): Eliminar caracteres especificados

### Convertir a mayúsculas:
```bash
grep ">" ../data/insertos.fasta | tr -d ">" | tr 'a-z' 'A-Z'
```

### Guardar lista de identificadores:
```bash
grep ">" ../data/insertos.fasta | tr -d ">" | tr 'a-z' 'A-Z' > lista_genes.txt
cat lista_genes.txt
```

---

## Procesamiento Avanzado con Pipes

Contar número de secuencias:
```bash
grep -c ">" ../data/insertos.fasta
```

Mostrar longitud de primera secuencia:
```bash
head -n 2 ../data/insertos.fasta | tail -n 1 | tr -d '\n' | wc -c
```

**Argumento `wc -c`**: Contar caracteres (bytes)

---

## Ejercicio Práctico

1. Crear versión limpia de archivo insertos:
   ```bash
   cat ../data/insertos.fasta | tr 'a-z' 'A-Z' > insertos_limpios.fasta
   ```

2. Extraer identificadores únicos:
   ```bash
   grep ">" insertos_limpios.fasta | tr -d ">" > genes.txt
   ```

3. Contar genes:
   ```bash
   wc -l genes.txt
   ```

4. Obtener complemento inverso de primer gen:
   ```bash
   head -n 2 insertos_limpios.fasta | tail -n 1 | rev | tr 'ATGC' 'TAGC'
   ```

---

## 💾 Registrar Progreso

```bash
cd ..
git add trabajo_personal/
git commit -m "Completar lección 4: manipulación y transformación de secuencias"
git log --oneline
```

---

## Siguiente Paso
Avanza a [Lección 5: Automatización - El Poder del Script](05_automatizacion_mapeo.md).
