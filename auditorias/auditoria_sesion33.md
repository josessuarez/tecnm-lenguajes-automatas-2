# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Para `ranuras_derrame` primero pensé en restar y ya, pero `ranuras_derrame(3, 8)` daba `-5`, así que revisé antes si los valores caben y en ese caso regreso 0. En `victima_desalojo` recorro el arreglo buscando el próximo uso más grande. Al principio puse `>=` y con `{2,2,2}` me daba 2 en lugar de 0, porque se quedaba con el último empate. Lo dejé con `>` estricto y ya respeta el índice menor. Con `NULL` o `n <= 0` regreso -1.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 33: Derramamiento a Memoria (Spilling). Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion33.h):

int ranuras_derrame(int vivas, int registros);
int victima_desalojo(const int *proximos, int n);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- ranuras_derrame: si los vivos caben en los registros regresa 0; si no, solo los que sobran.
- Registros negativos cuentan como 0; vivas <= 0 regresa 0.
- victima_desalojo: indice con el proximo uso mas lejano; en empate el indice menor.
- proximos NULL o n <= 0 regresa -1.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion33_c.c (con #include "api_sesion33.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion33_c.c - Fase 2: El Cientifico
 * Propuesta de la IA (revisada: con n = 0 y un arreglo no NULL regresaba 0
 * en lugar de -1, y con registros negativos reservaba mas ranuras de las vivas)
 */
#include "api_sesion33.h"
#include <stddef.h>

/* Ranuras de pila para los valores vivos que no caben en registros. O(1). */
int ranuras_derrame(int vivas, int registros) {
    if (vivas <= 0) return 0;
    if (registros < 0) registros = 0;
    return (vivas > registros) ? vivas - registros : 0;
}

/* Indice del valor con el proximo uso mas lejano; empate -> indice menor.
 * Arreglo NULL o vacio -> -1. O(n). */
int victima_desalojo(const int *proximos, int n) {
    if (proximos == NULL || n <= 0) return -1;
    int victima = 0;
    for (int i = 1; i < n; i++) {
        if (proximos[i] > proximos[victima]) victima = i;
    }
    return victima;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA solo revisaba `proximos == NULL`. Si le pasaba un arreglo de verdad pero con `n = 0`, regresaba 0 como si hubiera víctima, y eso haría que el compilador mande a la pila un valor que no existe. El harness solo prueba `(NULL, 0)`, por eso no salía. También con `registros` negativo, `ranuras_derrame(3, -2)` le daba 5, más ranuras que valores vivos. Agregué `n <= 0` y que un número negativo de registros cuente como 0. Ahora `(v, 0)` da -1 y `(3, -2)` da 3. `ranuras_derrame` es O(1) y `victima_desalojo` es O(n).

---
**Firma digital:** josessuarez
