## Hands-On-5

### Integrante

* Emmanuel Bailón Badillo

---

## Descripción

Este proyecto consiste en el desarrollo de un analizador léxico, sintáctico y con validaciones semánticas básicas mediante el uso de **Flex** y **Bison**. Su propósito es analizar código escrito en lenguaje C (utilizando un archivo de prueba como `input.c`) con el fin de comprobar que la estructura gramatical sea correcta, además de detectar errores de tipo léxico, sintáctico y algunos errores semánticos elementales.

El proyecto está conformado por los siguientes archivos:

* **lexer.l:** contiene las reglas necesarias para el reconocimiento de los tokens.
* **parser.y:** incluye las reglas de análisis sintáctico junto con ciertas acciones semánticas.
* **input.c:** archivo de ejemplo utilizado para probar el funcionamiento del analizador.

---

## Requisitos del sistema

Para ejecutar correctamente el proyecto es necesario contar con las siguientes herramientas:

* Flex
* Bison
* GCC (para la compilación del programa generado)

---

## Modo de uso

1. **Generar el analizador léxico y sintáctico:**

   * `flex lexer.l`
   * `bison -d parser.y`
   * `gcc lex.yy.c y.tab.c -o hands-on-5.exe`

2. **Ejecutar el analizador utilizando un archivo de prueba:**

   * `./hands-on-5 < input.c` (PowerShell)
   * `type input.c | hands-on-5.exe` (CMD)

3. **Revisar los resultados obtenidos, los cuales incluyen:**

   * Los tokens identificados.
   * La estructura sintáctica del programa.
   * Los errores semánticos detectados durante el análisis.
