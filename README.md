# Búsqueda Secuencial y Búsqueda Binaria en Java

Prácticas de la Unidad 6, AED-1026 Estructura de Datos
Instituto Tecnológico Superior de Xalapa, Ingeniería en Sistemas Computacionales

**Alumno:** Yael Aminadab Hernández Reyes
**Grupo:** A
**Docente:** Víctor Hugo Vásquez Herrera

## Descripción

Dos programas en Java que implementan métodos de búsqueda en arreglos:

- `PracticaBusquedaSecuencial.java`: recorre el arreglo elemento por elemento hasta encontrar la clave. Regresa su índice o `-1` si no existe.
- `PracticaBusquedaBinaria.java`: busca en un arreglo **ordenado** dividiéndolo a la mitad en cada paso. Regresa su índice o `-1` si no existe.

## Requisitos

- Git
- JDK 11 o superior (para revisar: `java -version` y `javac -version`)

## Cómo clonar

```bash
git clone https://github.com/TU-USUARIO/TU-REPOSITORIO.git
cd TU-REPOSITORIO/busqueda-secuencial-binaria
```

## Cómo compilar

Desde la carpeta `busqueda-secuencial-binaria`:

```bash
mkdir out
javac -d out src/*.java
```

## Cómo ejecutar

```bash
java -cp out PracticaBusquedaSecuencial
java -cp out PracticaBusquedaBinaria
```

También se puede abrir esta carpeta como proyecto en IntelliJ IDEA y ejecutar cada clase con el botón Run.

## Salida en consola

`PracticaBusquedaSecuencial`:

```
Posicion de 88: 3
Posicion de 100: -1
```

`PracticaBusquedaBinaria`:

```
Indice de 173: 5
Indice de 130: -1
```

## Estructura

```
busqueda-secuencial-binaria/
├── src/
│   ├── PracticaBusquedaSecuencial.java
│   └── PracticaBusquedaBinaria.java
└── README.md
```