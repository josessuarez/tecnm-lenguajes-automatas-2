# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Primero hice la tabla de mnemónicos con `if`: `+` es `addq`, `-` es `subq`, `*` es `imulq` y lo demás `nop`. Para `ejecutar_tac` leí el cuádruplo con `sscanf("%15s = %ld %c %ld")` y revisé que leyera las 4 cosas; si no, regreso 0. Lo que me hizo pensar fue el orden en la resta: en AT&T `subq $25, %rax` hace `rax = rax - 25`, así que `10 - 25` da `-15` y no `15`. Lo que hago es simular `movq $A, %rax` y luego aplicar la operación.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 31: Introducción a Ensamblador x86-64. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion31.h):

const char *mnemonico(char op);
long ejecutar_tac(const char *tac);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- mnemonico: '+' -> "addq", '-' -> "subq", '*' -> "imulq", otro -> "nop".
- ejecutar_tac: leer "tN = A op B" con A y B enteros con signo y regresar el resultado,
  como si fuera movq $A, %rax y luego la instruccion con $B.
- Operador desconocido o cuadruplo mal formado regresa 0.
- tac NULL regresa 0.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion31_c.c (con #include "api_sesion31.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
(PEGA AQUÍ EL MISMO CÓDIGO DEL BLOQUE "IA", SIN LA PRIMERA LÍNEA %%writefile)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion31.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA usaba `sscanf` pero **no revisaba cuántos valores leyó**. Con un cuádruplo incompleto como `t0 = 4 +`, `b` se quedaba sin inicializar y el resultado salía con basura (y `-Wall` no lo detecta porque es en tiempo de ejecución). Inicialicé `a`, `b` y `op`, revisé que `sscanf` regrese 4 y usé `%n` para que no sobre texto al final (`t0 = 4 + 5 basura` ahora vale 0). Una división `t0 = 4 / 2` regresa 0 porque `/` no está en la tabla, igual que el `nop`. O(longitud del texto).

---
**Firma digital:** josessuarez
