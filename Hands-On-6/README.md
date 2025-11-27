## Hands-On-6

### Integrantes

* Emmanuel Bailón Badillo

---

## Descripción

Este proyecto desarrolla un **compilador elemental en lenguaje C** haciendo uso de las herramientas **Flex** y **Bison**. Su función principal es analizar programas escritos en un subconjunto del lenguaje C, permitiendo la detección de diversos errores semánticos, entre los que se incluyen:

* Uso de variables que no han sido declaradas.
* Duplicación en la declaración de variables o funciones.
* Administración de ámbitos de visibilidad (scopes) tanto locales como globales.
* Invocaciones a funciones que no existen o no han sido previamente declaradas.

---

## Archivos que conforman el proyecto

* **lexer.l:** contiene las reglas para el análisis léxico, reconociendo tokens como identificadores, números y operadores.
* **parser.y:** integra el análisis sintáctico junto con la validación semántica, utilizando una tabla de símbolos y manejo de scopes.
* **input.c:** archivo de prueba utilizado para comprobar el correcto funcionamiento del compilador.

---

## Instrucciones de uso

1. **Generación del lexer y el parser:**

   * `bison -d parser.y`
   * `flex lexer.l`
   * `gcc lex.yy.c y.tab.c -o hands-on-6.exe`

2. **Ejecución del compilador con un archivo de prueba:**

   * `Get-Content input.c | .\compilador.exe` (PowerShell)
   * `type input.c | compilador.exe` (CMD)

3. **Visualización de resultados:**

   * Se muestran las declaraciones.
   * Se validan las asignaciones.
   * Se reportan los errores semánticos encontrados.

