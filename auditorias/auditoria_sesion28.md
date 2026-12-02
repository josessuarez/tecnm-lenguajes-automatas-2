# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Lo que más me costó fue saber si un operando es número o no. Primero usé `atoi` y me di cuenta de que `atoi("x")` regresa 0, entonces `x + y` se volvía `0 + 0`. Lo cambié por `strtol` y reviso que el apuntador de fin quede en `'\0'`, así solo cuenta si todo el texto es número. También tuve que acordarme de la división entre cero: si `b` vale 0 no calculo nada y dejo la línea como venía (`_t0 = 10 / 0`). La resta `7 - 10` sale `-3` sin problema porque imprimo con `%ld`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reducción estática en compilación |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 28: Optimización: Constant Folding. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion28.h):

void plegar(char *dst, int cap, const char *res, const char *op, const char *a, const char *b);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- Si a y b son enteros completos, escribe "res = resultado" (+, -, *, / ).
- Identidades: x + 0 -> x, x * 1 -> x, x * 0 -> 0.
- Division entre cero: NO plegar, dejar "res = a / b" tal cual.
- Si no se puede plegar: "res = a op b".
- No pasarse de cap y revisar punteros NULL.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion28_c.c (con #include "api_sesion28.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
(PEGA AQUÍ EL MISMO CÓDIGO DEL BLOQUE "IA", SIN LA PRIMERA LÍNEA %%writefile)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Simplificación de expresiones constantes

### Salida del harness
```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion28.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA hizo bien el plegado de dos números, pero las identidades solo las revisaba con el cero o el uno **a la derecha** (`x + 0`, `x * 1`). Si el AST llega como `0 + x` o `1 * x` dejaba la operación completa, y `x - 0` tampoco lo quitaba. El harness no lo prueba, lo vi al pasarle `0 + x` a mano. Agregué los casos por los dos lados y `x - 0`, y revisé que `0 / 0` no se pliegue. Es O(longitud de los operandos) y no usa memoria dinámica.

---
**Firma digital:** josessuarez
