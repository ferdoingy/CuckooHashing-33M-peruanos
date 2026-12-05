# \# 🪪 CuckooHash-33M-Peruanos

# 

# Sistema de almacenamiento de personas con datos completos como:

# 

# \* DNI

# \* Nombres y apellidos

# \* Nacionalidad

# \* Lugar de nacimiento

# \* Dirección (Departamento, Provincia, Ciudad, Distrito, Ubicación)

# \* Teléfono de referencia

# \* Correo electrónico

# \* Estado civil

# 

# Fue construido desde cero en C++ y Python.

# 

# El sistema es un proyecto académico que nació con un objetivo claro: entender cómo se podría almacenar una cantidad exigente de información en una estructura de datos. El resultado es un sistema funcional que permite hacer búsquedas, inserciones y eliminaciones por DNI sobre \*\*33 millones de personas simuladas\*\*, sin usar una base de datos.

# 

# \## ⚙️ ¿Cómo funciona?

# 

# El proyecto tiene dos partes:

# 

# 1\. \*\*Generador (Python):\*\* crea el dataset de personas peruanas simuladas y lo guarda en un archivo binario (`dataset.bin`). Los textos repetidos (nombres, apellidos, ubicaciones, etc.) se guardan una sola vez en `catalogos.txt`, y el binario solo guarda su posición. Así cada persona ocupa unos 26 bytes más su correo.

# 2\. \*\*Estructura (C++):\*\* al iniciar, lee el binario y carga cada DNI en un \*\*cuckoo hashing\*\* de dos tablas.

# 

# La búsqueda sigue este camino:

# 

# ```

# DNI ──► Cuckoo Hash ──► índice ──► Caché ──► posición en bytes ──► dataset.bin

# ```

# 

# \* \*\*Cuckoo Hash:\*\* dos tablas con una función hash cada una (Thomas Wang y MurmurHash3). Cada DNI solo puede estar en dos casillas, por eso buscar y eliminar revisa como máximo dos posiciones.

# \* \*\*Caché:\*\* un vector con la posición en bytes de cada persona dentro del binario. La persona completa no se guarda en memoria; se lee del disco solo cuando se necesita.

# \* \*\*Persistencia:\*\* los registros nuevos se escriben al final del binario y las eliminaciones se marcan en el archivo, así que los cambios se mantienen al volver a abrir el programa.

# 

# \## 📁 Estructura del proyecto

# 

# ```

# CuckooHashing-33M-peruanos/

# ├── setDatosBIN/            Generador del dataset en binario

# │   ├── mainBIN.py          Punto de entrada

# │   ├── genBIN.py           Escritura del archivo .bin

# │   ├── catalogog.py        Generación de cada ciudadano

# │   ├── configG.py          Listas de datos y formato del registro

# │   ├── verificar\_bin.py    Verificación del binario generado

# │   └── setDatos/

# │       └── catalogos.txt   Catálogos de textos

# ├── setDatosCSV/            Primera versión del generador (CSV)

# └── cuckooHashing/          Estructura en C++

# &#x20;   ├── main.cpp            Carga y menú

# &#x20;   ├── CuckooHash.h        Tablas, funciones hash, inserción y rehash

# &#x20;   ├── Cache.h             Lectura y escritura en el binario

# &#x20;   ├── Catalogos.h         Lectura y guardado de catálogos

# &#x20;   ├── Consola.h           Lectura de datos por teclado

# &#x20;   ├── Operaciones.h       Buscar, registrar y eliminar

# &#x20;   └── Persona.h           Estructura de una persona

# ```

# 

# \## 🚀 Cómo ejecutarlo

# 

# \### Requisitos

# 

# \* Python 3

# \* Compilador de C++17 (`g++`; en Windows, MinGW)

# \* Unos 2 GB de RAM libres y 1.5 GB de disco para los 33 millones

# 

# \### 1. Generar el dataset

# 

# ```bash

# cd setDatosBIN

# python mainBIN.py --cantidad 33000000

# ```

# 

# Por defecto genera 1000 personas. El archivo queda en `setDatosBIN/setDatos/dataset.bin`. La semilla (`--semilla`, por defecto 42) hace que el dataset siempre salga igual.

# 

# \### 2. Compilar y ejecutar

# 

# ```bash

# cd cuckooHashing

# g++ -O2 -std=c++17 main.cpp -o main

# ./main

# ```

# 

# El programa debe ejecutarse desde la carpeta `cuckooHashing`, porque busca el binario en `../setDatosBIN/setDatos/`.

# 

# \### 3. Menú

# 

# ```

# 1\) Buscar

# 2\) Registrar

# 3\) Eliminar

# 0\) Salir

# ```

# 

# Cada operación muestra su tiempo en nanosegundos, medido solo sobre la estructura.

# 

# \## 📊 Complejidad

# 

# | Operación | Tiempo | Motivo |

# |---|---|---|

# | Búsqueda | O(1) peor caso | Revisa como máximo dos casillas |

# | Eliminación | O(1) peor caso | Busca y vacía la casilla |

# | Inserción | O(1) amortizado | O(n) solo cuando hay rehash |

# | Espacio | O(n) | Dos tablas y la caché |

# 

# Cada tabla se crea con capacidad `n / 0.9 + 1`, de modo que la ocupación al cargar queda en 45%, por debajo del 50% recomendado para cuckoo hashing con dos tablas (Pagh y Rodler, 2004). Con 33 millones de personas no se produce ningún rehash, y en memoria se usan unos 0.8 GB.

# 

# \## 👥 Autores

# 

# Grupo 4, Estructuras de Datos Avanzadas, Universidad San Ignacio de Loyola (USIL).

# 

# \* Integrante 1

# \* Integrante 2

\* Integrante 3datos. El resultado es un sistema efectivo funcional que permite hacer búsquedas, inserciones e eliminaciones 

