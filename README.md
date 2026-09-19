# Laboratorio 2: Visualización de Datos 📊 — Loompy

**Cátedra:** Ciencia de Datos 2026  
**Libro base:** Wilke, Claus O. (2019). *Fundamentals of Data Visualization: A Primer on Making Informative and Compelling Figures*. O'Reilly Media.  
**Tema asignado:** **Chapter 6. Visualizing Amounts**

> *"Un gráfico no miente por lo que muestra, sino por lo que te deja creer."* — alguien que perdió una discusión con un eje truncado.

---

## 📌 Datos del equipo

- **Equipo:** `Loompy`
- **Capítulo asignado:** `Chapter 6: Visualizing Amounts` (Claus O. Wilke)
- **Integrantes (6):**
  1. **Castro, Mauricio Nicolás**
  2. **Lopez Gutierrez, Daniel Benjamin**
  3. **López, Tomas Agustin**
  4. **Martínez, Agustín Francisco**
  5. **Peralta Ruiz, Nadine Andrea**
  6. **Sandoval, Matías**

---

## 🎯 Objetivos de aprendizaje del Lab 2

1. **Elegir la visualización adecuada** para representar magnitudes o montos asociados a categorías discretas en el dataset de Properati, justificando técnicamente la elección frente a alternativas.
2. **Diagnosticar figuras defectuosas con rigor conceptual**, aplicando la taxonomía de Wilke para identificar fallas estéticas, perceptivas y matemáticas:
   - **Ideal:** Visualización clara, estéticamente cuidada, eficiente perceptualmente y veraz.
   - **Ugly (Fea):** Estéticamente descuidada o incómoda (mala tipografía, colores estridentes, etiquetas rotadas innecesariamente, saturación visual), pero técnicamente correcta y sin falsear la información.
   - **Bad (Mala):** Diseño confuso o perceptivamente deficiente que entorpece la lectura o comparación (ej. barras agrupadas caóticas, sobrecarga cognitiva, orden alfabético arbitrario sin sentido analítico).
   - **Wrong (Engañosa / Incorrecta):** Matemáticamente errónea o distorsionada, llevando a conclusiones falsas (ej. barras con eje truncado que no inician en cero, apilamiento de magnitudes no aditivas, escalas inconsistentes).
3. **Comunicar un hallazgo visual con impacto** y conducir una dinámica de exposición interactiva donde la clase diagnostique a ciegas cada versión.

---

## 📚 Marco Teórico: Capítulo 6 de Wilke (*Visualizing Amounts*)

El capítulo aborda cómo representar la magnitud o cantidad de un conjunto de valores numéricos asociados a categorías discretas (ej. volumen de ventas por categoría, precio promedio por barrio, superficie por tipo de propiedad):

### 1. Concepto General de Montos
- **Definición:** Relación entre una variable cuantitativa (continua o discreta) y una o más variables cualitativas (categóricas).
- **Técnicas principales:** Gráficos de barras (*bar plots*) simples, agrupados y apilados; gráficos de puntos (*dot plots* / *Cleveland dot plots*) y mapas de calor (*heatmaps*).

### 2. Gráficos de Barras (*Bar Plots*)
- **Estructura e inicio en cero:** Toda barra **debe iniciar estrictamente en cero**, dado que la longitud visual codifica la magnitud. Truncar el eje en una barra distorsiona la proporción visual y es considerado **Wrong**.
- **Etiquetas largas y orientación:** Las barras verticales con nombres largos obligan a rotar textos a 45° o 90°, lo cual genera incomodidad de lectura (**Ugly**). La solución canónica es usar **barras horizontales** invirtiendo los ejes $x$ e $y$.
- **Criterios de ordenamiento (*Bar Order*):**
  - *Categorías sin orden inherente:* Deben ordenarse de forma descendente o ascendente según el monto. Un orden alfabético o arbitrario dificulta la comparación y suele constituir una práctica **Bad**.
  - *Factores ordenados (Ordered Factors):* Si la categoría tiene un orden natural (ej. rangos de edad, meses, niveles educativos), se debe respetar dicho orden secuencial.

### 3. Barras Agrupadas y Apiladas (*Grouped and Stacked Bars*)
- **Barras agrupadas (*Grouped Bars*):** Permiten evaluar una variable cuantitativa frente a dos variables categóricas simultáneamente. Sin embargo, cuando hay muchas categorías, la comparación entre subgrupos se vuelve compleja (**Bad**).
- **Small Multiples (Facetado):** Alternativa recomendada por Wilke: dividir los datos en múltiples paneles simples para evitar sobrecarga de colores y fatiga cognitiva.
- **Barras apiladas (*Stacked Bars*):** Válidas **únicamente cuando la suma de las partes representa un total cuantitativo real y con sentido físico/aditivo** (ej. total de unidades, superficie cubierta + descubierta). Es **Wrong** apilar promedios, tasas o porcentajes independientes cuya suma no tenga sentido real.

### 4. Gráficos de Puntos (*Dot Plots*) y Mapas de Calor (*Heatmaps*)
- **Gráficos de puntos (*Cleveland Dot Plots*):**
  - Cuando los valores cuantitativos son muy altos y varían en un rango estrecho, las barras resultan ineficientes (el espacio visual se desperdicia en la longitud común de las barras).
  - El punto codifica por **posición** (no por longitud), lo que permite acotar el eje al rango de variación relevante sin distorsionar la percepción. Deben ordenarse por magnitud.
- **Mapas de calor (*Heatmaps*):**
  - Mapean montos a una **escala de colores continua o secuencial** en dos dimensiones categóricas amplias.
  - Ideales para identificar patrones macro y tendencias globales, aunque sacrifican la precisión de lectura de valores puntuales individuales.
  - El ordenamiento de filas y columnas es crucial para la narrativa visual.

---

## 👥 División de Tareas entre los 6 Integrantes

Para garantizar que todos participen de manera equitativa y cubran los requerimientos de la cátedra (notebook de limpieza, notebook principal con cuartetos **Ideal / Ugly / Bad / Wrong**, informe en README y exposición en clase), el trabajo se distribuye de la siguiente forma

| Integrante | Rol / Eje Temático|
|---|---|
| **Castro, Mauricio Nicolás** | **Pipeline & Limpieza de Datos** |
| **Sandoval, Matías** | **Gráficos de Barras Simples (Eje Cero, Orientación y Ordenamiento)** |
| **López, Tomas Agustin** | **Barras Agrupadas vs. Small Multiples** |
| **Martínez, Agustín Francisco** | **Barras Apiladas (Composición y Validez Aditiva)** |
| **Peralta Ruiz, Nadine Andrea** | **Gráficos de Puntos (Cleveland Dot Plots)** |
| **Lopez Gutierrez, Daniel Benjamin** | **Mapas de Calor (Heatmaps) & Coordinación de Exposición** |


## 🗂️ Dataset y Preparación de Datos

- **Fuente:** [Properati Argentina Dataset](https://www.kaggle.com/datasets/alejandroczernikier/properati-argentina-dataset) (Kaggle).
- **Enfoque de trabajo:** Se reutiliza el conocimiento y recorte del Lab 1 (inmuebles en Argentina/CABA, operaciones de venta/alquiler, variables de precio, superficie y ubicación).
- **Procesamiento:** Toda la limpieza previa y cálculo de agregaciones necesarias para representar montos se documenta paso a paso en `notebooks/01_limpieza.ipynb`.

---

## 🎤 Dinámica de Exposición en Clase (10 minutos)

1. **Presentación a ciegas:** Se proyectan las 4 versiones de una figura (A, B, C, D) sin indicar cuál es cuál.
2. **Votación de la clase:** La clase debate y vota cuál corresponde a **Ideal**, **Ugly**, **Bad** y **Wrong**.
3. **Defensa y argumentación:** El equipo explica la justificación teórica basada en Wilke: qué regla de percepción se violó, por qué un gráfico es estéticamente deficiente (*ugly*) sin ser erróneo, o por qué otro directamente miente (*wrong*).

---

## ▶️ Cómo ejecutar el proyecto

1. Clonar el repositorio y posicionarse en la raíz:
   ```bash
   git clone <url-del-repo>
   cd lab2-loompy
   ```
2. Crear y activar un entorno virtual:
   ```bash
   python -m venv .venv
   # En Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # En Linux/macOS:
   source .venv/bin/activate
   ```
3. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
4. Abrir Jupyter Lab o Notebook:
   ```bash
   jupyter lab
   ```
5. Ejecutar primero `notebooks/01_limpieza.ipynb` y luego `notebooks/02_visualizaciones.ipynb`.

---

## 📋 Checklist de Entrega

- [ ] `01_limpieza.ipynb` documenta todas las decisiones y filtros sobre Properati.
- [ ] `02_visualizaciones.ipynb` contiene los casos seleccionados con sus cuatro variantes (**Ideal**, **Ugly**, **Bad**, **Wrong**) y explicaciones.
- [ ] No hay código ni salidas redundantes; celdas limpias y reproducibles de punta a punta (`Run All`).
- [ ] README completo actuando como informe técnico del lab.
- [ ] Tag de entrega creado en Git antes de la fecha límite (martes 22/09, 18:00 hs).

---

## 🙌 Referencias

- Wilke, C. O. (2019). *Fundamentals of Data Visualization*. O'Reilly Media. Versión web: [clauswilke.com/dataviz](https://clauswilke.com/dataviz/)
  - Capítulo 6: *Visualizing Amounts*.
  - Capítulos 1 a 5: *Aesthetics, Coordinate Systems, Color Scales, Directory of Visualizations*.
- McKinney, W. *Python for Data Analysis, 3rd Ed.*
- Documentación de [matplotlib](https://matplotlib.org/) y [seaborn](https://seaborn.pydata.org/).

