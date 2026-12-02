# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Este es el Hito 3, y junté lo de la sesión 28 con el recorrido del AST. Lo hice recursivo en postorden: primero los dos hijos y luego el nodo. Cada llamada deja en un texto el "lugar" donde quedó el valor (un número, una variable o `_tN`). Si los dos hijos quedan como números, calculo y no emito línea; por eso `(2 + 3) * (4 + 5)` llega a `45` sin ninguna instrucción. Lo que más me costó fue numerar los temporales: uso el número de líneas que llevo, así `x * y + 2 * 3` da `_t0 = x * y` y `_t1 = _t0 + 6`.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato de Emisión Lineal Optimizada |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 30: Hito 3: Generador de TAC End-to-End. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion30.h):

typedef struct Nodo { char tipo; char op; char valor[16]; struct Nodo *izq; struct Nodo *der; } Nodo;
int generar_tac_opt(const Nodo *raiz, char lineas[][64], int max, char *resultado, int cap);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- Recorrer el AST en postorden; tipo 'N' numero, 'V' variable, 'B' operacion.
- Si los dos hijos son numeros, plegar a un literal sin emitir linea.
- Identidades x + 0, x * 1, x * 0 sin emitir operacion.
- No plegar division entre cero.
- Temporales _t0, _t1... en orden de emision; nunca escribir mas de max lineas.
- Regresar cuantas lineas se emitieron y dejar en resultado el lugar final.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion30_c.c (con #include "api_sesion30.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
(PEGA AQUÍ EL MISMO CÓDIGO DEL BLOQUE "IA", SIN LA PRIMERA LÍNEA %%writefile)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Suite de 5 programas complejos

### Salida del harness
```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion30.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA daba bien los 6 casos, pero escribía en `lineas[n]` sin comparar `n` contra `max`. Con un arreglo de 1 línea y la expresión `x * y + x` escribía la segunda línea fuera del arreglo, y AddressSanitizer lo marcó como desbordamiento. Agregué un contador `usadas` dentro de una estructura y, si ya no hay lugar, deja de emitir y el resultado queda vacío. También revisé que no plegara `10 / 0`: esa división sí llega al TAC como `_t0 = 10 / 0`. Es O(nodos) en tiempo y O(altura del árbol) en pila.

---
**Firma digital:** josessuarez
