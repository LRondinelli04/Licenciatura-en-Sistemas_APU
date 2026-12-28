# Fundamentos de Organización de Datos (FOD)

[🏠 Inicio](../../../README.md) · [📁 Segundo año](../../README.md)

Material de la materia **Fundamentos de Organización de Datos (FOD)**, del primer semestre de segundo año de la carrera, en la Facultad de Informática de la UNLP. Las resoluciones están en Pascal.

---

## Contenido de la carpeta

| Carpeta / archivo | Descripción |
|-------------------|-------------|
| [`Teorias/`](Teorias/) | Diapositivas de las clases teóricas 1 y 2. |
| [`Explicaciones/`](Explicaciones/) | Explicaciones de práctica 1 a 6, de archivos a bajas. |
| [`Practicas/`](Practicas/) | Una carpeta por práctica, con el enunciado y los ejercicios resueltos. |
| [`Parciales/`](Parciales/) | Siete parciales de archivos, con enunciado y resolución. |
| [`Ejemplos/`](Ejemplos/) | Ejemplo de merge en Pascal. |

---

## Prácticas

1. [**Archivos**](Practicas/Practica1_Archivos): creación, consulta y mantenimiento de archivos secuenciales.
2. [**Algorítmica clásica**](Practicas/Practica2_Algoritmica_Clasica): maestro-detalle, corte de control y merge.
3. [**Bajas**](Practicas/Practica3_Bajas): bajas lógicas y físicas en archivos.

---

## Parciales

| Parcial | Enunciado |
|---|---|
| [Parcial 1](Parciales/Parcial1) | [Ver](Parciales/Parcial1/Enunciado.png) |
| [Parcial 2 (préstamos)](Parciales/Parcial2) | [Ver](Parciales/Parcial2/Enunciado%20-%201.jpeg) · [parte 2](Parciales/Parcial2/Enunciado%20-%202.jpeg) |
| [Parcial 3 (dengue)](Parciales/Parcial3) | [Ver](Parciales/Parcial3/Parcial.jpeg) |
| [Parcial 4 (supermercado, 1ra fecha 2023)](Parciales/Parcial4) | [Ver](Parciales/Parcial4/Parcial%20FOD%20Fecha1%202023.pdf) |
| [Parcial 5 (fútbol, 04-07-2023)](Parciales/Parcial5) | [Ver](Parciales/Parcial5/parcial%204-07-23.jpeg) |
| [Parcial 6 (golosinas, 3ra fecha 2023)](Parciales/Parcial6) | [Ver](Parciales/Parcial6/Fod%202023%20-%203ra%20fecha.pdf) |
| [Parcial 7 (administrador, 2017)](Parciales/Parcial7) | [Ver](Parciales/Parcial7/FOD%202017a.pdf) |

---

<details>
<summary><b>Programa oficial de la materia</b> (correlativas, objetivos, contenidos y bibliografía)</summary>

### Información general

- **Carreras/Planes:** Licenciatura en Informática (2021/2015), Licenciatura en Sistemas (2021/2015), Analista Programador Universitario (2021), Analista en TICs (2021/2017)
- **Año:** 2°
- **Régimen de cursada:** Semestral
- **Carácter:** Obligatoria
- **Correlativas:** Taller de Programación

### Fundamentación

La materia introduce los conceptos de **estructuras de datos residentes en memoria externa**, como archivos, sistemas de archivos y bases de datos relacionales. Se estudian las técnicas de organización de archivos más usuales en la manipulación de bases de datos. El alumno desarrolla trabajos de programación y experimentales para comprender y analizar las técnicas de organización de datos.

### Objetivos generales

1. Introducir conceptos de estructuras de datos en memoria externa (archivos, sistemas de archivos, bases de datos relacionales).
2. Estudiar técnicas de organización de archivos para la manipulación eficiente de datos.
3. Desarrollar habilidades prácticas mediante trabajos de programación y experimentación.
4. Escoger patrones de solución, algoritmos y estructuras de datos adecuados para problemas concretos.

### Resultados de aprendizaje

- Seleccionar patrones de solución, algoritmos y estructuras de datos apropiados.
- Elegir y utilizar modelos de proceso, entornos de programación y técnicas de gestión de datos en proyectos tradicionales y emergentes.

### Competencias

- CGT1: Identificar, formular y resolver problemas de Informática.
- LI-CE4, LS-CE1: Planificar, dirigir, realizar y/o evaluar proyectos de relevamiento, especificación, diseño, implementación, prueba, verificación, validación, mantenimiento y control de calidad de sistemas de software/sistemas de información, con capacidad de incorporar tecnologías emergentes. Análisis, diseño y evaluación de interfaces humano-computador y computador-computador.

### Contenidos mínimos

- Archivos y sistemas de archivos
- Índices
- Árboles y árboles balanceados
- Dispersión (Hashing)

### Programa analítico

1. **Archivos**
   - Procesamiento secuencial, algorítmica clásica, creación y manipulación, merge, corte de control, ejercitación
2. **Archivos: eliminación y modificación**
   - Registros de longitud fija y variable, algoritmos de recuperación de espacio, búsqueda secuencial y binaria, clasificación de archivos
3. **Manejo de índices**
   - Clasificación de grandes archivos, índices para mejora de performance, índices completos y raleados, inconvenientes de índices clásicos
4. **Árboles balanceados**
   - Binario, AVL, B\*, B+, definición y características, operaciones de creación, inserción y borrado, comparación con otras estructuras, índices administrados como árboles, ventajas y desventajas
5. **Dispersión (Hashing)**
   - Algoritmos simples, funciones de dispersión, densidad de empaquetamiento, tratamiento de colisiones, saturación progresiva, encadenada, área de desborde, estudio numérico de saturación, hashing dinámico y extensible

### Bibliografía recomendada por la materia

- Bertone, Thomas. "Introducción a las Bases de Datos. Fundamentos y Diseño". Pearson Education, 2011.
- Date, C.J. "Introducción a los sistemas de Bases de Datos". Addison Wesley, 1994.
- Korth, Silberchatz. "Fundamentos de Bases de Datos". McGraw Hill, 1998.
- Folk, Zoellick. "Estructuras de Archivos. Un conjunto de herramientas conceptuales". Addison Wesley, 1992.
- Smith, Barnes. "Files & Databases: an introduction". 1994.

### Metodología de enseñanza

- Material teórico y explicaciones de práctica disponibles desde el primer día de clase (ppt con audio explicativo)
- Clases teóricas y prácticas presenciales semanales
- Desarrollo y consulta de ejercicios en clase
- Herramientas Ad Hoc: HEA (árboles B), e-Hash (dispersión de archivos)
- Asistencia mínima del 70% para rendir el parcial

</details>

---

## Fuentes

- Teorías, explicaciones y enunciados de práctica: cátedra de Fundamentos de Organización de Datos, Facultad de Informática, UNLP.
- Fotos y copias de parciales: compartidas entre estudiantes y agrupaciones. La marca de agua de cada imagen indica su origen, cuando lo tiene.
- Resoluciones: elaboración propia, no oficiales. Pueden tener errores.
