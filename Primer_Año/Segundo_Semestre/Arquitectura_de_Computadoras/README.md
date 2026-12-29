# Arquitectura de Computadoras (AC)

[🏠 Inicio](../../../README.md) · [📁 Primer año](../../README.md)

Material de la materia **Arquitectura de Computadoras (AC)**, del segundo semestre de primer año de la carrera, en la Facultad de Informática de la UNLP. Las teorías y prácticas son de las cursadas 2024 y 2025, salvo las clases 8 y 9, que son de 2017.

Página oficial de la catedra: [Arquitectura de Computadoras](https://weblidi.info.unlp.edu.ar/catedras/arquitectura/index.php)
---

## Contenido de la carpeta

| Carpeta / archivo | Descripción |
|-------------------|-------------|
| [`Teorias/`](Teorias/) | Diapositivas de las clases 1 a 9 con sus anexos, numeradas en orden de clase, y seis [apuntes y guías](Teorias/Apuntes_de_catedra/) sobre interrupciones, MSX88, VonSim y MIPS64. |
| [`Practicas/`](Practicas/) | Una práctica por carpeta, con su enunciado, la explicación de la cátedra y una resolución no oficial. |
| [`Parciales/`](Parciales/) | Parciales, recuperatorios, exámenes teóricos cortos, promociones y repasos, separados por año (2012 a 2025) y una carpeta para los que no tienen año. Algunos incluyen respuestas de estudiantes. |
| [`Finales/`](Finales/) | Finales separados por año (2001 a 2025) y tres recopilaciones de preguntas. |
| [`Machetes/`](Machetes/) | Machete único: subrutinas, interrupciones, E/S, segmentación, RISC, memoria, superescalares, paralelismo y buses. |

---

## Temas de las clases

1. Subrutinas, pasaje de argumentos y pila. Anexo: máquinas de N direcciones.
2. Entrada y salida, DMA.
3. Interrupciones y PIC.
4. Memoria y caché. Anexo: buses.
5. Segmentación de cauce. Anexo: WinMIPS64.
6. Soluciones a atascos.
7. RISC.
8. Procesadores superescalares (versión 2017).
9. Procesamiento paralelo (versión 2017). Anexo: ejemplos comerciales.

---

## Trabajos prácticos

1. **[Subrutinas y pila](Practicas/Practica1_Subrutinas_y_Pila):** assembly en VonSim, pasaje de parámetros y pila.
2. **[Entrada/Salida](Practicas/Practica2_Entrada_Salida):** luces, llaves e impresora.
3. **[Interrupciones por hardware](Practicas/Practica3_Interrupciones_por_Hardware):** PIC, tecla F10 y timer.
4. **[Instrucciones y E/S en MIPS64](Practicas/Practica4_Instrucciones_y_ES):** set de instrucciones y E/S mapeada en memoria.
5. **[Pila y subrutinas en MIPS64](Practicas/Practica5_Pila_y_Subrutinas_MIPS):** convención de registros y anidamiento.
6. **[Cauce y atascos](Practicas/Practica6_Cauce_y_Atascos):** segmentación, tipos de atascos, forwarding, BTB y delay slot.

Los enunciados 1 a 3 son de 2025 y los 4 a 6, de 2024. Las explicaciones de las prácticas 2 a 6 son de 2020: tratan los mismos temas, pero con otra numeración. Las resoluciones son de 2024, por eso en las prácticas 1 a 3 pueden no coincidir con el enunciado.

---

## Temas que se repiten en los finales

| Unidad | Preguntas frecuentes |
|---|---|
| Subrutinas e interrupciones | Métodos de pasaje de argumentos, terminación de una subrutina y de un gestor, interrupciones múltiples, estructura del PIC |
| Entrada/Salida | Funciones de un módulo de E/S, E/S programada con espera de respuesta, DMA |
| Segmentación y RISC | Ventajas del cauce, causas de retardo, tratamiento de saltos, RISC frente a CISC |
| Memoria | Elementos de diseño de una caché, correspondencia, políticas de escritura, coherencia con DMA |
| Superescalares y paralelismo | De qué depende el paralelismo de la máquina, renombre de registros, MIMD, SMP y clusters |
| Buses | Elementos que caracterizan a un bus |

---

## Enlaces

- Simulador [VonSim](https://vonsim.github.io).
- [Videos de la materia en YouTube](https://www.youtube.com/watch?v=0xTpmqNXZj8&list=PL5dqmXOcJSUq5bps7kdn0B7_-H4axvAWz).
- [Material de Facundo Quiroga](https://facundoq.github.io/courses/arq/).
- [Ejercicios para practicar](https://arqui-grad-6fuh.vercel.app/).
- Clases grabadas de Runco: [2020](https://drive.google.com/drive/folders/1xNWfH0CDXUGWf-5Ul0EFcQn47hbeB1sL) y [2021](https://drive.google.com/drive/folders/1iA1aNtFzMLSfbNl1_iGmzKS9ZiF5Ckjz).

---

## Fuentes

- Teorías, prácticas, explicaciones y apuntes: cátedra de Arquitectura de Computadoras, Facultad de Informática, UNLP. "Interrupciones en IA32" es de J. M. Blázquez (2004), lectura recomendada en la clase 3.
- Parciales y finales: fotos y transcripciones compartidas por estudiantes en Drives de la materia, con los datos personales tapados. Las respuestas que aparecen escritas no son oficiales.
- Recopilaciones de preguntas, simulacro y resoluciones de las prácticas: hechas por otros estudiantes, entre ellos Matías Guaymas (preguntas de finales), Matías Ocares (preguntas de parciales) y Anabel Páez La Valle (simulacro 2024). Si alguna es tuya y no figura, avisá y se agrega el crédito.
- Machete: elaboración propia, no oficial.
