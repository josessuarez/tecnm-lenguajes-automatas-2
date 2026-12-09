# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Armé todo el `.s` con una sola plantilla de `snprintf`. Lo primero que me tronó fue que en el formato de `printf` el `%` de los registros se toma como especificador, entonces `%rbp` hay que escribirlo `%%rbp`; si no, `-Werror` marca formato inválido. Lo segundo fue el buffer chico: el contrato dice que si no cabe no se escribe nada, y `snprintf` sí escribe aunque corte el texto. Por eso primero mido con `snprintf(NULL, 0, ...)` y solo si el largo es menor que `cap` escribo de verdad. También regreso -1 si el nombre viene vacío, porque quedaría una etiqueta `:` sin nombre.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 37: Integración del pipeline del compilador. Se compila con
gcc -std=c11 -Wall -Wextra -Werror junto con un harness que ya tiene main(),
así que no lleva main(). Solo biblioteca estándar. Contrato (api_sesion37.h):

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- Escribe en salida un archivo ensamblador x86-64 en sintaxis AT&T, una pieza
  por línea y cada línea termina en '\n', en este orden: .text, .globl <nombre>,
  <nombre>:, pushq %rbp, movq %rsp, %rbp, movq $<retorno>, %rax, leave y ret.
- Regresa 0 si todo salió bien.
- Si nombre o salida son NULL, o si el texto completo (con el '\0') no cabe
  en cap bytes, regresa -1 y NO escribe nada en salida.
- No cambies la firma.

OUTPUT: Solo el archivo ia_sesion37_c.c (con #include "api_sesion37.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion37_c.c - Fase 2: El Cientifico
 * Propuesta de la IA (revisada: escribia directo con snprintf y luego
 * revisaba si cabia, asi que con un buffer chico regresaba -1 pero
 * dejaba el texto cortado adentro; tambien aceptaba nombre "")
 */
#include "api_sesion37.h"
#include <stdio.h>
#include <stddef.h>

/* Escribe el .s en un buffer solo si cabe completo. O(n), n = largo de la salida. */
static int escribir_si_cabe(char *salida, int cap, const char *nombre, int retorno) {
    const char *fmt =
        "    .text\n"
        "    .globl %s\n"
        "%s:\n"
        "    pushq %%rbp\n"
        "    movq %%rsp, %%rbp\n"
        "    movq $%d, %%rax\n"
        "    leave\n"
        "    ret\n";
    int n = snprintf(NULL, 0, fmt, nombre, nombre, retorno);   /* solo medir */
    if (n < 0 || n >= cap) return -1;
    snprintf(salida, (size_t)cap, fmt, nombre, nombre, retorno);
    return 0;
}

/* Emite seccion, simbolo global, prologo, cuerpo y epilogo. O(n). */
int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (nombre == NULL || salida == NULL || cap <= 0) return -1;
    if (nombre[0] == '\0') return -1;          /* sin nombre no hay etiqueta */
    return escribir_si_cabe(salida, cap, nombre, retorno);
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion37.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera versión de la IA hacía `snprintf(salida, cap, ...)` y después revisaba si el resultado era mayor o igual que `cap` para regresar -1. El caso 6 pasaba porque sí regresaba -1, pero el buffer de 16 bytes ya tenía adentro `"    .text\n    ."`, o sea el texto cortado, y el contrato dice que no se escribe nada. Lo detecté llenando el buffer con `#` antes de llamar y viendo que se borraban. Lo arreglé midiendo primero con `snprintf(NULL, 0, ...)` y escribiendo solo si cabe completo. Además le agregué que un nombre vacío regrese -1. Para comprobar que el `.s` sí sirve lo guardé en `p.s`, lo compilé con `gcc p.s -o prog` y `./prog; echo $?` dio 7, que es el valor que mandé en `%rax`. También probé un retorno negativo y sale `movq $-3, %rax`, que `as` acepta. La función es O(n) con n el largo del texto generado.

---
**Firma digital:** josessuarez
