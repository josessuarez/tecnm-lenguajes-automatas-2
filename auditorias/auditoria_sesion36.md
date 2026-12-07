# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo hice con una cadena de `strcmp`, una para cada operador. Aquí lo importante es que `<` con signo es `jl` y sin signo es `jb` (below), y lo mismo con `>`: `jg` o `ja` (above). `==` y `!=` dan `je` y `jne` siempre. Me equivoqué al principio porque revisaba `<` antes que `<=` con `strncmp` de un carácter, y `<=` me salía como `jl`; con `strcmp` completo ya no pasa. En `evaluar_salto` regreso directo el resultado de la comparación de C, que vale 1 o 0.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 36: Traducción de Comparaciones y Saltos. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion36.h):

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- Operadores validos: <, <=, >, >=, == y !=; se compara el texto completo.
- Con signo: jl, jle, jg, jge. Sin signo: jb, jbe, ja, jae. == y != dan je y jne siempre.
- Operador desconocido o NULL: salto_para regresa "nop" y evaluar_salto regresa 0.
- evaluar_salto regresa 1 si a op b es verdadero y 0 si no.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion36_c.c (con #include "api_sesion36.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion36_c.c - Fase 2: El Cientifico
 * Propuesta de la IA (revisada: solo miraba el primer caracter del operador,
 * asi que "<=" salia como "<" y textos como "<x" o "=" se aceptaban)
 */
#include "api_sesion36.h"
#include <stddef.h>
#include <string.h>

typedef struct {
    const char *op;
    const char *con_signo;
    const char *sin_signo;
} Salto;

static const Salto TABLA[] = {
    { "==", "je",  "je"  },
    { "!=", "jne", "jne" },
    { "<",  "jl",  "jb"  },
    { "<=", "jle", "jbe" },
    { ">",  "jg",  "ja"  },
    { ">=", "jge", "jae" },
};
#define N_SALTOS ((int)(sizeof(TABLA) / sizeof(TABLA[0])))

/* Busca el operador completo en la tabla; -1 si no existe. O(1) (6 entradas). */
static int buscar(const char *operador) {
    if (operador == NULL) return -1;
    for (int i = 0; i < N_SALTOS; i++)
        if (strcmp(operador, TABLA[i].op) == 0) return i;
    return -1;
}

/* Salto condicional AT&T para el operador; desconocido -> "nop". O(1). */
const char *salto_para(const char *operador, int con_signo) {
    int i = buscar(operador);
    if (i < 0) return "nop";
    return con_signo ? TABLA[i].con_signo : TABLA[i].sin_signo;
}

/* Evalua a op b como lo dejarian las banderas de cmp (con signo). O(1). */
int evaluar_salto(const char *operador, long a, long b) {
    switch (buscar(operador)) {
        case 0: return a == b;
        case 1: return a != b;
        case 2: return a <  b;
        case 3: return a <= b;
        case 4: return a >  b;
        case 5: return a >= b;
        default: return 0;
    }
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

### Salida del harness
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion36.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA hacía `switch (operador[0])`, solo con el primer carácter. Los 6 casos del harness pasaban, pero `<=` salía como `jl` y `evaluar_salto("<=", 5, 5)` daba 0 cuando debía ser 1. Encima aceptaba textos raros: `"<x"` daba `jl` y `"="` daba `je`. Lo cambié por una tabla con el operador completo y `strcmp`, así un operador mal escrito regresa `nop`. Probé `<=`, `<x`, `=` y `>` sin signo: dan `jle`, `nop`, `nop` y `ja`, y `evaluar_salto("<=", 5, 5)` ya da 1. Las dos funciones son O(1) porque la tabla tiene 6 entradas.

---
**Firma digital:** josessuarez
