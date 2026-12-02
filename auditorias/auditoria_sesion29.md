# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** JOSE MANUEL SUAREZ HUEX  
**Matrícula:** 24531320  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:*
> Aquí el truco es compactar en el mismo arreglo: llevo dos índices, uno para leer y otro para escribir. Uso una bandera `muerto` que se prende después de un `GOTO` o un `RETURN` y se apaga cuando encuentro una etiqueta (la que termina en `:`). Me confundí al principio porque revisaba la etiqueta después de decidir si borraba la línea, y se me borraba `L1:`. Lo pasé antes y ya quedó. Con la lista vacía regreso 0 sin leer nada.

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C11 / GCC con `-Wall -Wextra -Werror`, solo biblioteca estándar; se compila con un harness que ya trae `main()` |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
| **Output (O)** | Solo código modular (sin `main`, auxiliares `static`) y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
CONTEXTO: Estoy haciendo un compilador en C11 para Lenguajes y Autómatas II,
sesión 29: Optimización: Dead Code Elimination. Se compila con gcc -std=c11 -Wall -Wextra -Werror junto
con un harness que ya tiene main(), así que no lleva main(). Solo biblioteca
estándar. Contrato (api_sesion29.h):

int eliminar_muerto(char lineas[][64], int n);

ROL: Actúa como ingeniero de software de sistemas y compiladores.

ESPECIFICACIÓN:
- Despues de un GOTO o un RETURN todo es inalcanzable hasta la siguiente etiqueta.
- Una etiqueta termina en ':' y siempre se conserva.
- El GOTO y el RETURN se conservan; solo se quita lo que sigue.
- Compactar en el mismo arreglo sin cambiar el orden; regresar el nuevo tamano.
- n <= 0 o lineas NULL regresa 0.
- No cambies las firmas.

OUTPUT: Solo el archivo ia_sesion29_c.c (con #include "api_sesion29.h"),
funciones auxiliares static y la complejidad de cada función.
```

---

## 3. Código Devuelto por el Modelo
```c
(PEGA AQUÍ EL MISMO CÓDIGO DEL BLOQUE "IA", SIN LA PRIMERA LÍNEA %%writefile)
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables

### Salida del harness
```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion29.md
```

* [x] Caso base y límites superados sin *Crash*.
* [x] No existen accesos fuera de límites ni *Memory Leaks*.
* [x] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> La IA comparaba la línea completa con `strcmp(linea, "RETURN") == 0`. En el harness el `RETURN` viene solo y pasa, pero en mi compilador un `return` con valor sale como `RETURN _t3`, y con eso **no cortaba** el código de abajo. Lo cambié para que revise que la línea empiece con `RETURN` o `GOTO` seguido de espacio o fin de texto, así tampoco confunde una variable que se llame `GOTOx`. Le pasé `RETURN _t0` seguido de `_t1 = 2` y `L9:`, y ahora sí quita la línea del medio. O(n) líneas y sin memoria extra.

---
**Firma digital:** josessuarez
