# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue entender por qué `marco_alineado(8, 1)` da 8 y no 16. Lo dibujé: al entrar a la función la pila está desfasada 8 por la dirección de regreso, el `push %rbp` la deja alineada y cada registro callee-saved la vuelve a mover 8. Entonces lo que tiene que ser múltiplo de 16 es `8*k + N`, no solo `N`. Lo hice con un `while` que va subiendo `N` desde las locales hasta que la suma quede en 16. El epílogo solo es regresar `"leave; ret"`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 34: Marco de Pila y Prólogo/Epílogo. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion34.h):

int marco_alineado(int locales, int callee_saved);
const char *epilogo(void);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- Antes de restar N a %rsp ya se empujo %rbp y k registros callee-saved (8 bytes cada uno).
- N es el menor valor >= locales tal que 8*k + N sea multiplo de 16.
- locales o callee_saved negativos regresan -1.
- epilogo regresa exactamente "leave; ret".
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion34_c.c (con #include "api_sesion34.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion34_c.c - Fase 2: El Cientifico
 * Propuesta de la IA (revisada: solo rechazaba locales negativas y no
 * callee_saved negativo, y con locales muy grandes la suma se desbordaba)
 */
#include "api_sesion34.h"
#include <limits.h>

/* N minima tal que N >= locales y (8*callee_saved + N) sea multiplo de 16.
 * Entradas negativas o un marco que no cabe en int -> -1. O(1). */
int marco_alineado(int locales, int callee_saved) {
    if (locales < 0 || callee_saved < 0) return -1;
    if (callee_saved > (INT_MAX / 8) - 2) return -1;
    long empujados = 8L * callee_saved;
    long total = empujados + locales;
    long alineado = (total + 15) / 16 * 16;
    long n = alineado - empujados;
    if (n > INT_MAX) return -1;
    return (int)n;
}

/* leave = movq %rbp, %rsp + popq %rbp; luego ret. O(1). */
const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion34.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La fórmula de la IA estaba bien para los 6 casos, pero solo rechazaba `locales < 0`. Con `marco_alineado(8, -1)` calculaba un marco usando `-8` bytes empujados y regresaba 8 en lugar de -1. Además sumaba todo en `int`, y con `locales = INT_MAX` la suma `+ 15` se desbordaba (UBSan lo marcó como *signed integer overflow*). Agregué la revisión de `callee_saved`, hice las cuentas en `long` y, si el marco no cabe en `int`, regreso -1. Probé `(8, -1)`, `(INT_MAX, 0)`, `(0, 1)` y `(20, 3)`: dan -1, -1, 8 y 24. Es O(1).

---
**Firma digital:** josessuarez
