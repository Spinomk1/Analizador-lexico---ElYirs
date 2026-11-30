# ElYirs - Analizador léxico

[Breve descripción del lenguaje y proposito del lexer 1-2 lineas]
Analizador léxico de python a ensamblador

## Información del curso
- **Materia**: Programación de sistemas de base 1
- **Institución**: Universidad autonoma de Tamaulipas
- **Semestre** : 2026 - 3 
- **Profesor**: Muñoz Quintero Dante Adolfo

## Integrantes del equipo

| nombre                             | matricula   |
|------------------------------------|-------------|
| Espinosa Vázquez Cristopher        | a2223390284 |
| Gonzalez Mercado Francisco Antonio | a2231330032 |
| Andrade Nieto Isaac Yireel         | a2193330125 |
| Hernández Flores Lluvia Rubí       | a2193330260 |

## Descripción del lenguaje

El proposito es leer lenguaje natural con el proposito de realizar calculos, tablas
u operaciones sencillas.

## Tokens reconocidos

El analizador léxico clasifica los elementos del código fuente en las siguientes categorías:

| Categoría                   | Descripción                                                               | Ejemplos / Tokens                                                                                                   |
|-----------------------------|---------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| **Especiales y estructura** | Control de flujo del archivo, bloques de indentación y comentarios        | `INDENT`, `DEDENT`, `NEWLINE`, `COMMENT` (`#`), `EOF`                                                               |
| **Identificadores**         | Nombres de variables, funciones y atributos mágicos                       | `salario_bruto`, `__name__`, `__init__`                                                                             |
| **Literales numéricos**     | Enteros, flotantes, notación científica, bases numéricas e imaginarios    | `40`, `1_000`, `15.50`, `1e10`, `0xFF`, `0o17`, `0b1010`, `3j`                                                      |
| **Literales de cadena**     | Cadenas simples, multilínea, crudas (*raw*), bytes y *f-strings*          | `'Ana'`, `"""docstring"""`, `r"C:\ruta"`, `b"datos"`, `f"..."`                                                      |
| **Constantes**              | Valores booleanos y nulos integrados                                      | `True`, `False`, `None`                                                                                             |
| **Palabras reservadas**     | Estructuras de control, funciones, clases, excepciones y asincronía       | `def`, `return`, `if`, `elif`, `else`, `match`, `case`, `while`, `for`, `class`, `try`, `except`, `import`, `async` |
| **Operadores**              | Aritméticos, comparación, asignación, lógicos y manejo de bits            | `+`, `-`, `**`, `//`, `==`, `!=`, `+=`, `:=`, `and`, `or`, `not`, `&`, `<<`, `>>`                                   |
| **Agrupación y puntuación** | Delimitadores de bloques, colecciones y separadores sintácticos           | `( )`, `[ ]`, `{ }`, `,`, `.`, `:`, `;`, `->`, `@`, `...`                                                           |
| **Funciones integradas**    | Rutinas nativas (*built-ins*) reconocidas para traducción directa         | `print`, `input`, `len`, `range`, `int`, `str`, `list`, `dict`, `abs`, `sum`                                        |
| **Excepciones integradas**  | Errores estándar soportados para manejo de excepciones                    | `ValueError`, `TypeError`, `ZeroDivisionError`, `IndexError`, `FileNotFoundError`                                   |
| **Módulos soportados**      | Librerías estándar y científicas reconocidas por el traductor             | `math`, `random`, `sys`, `os`, `csv`, `datetime`, `numpy`, `pandas`, `matplotlib`                                   |
| **Errores léxicos**         | Detección de tokens mal formados, caracteres inválidos o sangría corrupta | `INVALID_CHARACTER`, `INVALID_NUMBER`, `UNTERMINATED_STRING`, `MIXED_TABS_SPACES`, `UNMATCHED_BRACKET`              |

## Cómo ejecutar

**Requisitos previos**
- Python 3.10 o superior (utiliza tipado nativo moderno y soporte para sintaxis match/case).
- No requiere librerías externas para ejecutar el análisis léxico (usa únicamente la biblioteca estándar de Python).

**Clonar el reposiotorio y entrar en la dirección del proyecto**

``git clone <URL_DEL_REPOSITORIO>``

``cd <NOMBRE_DEL_REPOSITORIO>``

**Ejecutar analizador léxico**

1. Ejecución por defecto
```bash
python src/main_lexer.py
```

2. Analizar un archivo en especifico
```bash
python src/main_lexer.py tests/Invalid/errores1.elypy
python src/main_lexer.py tests/Valid/programa1.elypy
```

> **Nota**: Asegurate de ejecutarlo desde la raiz del proyecto

## Ejemplos de uso

En main_lexer se encuentra en una variable `EJEMPLO_POR_OMISION` la ruta para ejecutar los siguientes archivos de prueba.

`errores1.elypy, errores1.elypy, programa1.elypy y programa2.elypy `

```bash
python src/main_lexer.py
```

> Por defecto, ya viene el programa1.elypy establecido para ejecutarse.

**Salida esperada de programa1.elypy**

```
LINEA COL  TIPO                  CATEGORIA           LEXEMA                        VALOR
----------------------------------------------------------------------------------------
1     1    COMMENT               ESPECIAL            # programa1.elypy - Bolet...  '# programa1.elypy - Boleta de calificaciones'
1     1    NL                    ESPECIAL            \n                            '\n'
2     1    COMMENT               ESPECIAL            # Ejercita: funciones, pa...  '# Ejercita: funciones, parametros, while, for, if/elif/else, += y entrada por teclado.'
2     1    NL                    ESPECIAL            \n                            '\n'
3     1    DEF                   PALABRA_RESERVADA   def                           'def'
3     5    IDENTIFIER            IDENTIFICADOR       promedio                      'promedio'
3     13   LPAREN                AGRUPACION          (                             '('
3     14   IDENTIFIER            IDENTIFICADOR       suma                          'suma'
3     18   COMMA                 PUNTUACION          ,                             ','
3     20   IDENTIFIER            IDENTIFICADOR       cantidad                      'cantidad'
3     28   RPAREN                AGRUPACION          )                             ')'
3     29   COLON                 PUNTUACION          :                             ':'
3     30   NEWLINE               ESPECIAL            \n                            '\n'
4     1    INDENT                ESPECIAL                                          4
4     5    IDENTIFIER            IDENTIFICADOR       resultado                     'resultado'
4     15   ASSIGN                OPERADOR_ASIGNACION =                             '='
4     17   IDENTIFIER            IDENTIFICADOR       suma                          'suma'
4     22   FLOOR_DIVIDE          OPERADOR_ARITMETICO //                            '//'
4     25   IDENTIFIER            IDENTIFICADOR       cantidad                      'cantidad'
4     33   NEWLINE               ESPECIAL            \n                            '\n'
5     5    RETURN                PALABRA_RESERVADA   return                        'return'
5     12   IDENTIFIER            IDENTIFICADOR       resultado                     'resultado'
5     21   NEWLINE               ESPECIAL            \n                            '\n'
6     1    NL                    ESPECIAL            \n                            '\n'
7     1    DEDENT                ESPECIAL            0                             0
7     1    DEF                   PALABRA_RESERVADA   def                           'def'
7     5    IDENTIFIER            IDENTIFICADOR       es_aprobatorio                'es_aprobatorio'
7     19   LPAREN                AGRUPACION          (                             '('
7     20   IDENTIFIER            IDENTIFICADOR       nota                          'nota'
7     24   RPAREN                AGRUPACION          )                             ')'
7     25   COLON                 PUNTUACION          :                             ':'
7     26   NEWLINE               ESPECIAL            \n                            '\n'
8     1    INDENT                ESPECIAL                                          4
8     5    RETURN                PALABRA_RESERVADA   return                        'return'
8     12   IDENTIFIER            IDENTIFICADOR       nota                          'nota'
8     17   GREATER_EQUAL         OPERADOR_COMPARACION>=                            '>='
8     20   INTEGER               NUMERO              70                            70
8     22   NEWLINE               ESPECIAL            \n                            '\n'
9     1    NL                    ESPECIAL            \n                            '\n'
10    1    DEDENT                ESPECIAL            0                             0
10    1    IDENTIFIER            IDENTIFICADOR       total                         'total'
10    7    ASSIGN                OPERADOR_ASIGNACION =                             '='
10    9    INTEGER               NUMERO              0                             0
10    10   NEWLINE               ESPECIAL            \n                            '\n'
11    1    IDENTIFIER            IDENTIFICADOR       cantidad                      'cantidad'
11    10   ASSIGN                OPERADOR_ASIGNACION =                             '='
11    12   BUILTIN_INT           FUNCION_INTEGRADA   int                           'int'
11    15   LPAREN                AGRUPACION          (                             '('
11    16   BUILTIN_INPUT         FUNCION_INTEGRADA   input                         'input'
11    21   LPAREN                AGRUPACION          (                             '('
11    22   RPAREN                AGRUPACION          )                             ')'
11    23   RPAREN                AGRUPACION          )                             ')'
11    24   NEWLINE               ESPECIAL            \n                            '\n'
12    1    IDENTIFIER            IDENTIFICADOR       contador                      'contador'
12    10   ASSIGN                OPERADOR_ASIGNACION =                             '='
12    12   INTEGER               NUMERO              0                             0
12    13   NEWLINE               ESPECIAL            \n                            '\n'
13    1    NL                    ESPECIAL            \n                            '\n'
14    1    WHILE                 PALABRA_RESERVADA   while                         'while'
14    7    IDENTIFIER            IDENTIFICADOR       contador                      'contador'
14    16   LESS_THAN             OPERADOR_COMPARACION<                             '<'
14    18   IDENTIFIER            IDENTIFICADOR       cantidad                      'cantidad'
14    26   COLON                 PUNTUACION          :                             ':'
14    27   NEWLINE               ESPECIAL            \n                            '\n'
15    1    INDENT                ESPECIAL                                          4
15    5    IDENTIFIER            IDENTIFICADOR       calificacion                  'calificacion'
15    18   ASSIGN                OPERADOR_ASIGNACION =                             '='
15    20   BUILTIN_INT           FUNCION_INTEGRADA   int                           'int'
15    23   LPAREN                AGRUPACION          (                             '('
15    24   BUILTIN_INPUT         FUNCION_INTEGRADA   input                         'input'
15    29   LPAREN                AGRUPACION          (                             '('
15    30   RPAREN                AGRUPACION          )                             ')'
15    31   RPAREN                AGRUPACION          )                             ')'
15    32   NEWLINE               ESPECIAL            \n                            '\n'
16    5    IDENTIFIER            IDENTIFICADOR       total                         'total'
16    11   PLUS_ASSIGN           OPERADOR_ASIGNACION +=                            '+='
16    14   IDENTIFIER            IDENTIFICADOR       calificacion                  'calificacion'
16    26   NEWLINE               ESPECIAL            \n                            '\n'
17    5    IDENTIFIER            IDENTIFICADOR       contador                      'contador'
17    14   PLUS_ASSIGN           OPERADOR_ASIGNACION +=                            '+='
17    17   INTEGER               NUMERO              1                             1
17    18   NEWLINE               ESPECIAL            \n                            '\n'
18    1    NL                    ESPECIAL            \n                            '\n'
19    1    DEDENT                ESPECIAL            0                             0
19    1    IF                    PALABRA_RESERVADA   if                            'if'
19    4    IDENTIFIER            IDENTIFICADOR       cantidad                      'cantidad'
19    13   GREATER_THAN          OPERADOR_COMPARACION>                             '>'
19    15   INTEGER               NUMERO              0                             0
19    16   COLON                 PUNTUACION          :                             ':'
19    17   NEWLINE               ESPECIAL            \n                            '\n'
20    1    INDENT                ESPECIAL                                          4
20    5    IDENTIFIER            IDENTIFICADOR       media                         'media'
20    11   ASSIGN                OPERADOR_ASIGNACION =                             '='
20    13   IDENTIFIER            IDENTIFICADOR       promedio                      'promedio'
20    21   LPAREN                AGRUPACION          (                             '('
20    22   IDENTIFIER            IDENTIFICADOR       total                         'total'
20    27   COMMA                 PUNTUACION          ,                             ','
20    29   IDENTIFIER            IDENTIFICADOR       cantidad                      'cantidad'
20    37   RPAREN                AGRUPACION          )                             ')'
20    38   NEWLINE               ESPECIAL            \n                            '\n'
21    5    BUILTIN_PRINT         FUNCION_INTEGRADA   print                         'print'
21    10   LPAREN                AGRUPACION          (                             '('
21    11   IDENTIFIER            IDENTIFICADOR       media                         'media'
21    16   RPAREN                AGRUPACION          )                             ')'
21    17   NEWLINE               ESPECIAL            \n                            '\n'
22    5    IF                    PALABRA_RESERVADA   if                            'if'
22    8    IDENTIFIER            IDENTIFICADOR       es_aprobatorio                'es_aprobatorio'
22    22   LPAREN                AGRUPACION          (                             '('
22    23   IDENTIFIER            IDENTIFICADOR       media                         'media'
22    28   RPAREN                AGRUPACION          )                             ')'
22    29   COLON                 PUNTUACION          :                             ':'
22    30   NEWLINE               ESPECIAL            \n                            '\n'
23    1    INDENT                ESPECIAL                                          8
23    9    BUILTIN_PRINT         FUNCION_INTEGRADA   print                         'print'
23    14   LPAREN                AGRUPACION          (                             '('
23    15   STRING                CADENA              "Aprobado"                    'Aprobado'
23    25   RPAREN                AGRUPACION          )                             ')'
23    26   NEWLINE               ESPECIAL            \n                            '\n'
24    5    DEDENT                ESPECIAL            4                             4
24    5    ELIF                  PALABRA_RESERVADA   elif                          'elif'
24    10   IDENTIFIER            IDENTIFICADOR       media                         'media'
24    16   GREATER_EQUAL         OPERADOR_COMPARACION>=                            '>='
24    19   INTEGER               NUMERO              60                            60
24    21   COLON                 PUNTUACION          :                             ':'
24    22   NEWLINE               ESPECIAL            \n                            '\n'
25    1    INDENT                ESPECIAL                                          8
25    9    BUILTIN_PRINT         FUNCION_INTEGRADA   print                         'print'
25    14   LPAREN                AGRUPACION          (                             '('
25    15   STRING                CADENA              "Extraordinario"              'Extraordinario'
25    31   RPAREN                AGRUPACION          )                             ')'
25    32   NEWLINE               ESPECIAL            \n                            '\n'
26    5    DEDENT                ESPECIAL            4                             4
26    5    ELSE                  PALABRA_RESERVADA   else                          'else'
26    9    COLON                 PUNTUACION          :                             ':'
26    10   NEWLINE               ESPECIAL            \n                            '\n'
27    1    INDENT                ESPECIAL                                          8
27    9    BUILTIN_PRINT         FUNCION_INTEGRADA   print                         'print'
27    14   LPAREN                AGRUPACION          (                             '('
27    15   STRING                CADENA              "Reprobado"                   'Reprobado'
27    26   RPAREN                AGRUPACION          )                             ')'
27    27   NEWLINE               ESPECIAL            \n                            '\n'
28    1    DEDENT                ESPECIAL            0                             0
28    1    DEDENT                ESPECIAL            0                             0
28    1    ELSE                  PALABRA_RESERVADA   else                          'else'
28    5    COLON                 PUNTUACION          :                             ':'
28    6    NEWLINE               ESPECIAL            \n                            '\n'
29    1    INDENT                ESPECIAL                                          4
29    5    BUILTIN_PRINT         FUNCION_INTEGRADA   print                         'print'
29    10   LPAREN                AGRUPACION          (                             '('
29    11   STRING                CADENA              "Sin datos"                   'Sin datos'
29    22   RPAREN                AGRUPACION          )                             ')'
29    23   NEWLINE               ESPECIAL            \n                            '\n'
30    1    NL                    ESPECIAL            \n                            '\n'
31    1    DEDENT                ESPECIAL            0                             0
31    1    FOR                   PALABRA_RESERVADA   for                           'for'
31    5    IDENTIFIER            IDENTIFICADOR       i                             'i'
31    7    IN                    PALABRA_RESERVADA   in                            'in'
31    10   BUILTIN_RANGE         FUNCION_INTEGRADA   range                         'range'
31    15   LPAREN                AGRUPACION          (                             '('
31    16   INTEGER               NUMERO              3                             3
31    17   RPAREN                AGRUPACION          )                             ')'
31    18   COLON                 PUNTUACION          :                             ':'
31    19   NEWLINE               ESPECIAL            \n                            '\n'
32    1    INDENT                ESPECIAL                                          4
32    5    BUILTIN_PRINT         FUNCION_INTEGRADA   print                         'print'
32    10   LPAREN                AGRUPACION          (                             '('
32    11   IDENTIFIER            IDENTIFICADOR       i                             'i'
32    12   RPAREN                AGRUPACION          )                             ')'
32    13   NEWLINE               ESPECIAL            \n                            '\n'
33    1    DEDENT                ESPECIAL            0                             0
33    1    EOF                   ESPECIAL                                          None

Total de tokens generados: 171

==============================================================================
1. CONSTANTES UNIVERSALES
==============================================================================
  LEXEMA      TIPO        VALOR                   USOS  NOTA                                    
  ----------------------------------------------------------------------------------------------

==============================================================================
2. FUNCIONES ESTANDAR
==============================================================================
  2.1 Funciones integradas
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------
  print             0..*     NoneType    6                                         
  input             0..1     str         2                                         
  int               0..2     int         2                                         
  range             1..3     range       1                                         

  2.2 Excepciones
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------

  2.3 Módulos soportados
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------

  2.4 Funciones de módulos
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------

==============================================================================
3. PALABRAS RESERVADAS
==============================================================================
  LEXEMA      TOKEN       GRUPO                             USOS  
  ----------------------------------------------------------------
  def         DEF         Funciones                         2     
  return      RETURN      Funciones                         2     
  if          IF          Decisiones                        2     
  elif        ELIF        Decisiones                        1     
  else        ELSE        Decisiones                        2     
  while       WHILE       Repeticiones                      1     
  for         FOR         Repeticiones                      1     
  in          IN          Repeticiones                      1     

==============================================================================
4. IDENTIFICADORES DEL USUARIO
==============================================================================
  Ámbito: global   (global)
  LEXEMA            SUBTIPO             TIPO         VALOR     DECL   ASIG  USOS (líneas)   DIRECCION x86  DETALLE                                             
  -------------------------------------------------------------------------------------------------------------------------------------------------------------
  promedio          funcion             funcion                3:5    1     20              promedio       (suma, cantidad) -> desconocido   marco: 4 bytes    
  es_aprobatorio    funcion             funcion                7:5    1     22              es_aprobatorio (nota) -> desconocido                               
  total             variable            int                    10:1   2     16,20           v_total                                                            
  cantidad          variable            int                    11:1   1     14,19,20        v_cantidad                                                         
  contador          variable            int                    12:1   2     14,17           v_contador                                                         
  calificacion      variable            int                    15:5   1     16              v_calificacion                                                     
  media             variable            desconocido            20:5   1     21,22,24        v_media                                                            
  i                 variable            int                    31:5   1     32              v_i                                                                

  Ámbito: global.promedio   (funcion)
  LEXEMA            SUBTIPO             TIPO         VALOR     DECL   ASIG  USOS (líneas)   DIRECCION x86  DETALLE                                             
  -------------------------------------------------------------------------------------------------------------------------------------------------------------
  suma              parametro           desconocido            3:14   1     4               [ebp+8]                                                            
  cantidad          parametro           desconocido            3:20   1     4               [ebp+12]                                                           
  resultado         variable            desconocido            4:5    1     5               [ebp-4]                                                            

  Ámbito: global.es_aprobatorio   (funcion)
  LEXEMA            SUBTIPO             TIPO         VALOR     DECL   ASIG  USOS (líneas)   DIRECCION x86  DETALLE                                             
  -------------------------------------------------------------------------------------------------------------------------------------------------------------
  nota              parametro           desconocido            7:20   1     8               [ebp+8]                                                            


============================================================
Compilación exitosa. No se encontraron errores.
============================================================
```

**Salida esperada de errores1.elypy**

```
LINEA COL  TIPO                  CATEGORIA           LEXEMA                        VALOR
----------------------------------------------------------------------------------------
1     1    COMMENT               ESPECIAL            # errores1.elypy - Identi...  '# errores1.elypy - Identificadores invalidos y simbolos desconocidos'
1     1    NL                    ESPECIAL            \n                            '\n'
2     1    COMMENT               ESPECIAL            # Este archivo NO debe pa...  '# Este archivo NO debe pasar: cada linea marcada provoca un error lexico.'
2     1    NL                    ESPECIAL            \n                            '\n'
3     1    NL                    ESPECIAL            \n                            '\n'
4     1    IDENTIFIER            IDENTIFICADOR       contador                      'contador'
4     10   ASSIGN                OPERADOR_ASIGNACION =                             '='
4     12   INTEGER               NUMERO              10                            10
4     14   NEWLINE               ESPECIAL            \n                            '\n'
5     1    INVALID_IDENTIFIER    ERROR               123abc                        '123abc'
5     8    ASSIGN                OPERADOR_ASIGNACION =                             '='
5     10   INTEGER               NUMERO              5                             5
5     28   COMMENT               ESPECIAL            # identificador que empie...  '# identificador que empieza con digito'
5     66   NEWLINE               ESPECIAL            \n                            '\n'
6     1    IDENTIFIER            IDENTIFICADOR       total                         'total'
6     7    ASSIGN                OPERADOR_ASIGNACION =                             '='
6     9    IDENTIFIER            IDENTIFICADOR       contador                      'contador'
6     18   PLUS                  OPERADOR_ARITMETICO +                             '+'
6     20   INTEGER               NUMERO              7                             7
6     22   INVALID_CHARACTER     ERROR               $                             '$'
6     28   COMMENT               ESPECIAL            # simbolo desconocido '$'     "# simbolo desconocido '$'"
6     53   NEWLINE               ESPECIAL            \n                            '\n'
7     1    INVALID_IDENTIFIER    ERROR               2variable                     '2variable'
7     11   ASSIGN                OPERADOR_ASIGNACION =                             '='
7     13   IDENTIFIER            IDENTIFICADOR       contador                      'contador'
7     28   COMMENT               ESPECIAL            # identificador que empie...  '# identificador que empieza con digito'
7     66   NEWLINE               ESPECIAL            \n                            '\n'
8     1    IDENTIFIER            IDENTIFICADOR       promedio                      'promedio'
8     10   ASSIGN                OPERADOR_ASIGNACION =                             '='
8     12   IDENTIFIER            IDENTIFICADOR       total                         'total'
8     18   INVALID_CHARACTER     ERROR               ?                             '?'
8     20   INTEGER               NUMERO              2                             2
8     28   COMMENT               ESPECIAL            # simbolo desconocido '?'     "# simbolo desconocido '?'"
8     53   NEWLINE               ESPECIAL            \n                            '\n'
9     1    IDENTIFIER            IDENTIFICADOR       resultado                     'resultado'
9     11   ASSIGN                OPERADOR_ASIGNACION =                             '='
9     13   IDENTIFIER            IDENTIFICADOR       promedio                      'promedio'
9     22   BIT_AND               OPERADOR_BITS       &                             '&'
9     24   INTEGER               NUMERO              1                             1
9     26   INVALID_CHARACTER     ERROR               ¿                             '¿'
9     28   COMMENT               ESPECIAL            # simbolo desconocido '¿'     "# simbolo desconocido '¿'"
9     53   NEWLINE               ESPECIAL            \n                            '\n'
10    1    BUILTIN_PRINT         FUNCION_INTEGRADA   print                         'print'
10    6    LPAREN                AGRUPACION          (                             '('
10    7    IDENTIFIER            IDENTIFICADOR       resultado                     'resultado'
10    16   RPAREN                AGRUPACION          )                             ')'
10    17   NEWLINE               ESPECIAL            \n                            '\n'
11    1    EOF                   ESPECIAL                                          None

Total de tokens generados: 48

==============================================================================
1. CONSTANTES UNIVERSALES
==============================================================================
  LEXEMA      TIPO        VALOR                   USOS  NOTA                                    
  ----------------------------------------------------------------------------------------------

==============================================================================
2. FUNCIONES ESTANDAR
==============================================================================
  2.1 Funciones integradas
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------
  print             0..*     NoneType    1                                         

  2.2 Excepciones
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------

  2.3 Módulos soportados
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------

  2.4 Funciones de módulos
  LEXEMA            ARIDAD   RETORNO     USOS  NOTA                                
  ---------------------------------------------------------------------------------

==============================================================================
3. PALABRAS RESERVADAS
==============================================================================
  LEXEMA      TOKEN       GRUPO                             USOS  
  ----------------------------------------------------------------

==============================================================================
4. IDENTIFICADORES DEL USUARIO
==============================================================================
  Ámbito: global   (global)
  LEXEMA            SUBTIPO             TIPO         VALOR     DECL   ASIG  USOS (líneas)   DIRECCION x86  DETALLE                                             
  -------------------------------------------------------------------------------------------------------------------------------------------------------------
  contador          variable            int          10        4:1    1     6,7             v_contador                                                         
  total             variable            desconocido            6:1    1     8               v_total                                                            
  promedio          variable            desconocido            8:1    1     9               v_promedio                                                         
  resultado         variable            desconocido            9:1    1     10              v_resultado                                                        

==============================================================================
ADVERTENCIAS
==============================================================================
  - el código tiene 5 error(es) léxico(s); la tabla puede quedar incompleta


============================================================
SE ENCONTRARON 5 ERROR(ES):

1. [Léxico] Línea 5, Columna 1: Identificador inválido (posiblemente comienza con números).
   Lexema problemático: '123abc'
    123abc = 5                 # identificador que empieza con digito
    ^

2. [Léxico] Línea 6, Columna 22: Carácter no válido o no reconocido.
   Lexema problemático: '$'
    total = contador + 7 $     # simbolo desconocido '$'
                         ^

3. [Léxico] Línea 7, Columna 1: Identificador inválido (posiblemente comienza con números).
   Lexema problemático: '2variable'
    2variable = contador       # identificador que empieza con digito
    ^

4. [Léxico] Línea 8, Columna 18: Carácter no válido o no reconocido.
   Lexema problemático: '?'
    promedio = total ? 2       # simbolo desconocido '?'
                     ^

5. [Léxico] Línea 9, Columna 26: Carácter no válido o no reconocido.
   Lexema problemático: '¿'
    resultado = promedio & 1 ¿ # simbolo desconocido '¿'
                             ^
```