# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Hice dos arreglos, uno con los 6 registros enteros (`%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9`) y otro con `%xmm0` a `%xmm7`. Lo que me confundió es que el índice es dentro de su propio banco: el argumento flotante 3 es `%xmm3` aunque antes haya enteros. Si el índice ya no cabe regreso `pila`. En `en_pila` saco los enteros como `total - flotantes`, y lo que pase de 6 enteros y de 8 flotantes se va a la pila. Por eso `en_pila(7, 3)` da 0: son 4 enteros y 3 flotantes y todos caben.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 35: Paso de Argumentos por Registro. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion35.h):

const char *registro_argumento(int indice, char tipo);
int en_pila(int total, int flotantes);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- tipo 'e' (entero) o 'p' (puntero): %rdi, %rsi, %rdx, %rcx, %r8, %r9 en ese orden.
- tipo 'f' (float) o 'd' (double): %xmm0 a %xmm7, con su propio contador.
- Indice fuera del banco: "pila". Indice negativo o tipo desconocido: "ninguno".
- en_pila: cuenta por separado los enteros que pasan de 6 y los flotantes que pasan de 8.
- total o flotantes negativos, o flotantes > total, regresan -1.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion35_c.c (con #include "api_sesion35.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion35_c.c - Fase 2: El Cientifico
 * Propuesta de la IA (revisada: un double ('d') se iba a los registros
 * enteros porque solo revisaba 'f', y en_pila aceptaba mas flotantes que
 * argumentos en total)
 */
#include "api_sesion35.h"

static const char *const REG_ENTEROS[] = { "%rdi", "%rsi", "%rdx", "%rcx", "%r8", "%r9" };
static const char *const REG_VECTOR[]  = { "%xmm0", "%xmm1", "%xmm2", "%xmm3",
                                           "%xmm4", "%xmm5", "%xmm6", "%xmm7" };
#define N_ENTEROS 6
#define N_VECTOR  8

static int es_flotante(char tipo) { return tipo == 'f' || tipo == 'd'; }
static int es_entero(char tipo)   { return tipo == 'e' || tipo == 'p'; }

/* Registro del argumento numero 'indice' dentro de su banco. O(1). */
const char *registro_argumento(int indice, char tipo) {
    if (indice < 0) return "ninguno";
    if (es_entero(tipo))   return indice < N_ENTEROS ? REG_ENTEROS[indice] : "pila";
    if (es_flotante(tipo)) return indice < N_VECTOR  ? REG_VECTOR[indice]  : "pila";
    return "ninguno";
}

/* Argumentos que no caben en su banco de registros. Entrada invalida -> -1. O(1). */
int en_pila(int total, int flotantes) {
    if (total < 0 || flotantes < 0 || flotantes > total) return -1;
    int enteros = total - flotantes;
    int extra = 0;
    if (enteros > N_ENTEROS)  extra += enteros - N_ENTEROS;
    if (flotantes > N_VECTOR) extra += flotantes - N_VECTOR;
    return extra;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

### Salida del harness
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion35.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA solo reconocía `'f'` como flotante y todo lo demás lo mandaba a los registros enteros, entonces un `double` (`'d'`) salía en `%rdi` en lugar de `%xmm0`. Eso rompería cualquier llamada a `printf` con un double. Tampoco revisaba que `flotantes <= total`: `en_pila(3, 10)` le daba 2, como si una función de 3 argumentos tuviera 10 flotantes. Agregué `'d'` y `'p'`, el caso de índice negativo, y que una entrada imposible regrese -1. Probé `(0,'d')`, `(8,'f')`, `(-1,'e')`, `en_pila(3,10)` y `en_pila(16,10)`: dan `%xmm0`, `pila`, `ninguno`, -1 y 2. Todo es O(1).

---
**Firma digital:** josessuarez
