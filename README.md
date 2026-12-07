<div align="center">

# Biblioteca Los Galpones — Sistema de control

Sistema de consola en lenguaje C para gestionar los usuarios, los libros y los préstamos de la Biblioteca Los Galpones, una biblioteca pública ubicada en el Centro de Arte Los Galpones, en Caracas.

![C](https://img.shields.io/badge/Lenguaje_C-0D233A?style=for-the-badge&logo=c&logoColor=A8B9CC)
![Consola](https://img.shields.io/badge/Aplicación_de_consola-0D233A?style=for-the-badge&logo=windowsterminal&logoColor=white)

</div>

## Acerca del proyecto

La Biblioteca Los Galpones es un espacio de encuentro y participación para los lectores. Este programa propone un sistema de control para su funcionamiento diario: registrar a los usuarios y los libros, consultar ambos listados y llevar el registro de los préstamos y las devoluciones.

Fue desarrollado como proyecto de la materia Lenguaje de Programación I, en el primer semestre de 2021.

## Funcionalidades

- Registro de usuarios y de libros.
- Listado de los usuarios y de los libros registrados, con la disponibilidad de cada ejemplar.
- Préstamo y devolución de libros, con actualización del estado de cada uno.
- Almacenamiento de la información en archivos binarios, de modo que los datos se conservan entre sesiones.

## Menú del programa

El sistema se maneja desde un menú en el que cada opción se elige con una letra:

| Opción | Acción |
|---|---|
| `U` | Registrar un usuario |
| `M` | Mostrar el registro de usuarios |
| `A` | Actualizar el registro de libros |
| `L` | Listar el registro de libros |
| `P` | Prestar un libro |
| `R` | Recibir un libro devuelto |
| `F` | Finalizar el programa |

## Tecnologías

| Tecnología | Uso |
|---|---|
| Lenguaje C | Lógica del sistema y menú de consola |
| Estructuras (`struct`) | Representación de usuarios y libros, incluida su disponibilidad y estado de préstamo |
| Archivos binarios | Almacenamiento y recuperación de la información |

## Estructura del proyecto

```
biblioteca_C/
├── Proyecto Final - Lenguaje de Programacion.c   Código fuente del sistema
├── clientes.dat                                  Registro de usuarios
└── libros.dat                                    Registro de libros
```

## Sobre la biblioteca

| | |
|---|---|
| Dirección | Centro de Arte Los Galpones, 29-11 Transversal 8, Caracas 1071, Miranda |
| Horario | Martes a viernes de 11:00 a. m. a 7:00 p. m. · Sábados de 11:00 a. m. a 4:00 p. m. |

## Autor

Desarrollado por **Sneider Araque**.

[![GitHub](https://img.shields.io/badge/GitHub-Sneider22-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sneider22)
