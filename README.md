# Saber 11 2020

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Programa en Python que lee los resultados del examen Saber 11 de 2020 y responde cinco consultas con búsquedas y ordenamientos propios.

## El problema

El segundo proyecto de Algoritmos y Programación partía de los resultados de los estudiantes de calendario A que presentaron el Saber 11 en 2020, publicados en [datos.gov.co](https://www.datos.gov.co/Educaci-n/Saber-11-2020-2/rnvb-vnyh). Había que sacar cinco listados leyendo el CSV como texto, usando solo listas y sin `sort()`, `sorted()` ni el operador `in`.

## La propuesta

Un menú que se repite hasta elegir `0` y una función por consulta:

- **Género:** cantidad total de hombres y de mujeres.
- **Países:** listado alfabético con la cantidad de estudiantes de cada nacionalidad.
- **Nacionalidad:** estudiantes de un país, ordenados por puntaje global de mayor a menor.
- **Libros en casa:** cantidad de estudiantes por rango de libros.
- **Lectura crítica:** estudiantes de una ciudad, ordenados de menor a mayor por ese puntaje.

Los ordenamientos usan *merge sort* (`partir_dos` y `mezclar_ord`) escrito a mano.

## Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Estructura del proyecto

```
Saber-11-2020-AYPR/
├── src/
│   └── saber11.py   ← menú y consultas
├── data/
│   └── saber.csv    ← muestra de 49 estudiantes del conjunto de datos
└── LICENSE
```

El historial muestra la evolución del programa: los dos avances, la entrega de diciembre de 2023 y la reescritura de 2024 con una función por consulta.

## Requisitos

- Python 3, sin dependencias externas.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/Saber-11-2020-AYPR.git
cd Saber-11-2020-AYPR
python src/saber11.py
```

## Cómo se usa

El programa pide primero el nombre del archivo (`data/saber.csv` o el CSV completo descargado de datos.gov.co) y luego muestra el menú:

```
Digite nombre de archivo data/saber.csv
1. Cantidad de estudiantes hombres y cantidad de estudiantes mujeres total
...
Ingrese el numero con la opcion 1
Cantidad hombres 22
Cantidad mujeres 27
```

Los nombres de países y ciudades se escriben en mayúscula y sin tildes, como aparecen en el archivo.

## Pruebas

El repositorio no incluye pruebas unitarias; se probó ejecutando el menú con la muestra de `data/`.

## Estado y limitaciones conocidas

- Las líneas se separan por comas, así que un campo con comas desplaza las columnas: con la muestra, la consulta de libros en casa mezcla valores de otra columna.
- No valida la opción del menú: una letra detiene el programa.

## Autores

CLAUDIA PATRICIA CASTAÑEDA BERMÚDEZ  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)
* LAURA VALENTINA TORRES CÁRDENAS

Algoritmos y Programación (AYPR-62 LEC y AYPR-6201 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Fundamentos de Computación  
Ingeniería de Sistemas y Matemáticas  
Escuela Colombiana de Ingeniería Julio Garavito  
2023-2, tercer tercio

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/Saber-11-2020-AYPR?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE).
