# Saber 11 2020

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Programa en Python que lee los resultados del Saber 11 de 2020 y responde consultas desde un menú.

## El problema

El segundo proyecto de Algoritmos y Programación partía de los resultados de los estudiantes de calendario A que presentaron el Saber 11 en 2020, publicados en [datos.gov.co](https://www.datos.gov.co/Educaci-n/Saber-11-2020-2/rnvb-vnyh). Había que sacar cinco listados leyendo el CSV como texto, usando solo listas y sin `sort()`, `sorted()` ni el operador `in`.

## La propuesta

El programa lee el archivo línea por línea, lo convierte en una matriz y ofrece un menú que se repite hasta elegir `0`, con una función por consulta. Los ordenamientos usan un *merge sort* escrito a mano (`partir_dos` y `mezclar_ord`).

- **Género:** cantidad total de hombres y de mujeres.
- **Países:** listado alfabético con la cantidad de estudiantes de cada nacionalidad.
- **Nacionalidad:** puntajes de los estudiantes de un país.
- **Libros en casa:** cantidad de estudiantes por rango de libros.
- **Lectura crítica:** puntajes de lectura crítica de una ciudad.

## Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Estructura del proyecto

```
📦 Saber-11-2020-AYPR
 ┣ 📂 src/
 ┃ ┗ 📜 saber11.py        # Menú, lectura del archivo y consultas
 ┣ 📂 data/
 ┃ ┗ 📊 saber.csv         # Muestra de 49 estudiantes del conjunto de datos
 ┣ ⚙️ .gitignore          # Archivos que git ignora
 ┣ 📄 LICENSE             # Licencia MIT
 ┗ 📄 README.md           # Este archivo
```

El historial muestra la evolución del programa: los dos avances, la entrega de diciembre de 2023 y la reescritura de 2024 con una función por consulta.

## Requisitos

- Python 3, sin dependencias externas.

Probado con Python 3.14 en Windows 11, el 2026-12-18.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/Saber-11-2020-AYPR.git
cd Saber-11-2020-AYPR
python src/saber11.py
```

## Cómo se usa

El programa pide el nombre del archivo (`data/saber.csv` o el CSV completo de datos.gov.co) y luego muestra el menú. Por ejemplo, la opción 2 con la muestra:

```text
Digite nombre de archivo data/saber.csv
...
Ingrese el numero con la opcion 2
COLOMBIA 15
ECUADOR 1
GUATEMALA 1
SUIZA 1
VENEZUELA 31
```

Los nombres de países se escriben en mayúscula y sin tildes, como aparecen en el archivo.

## Pruebas

Este repositorio no tiene pruebas automatizadas.

## Estado y limitaciones conocidas

Solo las consultas de género y de países dan resultados correctos con la muestra.

- Las líneas se separan por comas, así que un campo con comas desplaza las columnas. Por eso la consulta de libros en casa mezcla valores de otra columna.
- La consulta por nacionalidad imprime valores de otra columna en vez del puntaje global, y los ordena de menor a mayor como texto.
- La consulta de lectura crítica filtra por nacionalidad y no por ciudad. Si no encuentra estudiantes, el *merge sort* recibe una lista vacía y el programa termina con `RecursionError`. Lo mismo pasa en la consulta por nacionalidad con un país que no está en el archivo.
- Las consultas por nacionalidad y por ciudad imprimen solo los puntajes, sin identificar a los estudiantes.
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
