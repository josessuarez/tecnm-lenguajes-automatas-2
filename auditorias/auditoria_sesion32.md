# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Para `slot_temporal` recorro el nombre: la primera letra tiene que ser `t` y lo demás solo dígitos, y voy armando el número con `n = n * 10 + digito`. El desplazamiento es `-8 * (N + 1)`, entonces `t0` queda en `-8` y `t7` en `-64`. Me equivoqué al principio y puse `-8 * N`, y `t0` me daba 0, que choca con el valor de nombre inválido. Los registros los puse con `if` en orden: `%rax`, `%rbx`, `%r10`, `%r11`, y del 4 para arriba "ninguno".

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 32: Asignación Ingenua de Registros. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion32.h):

int slot_temporal(const char *temporal);
const char *registro_de_trabajo(int indice);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- slot_temporal("tN") = -8 * (N + 1); cada temporal ocupa 8 bytes en la pila.
- Un nombre que no sea 't' seguido de digitos (o NULL) regresa 0.
- registro_de_trabajo: 0 %rax, 1 %rbx, 2 %r10, 3 %r11; cualquier otro indice "ninguno".
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion32_c.c (con #include "api_sesion32.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
(PEGA AQUÍ EL MISMO CÓDIGO DEL BLOQUE "IA", SIN LA PRIMERA LÍNEA %%writefile)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion32.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA usaba `atoi(temporal + 1)`, y con eso `"t"` sola daba `-8` y `"t3x"` daba `-32` como si fueran válidos. Además en la tabla de registros solo revisaba `indice >= 4`, y con `-1` leía fuera del arreglo. Cambié a revisar dígito por dígito, agregué `indice < 0` y puse un límite para que un `t` con muchos dígitos no desborde el `int`. Probé `t`, `t3x`, `t12` y `-1`: dan 0, 0, -104 y "ninguno". Las dos funciones son O(1), salvo la lectura del nombre, que es O(longitud).

---
**Firma digital:** josessuarez
