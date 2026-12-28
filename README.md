<div align="center">

<img src="assets/banner.svg" alt="Licenciatura en Sistemas y Analista Programador Universitario, Informática, UNLP" width="100%">

[![Último commit](https://img.shields.io/github/last-commit/LRondinelli04/Licenciatura-en-Sistemas_APU?label=%C3%BAltimo%20commit&color=12263f)](https://github.com/LRondinelli04/Licenciatura-en-Sistemas_APU/commits/main)
[![Tamaño](https://img.shields.io/github/repo-size/LRondinelli04/Licenciatura-en-Sistemas_APU?label=tama%C3%B1o&color=12263f)](https://github.com/LRondinelli04/Licenciatura-en-Sistemas_APU)
![Plan 2021](https://img.shields.io/badge/plan-2021-f2b84b)
![Material no oficial](https://img.shields.io/badge/material-no%20oficial-5fb3c9)

**[Primer año](#primer-año) · [Segundo año](#segundo-año) · [Tercer año](#tercer-año) · [Cómo usarlo](#cómo-usar-el-repositorio) · [Fuentes](#fuentes-y-créditos)**

</div>

---

Acá reúno el material de mi cursada de la **Licenciatura en Sistemas** y de **Analista Programador Universitario (APU)** en la Facultad de Informática de la UNLP: teorías, prácticas, parciales, resoluciones y machetes, ordenados por año, semestre y materia.

> [!IMPORTANT]
> Es un repositorio personal, **sin relación oficial con la facultad ni con las cátedras**. Las resoluciones no son oficiales y pueden tener errores: usalas para comparar, no como respuesta correcta.

## Materias

✅ completo o casi completo · 🟡 parcial · — no hay

### Primer año

| Semestre | Materia | Teorías | Prácticas | Parciales | Resoluciones | Machete |
|:--:|---|:--:|:--:|:--:|:--:|:--:|
| 1° | **[Conceptos de Algoritmos, Datos y Programas](Primer_A%C3%B1o/Primer_Semestre/CADP/README.md)** | 🟡 | — | — | — | — |
| 1° | **[Organización de Computadoras](Primer_A%C3%B1o/Primer_Semestre/Organizacion_de_Computadoras/README.md)** | ✅ | — | 🟡 | — | — |
| 2° | **[Taller de Programación](Primer_A%C3%B1o/Segundo_Semestre/Taller_de_Programacion/README.md)** | 🟡 | 🟡 | 🟡 | 🟡 | — |

### Segundo año

| Semestre | Materia | Teorías | Prácticas | Parciales | Resoluciones | Machete |
|:--:|---|:--:|:--:|:--:|:--:|:--:|
| 1° | **[Algoritmos y Estructuras de Datos](Segundo_A%C3%B1o/Primer_Semestre/AyED/README.md)** | — | 🟡 | ✅ | 🟡 | — |
| 1° | **[Fundamentos de Organización de Datos](Segundo_A%C3%B1o/Primer_Semestre/FOD/README.md)** | 🟡 | 🟡 | ✅ | 🟡 | — |
| 1° | **[Seminario de Lenguajes (JavaScript)](Segundo_A%C3%B1o/Primer_Semestre/Seminario_de_Lenguajes_JS/README.md)** | ✅ | — | — | ✅ | — |
| 2° | **[Diseño de Bases de Datos](Segundo_A%C3%B1o/Segundo_Semestre/DBD/README.md)** | — | 🟡 | — | 🟡 | — |
| 2° | **[Introducción a los Sistemas Operativos](Segundo_A%C3%B1o/Segundo_Semestre/ISO/README.md)** | ✅ | ✅ | ✅ | 🟡 | ✅ |
| 2° | **[Ingeniería de Software 1](Segundo_A%C3%B1o/Segundo_Semestre/Ingenieria_de_Software_1/README.md)** | 🟡 | 🟡 | 🟡 | 🟡 | — |
| 2° | **[Orientación a Objetos 1](Segundo_A%C3%B1o/Segundo_Semestre/OO1/README.md)** | ✅ | 🟡 | ✅ | 🟡 | — |

### Tercer año

| Semestre | Materia | Teorías | Prácticas | Parciales | Resoluciones | Machete |
|:--:|---|:--:|:--:|:--:|:--:|:--:|
| 1° | **[Matemática 3](Tercer_A%C3%B1o/Primer_Semestre/Matematica_III/README.md)** | ✅ | ✅ | 🟡 | — | 🟡 |
| 2° | **[Bases de Datos 1](Tercer_A%C3%B1o/Segundo_Semestre/BD1/README.md)** | ✅ | ✅ | ✅ | 🟡 | ✅ |

Los nombres y la ubicación de las materias siguen el [Plan 2021](https://www.info.unlp.edu.ar/licenciatura-en-sistemas-plan-2021/). Si cursás con el [Plan 2027](https://www.info.unlp.edu.ar/licenciatura-en-sistemas-plan-2027/), algunas cambian de nombre o de contenido.

## Cómo usar el repositorio

Entrá a una materia desde las tablas: cada una tiene su README con el contenido, los enlaces y las fuentes. La mayoría sigue este esquema:

```text
Materia/
├── README.md        Contenido, temas y fuentes
├── Teorias/         Diapositivas y apuntes
├── Practicas/       Una carpeta por práctica: enunciado y resolución
├── Parciales/       Enunciados y resoluciones
└── Machetes/        Resúmenes para el parcial
```

Para descargar una sola materia sin bajar todo el repositorio:

```bash
git clone --filter=blob:none --sparse https://github.com/LRondinelli04/Licenciatura-en-Sistemas_APU.git
cd Licenciatura-en-Sistemas_APU
git sparse-checkout set Tercer_Año/Segundo_Semestre/BD1
```

## Lenguajes y herramientas

![Pascal](https://img.shields.io/badge/Pascal-12263f?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-12263f?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-12263f?style=for-the-badge&logo=javascript)
![Node.js](https://img.shields.io/badge/Node.js-12263f?style=for-the-badge&logo=nodedotjs)
![HTML y CSS](https://img.shields.io/badge/HTML%20y%20CSS-12263f?style=for-the-badge&logo=html5)
![MySQL](https://img.shields.io/badge/MySQL-12263f?style=for-the-badge&logo=mysql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-12263f?style=for-the-badge&logo=gnubash)

## Fuentes y créditos

- **Teorías, enunciados y explicaciones:** pertenecen a las cátedras de la Facultad de Informática de la UNLP y a sus autores. Se comparten con fines de estudio.
- **Parciales de otros años:** compartidos entre estudiantes. Cada README detalla de dónde salen.
- **Resoluciones, código y machetes:** elaboración propia, salvo donde se indique lo contrario.

¿Encontraste un error, falta un crédito o querés que se quite algo tuyo? [Abrí un issue](https://github.com/LRondinelli04/Licenciatura-en-Sistemas_APU/issues).
