# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Para `bloques_arena` saqué los bytes totales y los dividí entre el tamaño del bloque redondeando hacia arriba con `(bytes + bloque - 1) / bloque`, porque si sobra aunque sea un byte se pide otro bloque completo. Me di cuenta de que `objetos * tamano` en `int` se puede pasar de 2,147,483,647 con un lote grande, así que hice la multiplicación en `long long`. También regreso -1 si el bloque es 0 o negativo, para no dividir entre cero. En `fugas_en_log` llevo un contador de reservas vivas: `m` suma y `f` resta. Lo difícil fue decidir cuándo es inconsistente: si en algún momento el contador baja de 0 es que se liberó algo que nunca se reservó, y ahí mismo regreso -1, no hasta el final. Un token que no sea exactamente `m` o `f` (como `mf` o `x`) también da -1.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 39: Auditoría de rendimiento y fugas de memoria. Se compila con
gcc -std=c11 -Wall -Wextra -Werror junto con un harness que ya tiene main(),
así que no lleva main(). Solo biblioteca estándar. Contrato (api_sesion39.h):

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- bloques_arena: cuántos bloques de arena de 'bloque' bytes hacen falta para
  'objetos' objetos de 'tamano' bytes. Cada bloque se llena antes de pedir otro
  y se reserva completo aunque sobre espacio (redondear hacia arriba).
  0 objetos da 0 bloques. Si tamano o bloque son <= 0 u objetos < 0, regresa -1.
- fugas_en_log: tokens separados por espacios, "m" reserva y "f" libera.
  Regresa cuántas reservas quedan sin liberar. Regresa -1 si hay un token que
  no sea m o f, o si en cualquier punto hay más f que m (liberar antes de reservar).
  Cadena vacía da 0 y NULL da -1.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion39_c.c (con #include "api_sesion39.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion39_c.c - Fase 2: El Cientifico
 * Propuesta de la IA (revisada: multiplicaba objetos * tamano en int y se
 * desbordaba con lotes grandes, no revisaba bloque = 0, y en la bitacora
 * solo comparaba los totales al final, asi que "f m" daba 0)
 */
#include "api_sesion39.h"
#include <stddef.h>

/* Bloques completos que necesita el lote (techo de bytes / bloque). O(1). */
int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos < 0 || tamano <= 0 || bloque <= 0) return -1;
    if (objetos == 0) return 0;
    long long bytes = (long long)objetos * (long long)tamano;
    return (int)((bytes + bloque - 1) / bloque);
}

/* Devuelve 1 si el token es m, -1 si es f y 0 si no es valido. O(1). */
static int tipo_token(const char *ini, size_t largo) {
    if (largo != 1) return 0;
    if (ini[0] == 'm') return 1;
    if (ini[0] == 'f') return -1;
    return 0;
}

/* Reservas vivas al final; -1 si el log es inconsistente. O(n). */
int fugas_en_log(const char *log) {
    if (log == NULL) return -1;
    int vivas = 0;
    while (*log != '\0') {
        if (*log == ' ') { log++; continue; }
        const char *ini = log;
        while (*log != '\0' && *log != ' ') log++;
        int t = tipo_token(ini, (size_t)(log - ini));
        if (t == 0) return -1;            /* token invalido */
        vivas += t;
        if (vivas < 0) return -1;         /* f antes de su m */
    }
    return vivas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion39.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La primera versión de la IA tenía dos fallas que el harness no detecta. En `bloques_arena` hacía `(objetos * tamano + bloque - 1) / bloque` todo en `int`; con `bloques_arena(100000000, 64, 4096)` los bytes son 6,400,000,000, se desborda el `int` y me salió 513924 en vez de 1562500. Además con `bloque = 0` tronaba por división entre cero. Lo arreglé haciendo la multiplicación en `long long` y regresando -1 si el bloque o el tamaño no son positivos. En `fugas_en_log` solo contaba todas las `m` y todas las `f` y las restaba al final, entonces `"f m"` daba 0, como si estuviera bien, aunque se liberó antes de reservar. Lo cambié para revisar el contador en cada token y regresar -1 en cuanto baja de 0. Probé `"f m"` → -1, `"m x f"` → -1, `"mf"` → -1, `""` → 0 y `"  m   m  "` → 2. También revisé el límite del redondeo: 128 objetos de 32 bytes llenan justo un bloque de 4096 y da 1, y 129 ya da 2. `bloques_arena` es O(1) y `fugas_en_log` es O(n), con n el largo del log.

---
**Firma digital:** josessuarez
