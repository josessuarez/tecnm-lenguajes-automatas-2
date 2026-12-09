# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo armé como un mini intérprete que recorre el texto una sola vez con un puntero: salto espacios, leo un identificador y veo si es `return` o una asignación `x = expr`. La expresión es un operando, que puede ser número o variable, y a lo mucho un operador `+`, `-` o `*` con otro operando. Para las variables hice una tabla de símbolos chiquita, con arreglos de nombre y valor de 64 lugares y nombres de hasta 31 caracteres. Si una variable no está en la tabla vale 0. Lo que más me costó fue que la tabla era `static` y se quedaba con las variables del programa anterior: el harness llama a `ejecutar_programa` varias veces y en el caso 6 (`return z`) me podía salir un valor viejo. Lo arreglé reiniciando `n_vars = 0` al empezar cada programa. También me cuidé de comparar `return` como palabra completa con `strcmp` y no como prefijo.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy cerrando el compilador de Lenguajes y Autómatas II en C11,
sesión 40: Hito 4, demostración final end-to-end. Se compila con
gcc -std=c11 -Wall -Wextra -Werror junto con un harness que ya tiene main(),
así que no lleva main(). Solo biblioteca estándar. Contrato (api_sesion40.h):

long ejecutar_programa(const char *fuente);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- El fuente es una lista de sentencias separadas por ';':
  asignaciones "nombre = expr" y "return expr".
- Los nombres son identificadores completos [A-Za-z_][A-Za-z0-9_]*
  (pueden tener varias letras, por ejemplo "total" o "ab").
- expr es un operando (entero o variable) con a lo más un operador +, - o *.
- Una variable sin asignar vale 0 y conserva su valor hasta el final.
- El resultado es el valor del primer return. Sin return, programa vacío o
  NULL regresan 0.
- "return" solo cuenta como palabra completa (una variable "returns" es variable).
- Cada llamada empieza sin variables (no guardes estado entre llamadas).
- No cambies la firma.

OUTPUT: Solo el archivo ia_sesion40_c.c (con #include "api_sesion40.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion40_c.c - Fase 2: El Cientifico
 * Propuesta de la IA (revisada: guardaba las variables en vars[26] usando
 * solo la primera letra del nombre, asi que "ab" y "ac" eran la misma
 * variable; y detectaba return con strncmp(s, "return", 6), por lo que
 * una variable llamada "returns" se tomaba como return)
 */
#include "api_sesion40.h"
#include <ctype.h>
#include <stddef.h>
#include <string.h>

#define MAX_VARS 64
#define MAX_LEN  32

typedef struct {
    char nombre[MAX_LEN];
    long valor;
} Variable;

typedef struct {
    const char *p;          /* posicion actual en el fuente */
    Variable vars[MAX_VARS];
    int n;
} Estado;

/* Salta espacios, tabs y saltos de linea. O(k). */
static void espacios(Estado *e) {
    while (isspace((unsigned char)*e->p)) e->p++;
}

/* Lee un identificador [A-Za-z_][A-Za-z0-9_]*. 1 si leyo. O(k). */
static int identificador(Estado *e, char *out) {
    size_t i = 0;
    if (!(isalpha((unsigned char)*e->p) || *e->p == '_')) return 0;
    while (isalnum((unsigned char)*e->p) || *e->p == '_') {
        if (i + 1 < MAX_LEN) out[i++] = *e->p;
        e->p++;
    }
    out[i] = '\0';
    return 1;
}

/* Busca la variable por nombre completo; -1 si no existe. O(v). */
static int buscar(const Estado *e, const char *nombre) {
    for (int i = 0; i < e->n; i++)
        if (strcmp(e->vars[i].nombre, nombre) == 0) return i;
    return -1;
}

/* Operando: literal entero o variable (sin asignar = 0). O(k + v). */
static int operando(Estado *e, long *v) {
    char nom[MAX_LEN];
    espacios(e);
    if (isdigit((unsigned char)*e->p)) {
        long n = 0;
        while (isdigit((unsigned char)*e->p)) n = n * 10 + (*e->p++ - '0');
        *v = n;
        return 1;
    }
    if (!identificador(e, nom)) return 0;
    int i = buscar(e, nom);
    *v = (i >= 0) ? e->vars[i].valor : 0;
    return 1;
}

/* Expresion con a lo mas un operador (+, -, *). O(k + v). */
static int expresion(Estado *e, long *v) {
    long a, b;
    if (!operando(e, &a)) return 0;
    espacios(e);
    char op = *e->p;
    if (op == '+' || op == '-' || op == '*') {
        e->p++;
        if (!operando(e, &b)) return 0;
        if (op == '+') a += b;
        else if (op == '-') a -= b;
        else a *= b;
    }
    *v = a;
    return 1;
}

/* Ejecuta sentencias "x = expr;" hasta encontrar "return expr". O(n * v). */
long ejecutar_programa(const char *fuente) {
    Estado e;
    if (fuente == NULL) return 0;
    e.p = fuente;
    e.n = 0;
    for (;;) {
        char nom[MAX_LEN];
        long v;
        espacios(&e);
        while (*e.p == ';') { e.p++; espacios(&e); }
        if (*e.p == '\0') return 0;                 /* sin return */
        if (!identificador(&e, nom)) return 0;
        if (strcmp(nom, "return") == 0)              /* palabra completa */
            return expresion(&e, &v) ? v : 0;
        espacios(&e);
        if (*e.p != '=') return 0;
        e.p++;
        if (!expresion(&e, &v)) return 0;
        int i = buscar(&e, nom);
        if (i < 0 && e.n < MAX_VARS) {
            i = e.n++;
            strcpy(e.vars[i].nombre, nom);
        }
        if (i >= 0) e.vars[i].valor = v;
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Batería de 10 programas completos de prueba

### Salida del harness
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion40.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Batería de 10 programas (aparte del harness)
| # | Programa | Esperado | Obtenido |
| :-: | :--- | :-: | :-: |
| 1 | `x = 5; return x + 3` | 8 | 8 |
| 2 | `x=2;y=x*3;return y-1` (sin espacios) | 5 | 5 |
| 3 | `ab = 3; ac = 4; return ab` | 3 | 3 |
| 4 | `returns = 5; return returns` | 5 | 5 |
| 5 | `a = 1; a = a + 1; a = a * 10; return a` | 20 | 20 |
| 6 | `total = 10; descuento = 3; return total - descuento` | 7 | 7 |
| 7 | `x = 4;` + salto de línea + `y = x * x;` + salto de línea + `return y` | 16 | 16 |
| 8 | `x = 9;` (sin return) | 0 | 0 |
| 9 | `return 2; return 5` | 2 | 2 |
| 10 | `""` (vacío) y `NULL` | 0 | 0 |

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera versión de la IA pasaba los 6 casos del harness porque todos usan variables de una letra (`x`, `y`, `a`, `b`, `z`), pero tenía dos fallas. Guardaba las variables en `long vars[26]` usando solo la primera letra, entonces `ab = 3; ac = 4; return ab` daba 4, porque `ab` y `ac` caían en la misma casilla. Y detectaba el return con `strncmp(s, "return", 6)`, así que en `returns = 5; return returns` tomaba la primera sentencia como return y regresaba 0. Le pedí una tabla de símbolos con el nombre completo (struct con nombre y valor, búsqueda con `strcmp`) y comparar `return` como palabra completa. Con eso la batería de 10 programas sale bien, incluidos los nombres largos, el programa sin espacios, el que tiene saltos de línea y el que reasigna la misma variable. Además todo el estado vive en una variable local `Estado`, así que no se queda nada guardado entre una llamada y otra, que era el error que yo tuve en la versión a mano. La complejidad es O(n · v): n es el largo del fuente y v el número de variables, porque cada vez que se usa una variable se busca en la tabla, que tiene a lo mucho 64.

---
**Firma digital:** josessuarez
