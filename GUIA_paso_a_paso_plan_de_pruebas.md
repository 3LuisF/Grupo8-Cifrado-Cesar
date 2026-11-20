# Guía paso a paso: Plan de pruebas del Cifrado César (Grupo 8)

Esta guía te dice **qué hacer en cada celda** de `proyecto.ipynb` para replicar la metodología del notebook
*Sesion07_Punto_y_Fama_Test_Planning*, pero aplicada a tu sistema (Cifrado César, RF-01 a RF-17).

Cada paso tiene:
- **Qué es** (el concepto, en una línea).
- **Qué hacer** (las celdas que debes crear).
- **Cómo se ve en César** (ejemplos concretos; algunos completos y otros para que tú los termines).                         
- **✔ Verifica** (cómo saber que el paso quedó bien antes de seguir).

> Regla de oro: en Punto y Fama **cada sección produce una variable de Python** (`OBJETIVOS`, `ALCANCE_DENTRO`, `riesgos`,
> `CASOS`, ...) y la sección 15 junta todas esas variables en el documento final. Haz lo mismo: si una sección no deja
> una variable, el documento final no la podrá usar.

---

## Paso 0. Antes de empezar

### 0.1 Mapa de equivalencias Punto y Fama → Cifrado César

| En Punto y Fama | En tu proyecto |
|---|---|
| `REQ-01` … `REQ-08` (8 requisitos) | `RF-01` … `RF-17` (17 requisitos, ya los tienes en `REQUISITOS`) |
| `generar_secreto`, `validar_intento`, `evaluar`, `PartidaV1` | `quitar_tildes`, `desplazar`, `cifrar`, `descifrar`, `probar_todas`, `validar_opcion`, `validar_mensaje`, `validar_clave`, `AplicacionV1` |
| "Partida simulada" con una lista de intentos | "Sesión simulada" con una lista de entradas del usuario (opción, mensaje, clave…) |
| Límites: longitud 3/4/5, intento 10/11 | Límites: clave 0/1/26/27, letras `z`/`a` (vuelta circular), `n`/`ñ`/`o` |
| Tabla de decisión: ¿está en el secreto? ¿misma posición? | Tabla de decisión: ¿es letra del alfabeto? ¿es mayúscula? ¿tiene tilde? ¿pasa de la z? |
| Defectos sembrados en v1.0, corregidos en v1.1 | Igual: tú escribes una v1.0 con defectos y una v1.1 corregida |

### 0.2 Correcciones al `proyecto.ipynb` actual

1. El título dice **"Cifrado Enigma"** → cámbialo a **"Cifrado César"**. Enigma es otra máquina distinta; un evaluador lo notará.
2. Agrega debajo del título el párrafo de "Cómo usarlo" y la "Nota" (como en Punto y Fama), adaptados.
3. La celda de `REQUISITOS` está bien. Tu función `tabla` hecha con HTML funciona; si prefieres la de pandas
   (la del profesor), cópiala en la celda de Preparación (Paso 1) y elimina la tuya para no tener dos.
4. Revisa la columna **Crítico**. Hoy marcaste como críticos RF-02, 04, 06, 07, 09, 10, 11 y 15. Pregúntate:
   *si este requisito falla, ¿la aplicación deja de servir para su propósito?* Por ejemplo, RF-12 (mayúsculas) **no** es
   crítico (el mensaje se entiende), pero RF-11 (vuelta circular) **sí** (con una `z` el programa puede romperse).
   Escribe esa justificación en una celda markdown: te la pueden preguntar.

### 0.3 Ambigüedades de los requisitos (haz esto primero, es trabajo de tester)

Un buen tester detecta lo que el requisito **no dice**. Crea una celda markdown "Supuestos" y decide cada punto.
Estos supuestos luego van en el Alcance y en el documento final.

| # | Pregunta abierta | Supuesto sugerido |
|---|---|---|
| S-1 | ¿Las opciones del menú se escriben como `1`, `2`, `3`, `4`? | Sí, números del 1 al 4. |
| S-2 | ¿Una clave con espacios (`" 3 "`) o con signo (`"+3"`, `"03"`) es válida? | Se quitan espacios de los lados; `"03"` y `"+3"`: decide y documenta. |
| S-3 | ¿Un mensaje sin letras (`"123 ?!"`) es válido? | Sí: RF-05 solo prohíbe vacío o solo espacios. Sale igual. |
| S-4 | ¿Las mayúsculas con tilde (`Á`) también se normalizan? | Sí (RF-08 dice "las vocales con tilde", sin excluir mayúsculas). |
| S-5 | ¿Qué pasa con `ü` y letras extranjeras (`ç`, `à`)? | Se dejan sin cambios (no están en el alfabeto de 27 letras). |
| S-6 | ¿"Probar todas las claves" cuenta como 1 mensaje procesado (RF-17)? | Sí, cuenta 1. Entradas inválidas no cuentan. |
| S-7 | En RF-14, ¿el texto claro se muestra con tildes o ya normalizado? | Decide y documenta (sugerido: el que escribió el usuario). |

---

## Paso 1. Preparación (celda de código)

**Qué es:** importar módulos, fijar semilla y fecha, y definir la función `tabla`.

**Qué hacer:** copia la celda `[3]` de Punto y Fama casi igual. Cambia solo `FECHA_INICIO` por la fecha real en que tu
grupo empieza a probar. `random` casi no lo usarás (el César es determinista), pero lo necesitas para el generador de datos
del Paso 9.

```python
import random, re, inspect, unittest
from dataclasses import dataclass, field
from datetime import date, timedelta
from types import SimpleNamespace
import pandas as pd
from IPython.display import display

SEMILLA = 2026
FECHA_INICIO = date(2026, 11, 23)   # ← pon la fecha real de tu grupo

def tabla(encabezados, filas):
    ...  # copia la de Punto y Fama
```

✔ **Verifica:** "Restart & Run All" no da errores.

---

## Paso 2. Sección 1: Introducción y sistema bajo prueba

### 2.1 Celdas markdown
- Qué es un plan de pruebas, SDLC, defecto, SUT (puedes reutilizar el texto de Punto y Fama).
- **"Reglas del Cifrado César"**: resume el modelo verbal del PDF en viñetas:
  - Alfabeto español de 27 letras: `abcdefghijklmnñopqrstuvwxyz` (la `ñ` va en la posición 14, contando desde 0).
  - La clave es un entero entre 1 y 26.
  - Cifrar = avanzar cada letra *clave* posiciones; descifrar = retroceder.
  - El alfabeto es circular (después de la `z` viene la `a`).
  - Solo cambian las letras; mayúsculas siguen mayúsculas; tildes se quitan antes.
  - **Ejemplo:** `hola` con clave 3 → `krñd` (la `l` pasa a `ñ`, no a `o`, porque la ñ cuenta).

### 2.2 Versión 1.0 del programa (la parte más importante de diseñar bien)

En Punto y Fama el profesor entregó el código. En tu caso **lo escribes tú**. Dos decisiones clave:

**Decisión A: separar la lógica de la consola (diseño para la prueba).**
Una aplicación que usa `input()` y `print()` directamente es difícil de probar automáticamente. Por eso:
- La lógica va en **funciones puras** (reciben datos, devuelven datos, no imprimen).
- La consola va en una clase `AplicacionV1` que **recibe** las funciones de leer y escribir. En uso real le pasas
  `input` y `print`; en las pruebas le pasas funciones falsas que leen de una lista.

Esqueleto sugerido (completa los `...`):

```python
ALFABETO = "abcdefghijklmnñopqrstuvwxyz"     # 27 letras
CLAVE_MIN, CLAVE_MAX = 1, 26
MENSAJES = {
    "opcion":  "Opción no válida. Escribe un número del 1 al 4.",
    "mensaje": "El mensaje no puede estar vacío ni tener solo espacios.",
    "clave":   "La clave debe ser un número entero entre 1 y 26.",
}

def quitar_tildes_v1(texto): ...                 # RF-08
def desplazar_v1(texto, pasos): ...              # RF-09..13 (pasos > 0 adelante, < 0 atrás)
def cifrar_v1(texto, clave):    return desplazar_v1(quitar_tildes_v1(texto),  clave)
def descifrar_v1(texto, clave): return desplazar_v1(quitar_tildes_v1(texto), -clave)
def probar_todas_v1(texto):     return [(k, descifrar_v1(texto, k)) for k in range(CLAVE_MIN, CLAVE_MAX + 1)]  # RF-15

def validar_opcion_v1(valor):  ...   # devuelve (True, "1") o (False, MENSAJES["opcion"])   RF-03
def validar_mensaje_v1(valor): ...   # devuelve (True, valor) o (False, MENSAJES["mensaje"]) RF-05
def validar_clave_v1(valor):   ...   # devuelve (True, 3) o (False, MENSAJES["clave"])      RF-07

class AplicacionV1:
    def __init__(self, leer=input, escribir=print):
        self.leer, self.escribir = leer, escribir
        self.procesados = 0                               # RF-17
    def pedir_mensaje(self): ...   # bucle: leer, validar, si falla escribir error y repetir
    def pedir_clave(self):   ...   # igual
    def ejecutar(self):      ...   # bienvenida, menú en bucle, salir muestra self.procesados

sut_v1 = SimpleNamespace(nombre="v1.0", quitar_tildes=quitar_tildes_v1, desplazar=desplazar_v1,
                         cifrar=cifrar_v1, descifrar=descifrar_v1, probar_todas=probar_todas_v1,
                         validar_opcion=validar_opcion_v1, validar_mensaje=validar_mensaje_v1,
                         validar_clave=validar_clave_v1, Aplicacion=AplicacionV1)
```

Pistas para `desplazar`: recorre el texto carácter por carácter; si `c.lower()` está en `ALFABETO`, calcula
`ALFABETO[(ALFABETO.index(c.lower()) + pasos) % 27]` y devuélvelo en mayúscula si `c.isupper()`; si no, copia `c` igual.
Para las tildes, `str.maketrans("áéíóúÁÉÍÓÚ", "aeiouAEIOU")` resuelve todo en una línea.

**Decisión B: sembrar defectos en la v1.0.**
La metodología necesita que algunas pruebas fallen; si no, las secciones 12 (defectos) y 13 (parada) quedan vacías.
Siembra **4 o 5 defectos realistas**, cada uno ligado a un requisito y a un riesgo del FMEA. Sugerencias:

| Defecto sembrado | Cómo sembrarlo en v1.0 | Requisito que rompe |
|---|---|---|
| Alfabeto de 26 letras (sin ñ) | `ALFABETO_V1 = "abcdefghijklmnopqrstuvwxyz"` y usar `% 26` | RF-09, RF-10, RF-11 |
| Sin vuelta circular hacia adelante | `ALFABETO[i + pasos]` sin `% 27` → `IndexError` con `z` | RF-11 |
| Clave 26 rechazada | `int(valor) in range(1, 26)` (el clásico error de "uno menos") | RF-07 |
| Mensaje de solo espacios aceptado | `if valor == ""` en lugar de `if valor.strip() == ""` | RF-05 |
| Mayúsculas con tilde no se normalizan | `str.maketrans("áéíóú", "aeiou")` | RF-08 |

> Consejo: no siembres "sin ñ" y "sin módulo" a la vez si uno tapa al otro. Elige combinaciones que puedas
> distinguir con casos distintos. Consulta con tu profesor si la v1.0 debe tener defectos sembrados (en Punto y Fama sí).
> Escribe el aviso "esta versión contiene defectos sembrados a propósito" igual que el profesor.

### 2.3 Sesión simulada (equivale a "Una partida simulada")

Esta función es la herramienta clave de todo el notebook. Cópiala tal cual:

```python


```

Las entradas significan: opción 1 (cifrar), mensaje, clave 3, opción 3 (probar todas), mensaje, opción 4 (salir).
**Toda sesión simulada debe terminar con `"4"`** o la aplicación seguirá pidiendo datos.

✔ **Verifica:** la salida muestra la bienvenida, el menú, `Krñd Oxpgr` (si tu v1.0 no tiene sembrado el defecto de la ñ)
y "2 mensajes procesados". Pregunta al lector, como el profesor: *¿te parecen correctas las respuestas?*

---

## Paso 3. Sección 2: Objetivos de prueba

**Qué es:** convertir los 7 objetivos generales en objetivos **medibles** (métrica + meta).

**Qué hacer:** una celda markdown (copia los 7 objetivos) y una celda con la lista `OBJETIVOS` de 7 tuplas
`(objetivo general, objetivo medible para César, métrica y meta)`.

Ejemplos (completa los que faltan):

```python
OBJETIVOS = [
    ("Cumplir los requisitos",
     "Cada requisito RF-01 a RF-17 tiene al menos un caso de prueba que pasa.",
     "Cobertura de requisitos = 100 %"),
    ("Identificar defectos", "...", "..."),
    ("Verificar la funcionalidad",
     "Cifrar y luego descifrar con la misma clave devuelve el mensaje (sin tildes) para las 26 claves.",
     "Ida y vuelta correcta = 26/26 claves"),
    ("Asegurar la calidad", "...", "Casos que pasan >= 95 %"),
    ("Reducir el riesgo de fallos", "...", "Riesgos altos cubiertos = 100 %"),
    ("Asegurar la seguridad",
     "La app es educativa y no protege datos reales. Se verifica que ninguna entrada inválida "
     "(opción, mensaje o clave) produzca un error no controlado.",
     "Excepciones no controladas = 0"),
    ("Aumentar la satisfacción del usuario",
     "Cada entrada inválida muestra un mensaje claro y vuelve a pedir el dato.",
     "Entradas inválidas sin mensaje de error = 0"),
]
```

Deja también la celda de ejercicio "Escribe tu solución aquí" con un objetivo propio (por ejemplo, rendimiento:
*cifrar un mensaje de 10 000 caracteres tarda < 50 ms*).

✔ **Verifica:** `len(OBJETIVOS) == 7` (el checklist del Paso 15 lo comprobará).

---

## Paso 4. Sección 3: Alcance

**Qué es:** qué se prueba y qué no, justificado por complejidad, riesgo y recursos.

```python
ALCANCE_DENTRO = [
    ("Menú y navegación",            "RF-01, RF-02, RF-03, RF-16", "Complejidad media: muchos caminos de entrada"),
    ("Captura y validación de datos","RF-04, RF-05, RF-06, RF-07", "Riesgo alto: errores de límite en la clave"),
    ("Normalización de tildes",      "RF-08",                       "..."),
    ("Cifrado y descifrado",         "RF-09, RF-10, RF-11",         "Riesgo alto: lógica central; la ñ y la vuelta circular"),
    ("Conservación del formato",     "RF-12, RF-13",                "..."),
    ("Presentación de resultados",   "RF-14, RF-15",                "..."),
    ("Cierre y conteo de mensajes",  "RF-17",                       "..."),
]
ALCANCE_FUERA = [
    ("Seguridad criptográfica real", "El modelo verbal dice que es educativo y fácil de romper"),
    ("Interfaz gráfica",             "La aplicación es solo de consola"),
    ("Alfabetos distintos al español de 27 letras", "Fuera del alcance definido en el modelo verbal"),
    ("Guardar mensajes en archivos", "No es un requisito"),
    ("Rendimiento con textos enormes", "..."),
]
```

Agrega una línea al final que remita a los **Supuestos** del Paso 0.3.

✔ **Verifica:** los 17 RF aparecen al menos una vez en `ALCANCE_DENTRO`.

---

## Paso 5. Sección 4: Enfoque de pruebas

**Qué hacer:** la lista `ENFOQUE` con los 7 enfoques (caja negra, blanca, gris, manual, automatizado, exploratorio,
regresión), cada uno con "¿Se usa?" y una justificación **de César**. Ejemplos:

- Caja gris → "Parcial: se lee el atributo `procesados` de la aplicación para verificar RF-17."
- Manual → "Parcial: ejecutar `AplicacionV1().ejecutar()` con `input` real para revisar que los textos se lean bien (RF-01, RF-14)."
- Exploratorio → "Parcial: sesión corta probando emojis, tabulaciones, ü, mensajes muy largos."

### Demostración caja negra vs caja blanca

Replica la celda `[19]` con `desplazar_v1`:
1. **Caja negra:** casos sacados solo de los RF, por ejemplo `("hola", 3) → "krñd"` y `("Hola Mundo", 3) → "Krñd Oxpgr"`.
2. **Caja blanca:** imprime el código con `inspect.getsource(desplazar_v1)` y busca qué línea es riesgosa. Por ejemplo,
   si no tiene `% 27`, pregunta "¿qué pasa con la `z`?" y prueba `("xyz", 3) → "abc"`. Si el alfabeto tiene 26 letras,
   prueba `("n", 1) → "ñ"`.
3. Cierra con la frase: *"La caja blanca encontró un riesgo que la caja negra no detectó."* (Elige la demostración para
   que esto sea cierto con tus defectos sembrados.)

✔ **Verifica:** `len(ENFOQUE) == 7`.

---

## Paso 6. Sección 5: Análisis de riesgos (FMEA)

**Qué es:** cada modo de fallo recibe Severidad, Ocurrencia y Detección (1–10). RPN = S × O × D.
Alto ≥ 200, Medio ≥ 100, Bajo < 100 (copia `nivel_riesgo`).

Modos de fallo sugeridos (pon tus propias notas y **justifica** al menos las de los riesgos altos):

| ID | Modo de fallo | Efecto | Req. | S | O | D |
|---|---|---|---|---|---|---|
| R-01 | La ñ no forma parte del alfabeto | Letras mal desplazadas; el descifrado no recupera el mensaje | RF-09/10 | 9 | 5 | 5 |
| R-02 | No hay vuelta circular al pasar de la z | Error no controlado o letra incorrecta | RF-11 | 9 | 5 | ? |
| R-03 | Error en los límites de la clave (1 o 26) | Se rechaza una clave válida o se acepta una inválida | RF-07 | ? | ? | ? |
| R-04 | Mensaje de solo espacios aceptado | Se procesa un mensaje vacío | RF-05 | ? | ? | ? |
| R-05 | Las tildes no se normalizan (sobre todo en mayúsculas) | Las vocales con tilde quedan sin cifrar | RF-08 | ? | ? | ? |
| R-06 | Se pierden las mayúsculas | Texto cifrado con formato distinto | RF-12 | ? | ? | ? |
| R-07 | Se desplazan números o signos | El mensaje pierde información | RF-13 | ? | ? | ? |
| R-08 | El contador cuenta entradas inválidas o no cuenta "probar todas" | Dato de cierre incorrecto | RF-17 | ? | ? | ? |

Recuerda: **D alto = difícil de detectar**. Un `IndexError` se detecta fácil (D bajo); una letra mal desplazada en un
texto cifrado es difícil de notar a simple vista (D alto).

✔ **Verifica:** cada modo de fallo del FMEA corresponde a **al menos un** defecto sembrado o a un caso de prioridad Alta.

---

## Paso 7. Sección 6: Recursos y estimación

Copia la estructura de la celda `[23]`:
- `RECURSOS` con los 5 tipos (personal: los integrantes reales del grupo con su rol; herramientas: Python 3, unittest,
  Jupyter/Colab; infraestructura; datos; presupuesto).
- `ACTIVIDADES` con `(ID, actividad, horas, depende de, responsable)`. Ajusta las horas a tu proyecto, por ejemplo:
  A1 Planificar y FMEA, A2 Diseñar casos, A3 Preparar datos, A4 Implementar v1.0 + automatizar, A5 Ejecutar v1.0,
  A6 Corregir defectos (v1.1), A7 Regresión, A8 Informe.
- Bottom-up = suma de horas. PERT = (O + 4·P + Pe) / 6 con tus tres valores.
- `horas_plan = max(bottom_up, pert)` y presupuesto con `TARIFA_HORA`.

✔ **Verifica:** los responsables son personas o roles de tu grupo, no los de Punto y Fama.

---

## Paso 8. Sección 7: Cronograma

Copia **sin cambios** la celda `[25]` (`sumar_dias_habiles`, cálculo de inicio/fin por dependencias, Gantt de texto) y la
celda `[27]` (Gantt con matplotlib). Solo cambia el título del gráfico a "Cronograma de pruebas: Cifrado César".
Funcionan solas porque leen `ACTIVIDADES` y `FECHA_INICIO`.

✔ **Verifica:** la fecha final cae antes de la fecha de entrega de tu proyecto. Si no, ajusta horas o paraleliza
actividades (cambia las dependencias) y explica el ajuste (es el paso 6 del cronograma: "revisar y ajustar").

---

## Paso 9. Sección 8: Diseño de casos de prueba

### 9.1 Técnica 1: partición de equivalencia (tabla con `tabla(...)`)

| Variable | Clase | Tipo | Ejemplo | Resultado esperado |
|---|---|---|---|---|
| Opción | 1 a 4 | Válida | `"2"` | Aceptada |
| Opción | Número fuera del menú | Inválida | `"7"` | Error y vuelve a pedir |
| Opción | No numérica / vacía | Inválida | `"x"`, `""` | Error y vuelve a pedir |
| Mensaje | Con al menos un carácter visible | Válida | `"hola"` | Aceptado |
| Mensaje | Vacío | Inválida | `""` | Error |
| Mensaje | Solo espacios | Inválida | `"   "` | Error |
| Clave | Entero 1–26 | Válida | `"3"` | Aceptada |
| Clave | Entero < 1 | Inválida | `"-5"` | Error |
| Clave | Entero > 26 | Inválida | `"100"` | Error |
| Clave | No entero | Inválida | `"abc"`, `"3.5"` | Error |
| Carácter | Minúscula / mayúscula / ñ / vocal con tilde / dígito / espacio / signo | — | `a`, `A`, `ñ`, `á`, `7`, ` `, `¡` | Según RF-08, 09, 12, 13 |

### 9.2 Técnica 2: valores límite

| Variable | Valor | Esperado |
|---|---|---|
| Clave | `0` | Rechazada |
| Clave | `1` | Aceptada |
| Clave | `26` | Aceptada |
| Clave | `27` | Rechazada |
| Opción | `0` y `5` | Rechazadas |
| Letra al cifrar | `z` con clave 1 | `a` (vuelta) |
| Letra al descifrar | `a` con clave 1 | `z` (vuelta) |
| Letra vecina de la ñ | `n` con clave 1 | `ñ` |
| Letra ñ | `ñ` con clave 1 | `o` |

### 9.3 Técnica 3: tabla de decisión

**Por carácter** (núcleo del cifrado):

| Regla | ¿Es letra del alfabeto (tras quitar tilde)? | ¿Mayúscula? | ¿Pasa de la z / de la a? | Acción |
|---|---|---|---|---|
| R1 | No | (no importa) | (no importa) | Se copia igual |
| R2 | Sí | No | No | Desplaza, queda minúscula |
| R3 | Sí | Sí | No | Desplaza, queda mayúscula |
| R4 | Sí | (no importa) | Sí | Desplaza circularmente, conserva mayúscula/minúscula |

**Por opción del menú** (flujo de la aplicación):

| Opción | ¿Pide mensaje? | ¿Pide clave? | Muestra | ¿Cuenta como procesado? | Después |
|---|---|---|---|---|---|
| 1 Cifrar | Sí | Sí | Claro y cifrado | Sí | Menú |
| 2 Descifrar | Sí | Sí | Cifrado y claro | Sí | Menú |
| 3 Probar todas | Sí | **No** | 26 líneas clave + resultado | Sí | Menú |
| 4 Salir | No | No | Cantidad procesada | — | Termina |
| Otra | No | No | Error | No | Vuelve a pedir opción |

Como en Punto y Fama, agrega una tabla de "combinaciones de reglas usadas en los casos", por ejemplo
`"¡Hola, 2026!"` con clave 3 usa R1 (¡ , espacio, dígitos, !), R3 (H) y R2 (o, l, a).

### 9.4 Catálogo de casos

Copia la función `caso(...)` y arma `CASOS`. Esta es una **propuesta** de 33 casos que cubre los 17 RF; los valores
esperados ya están verificados con una implementación correcta del alfabeto de 27 letras. Redáctalos con tus palabras y
decide prioridades según tu FMEA.

| ID | Objetivo | Técnica | RF | Datos (entradas) | Esperado |
|---|---|---|---|---|---|
| CP-01 | Mostrar bienvenida con explicación | Requisitos | RF-01 | sesión `["4"]` | Las primeras líneas contienen la bienvenida |
| CP-02 | Mostrar las 4 opciones del menú | Requisitos | RF-02 | sesión `["4"]` | Aparecen cifrar, descifrar, probar todas, salir |
| CP-03 | Rechazar opción fuera del menú | Valor límite | RF-03 | `["5", "4"]` | Mensaje de error de opción y el menú se pide otra vez |
| CP-04 | Rechazar opción no numérica | Equivalencia (inválida) | RF-03 | `["x", "4"]` | Mensaje de error de opción |
| CP-05 | Pedir el mensaje al cifrar | Tabla de decisión (menú) | RF-04 | `["1", "hola", "3", "4"]` | Se pide un mensaje |
| CP-06 | Rechazar mensaje vacío | Valor límite | RF-05 | `["1", "", "hola", "3", "4"]` | Error de mensaje y se vuelve a pedir |
| CP-07 | Rechazar mensaje de solo espacios | Equivalencia (inválida) | RF-05 | `["1", "   ", "hola", "3", "4"]` | Error de mensaje |
| CP-08 | Pedir la clave después del mensaje | Tabla de decisión (menú) | RF-06 | `["1", "hola", "3", "4"]` | El pedido de clave aparece después del de mensaje |
| CP-09 | No pedir clave en "probar todas" | Tabla de decisión (menú) | RF-06 | `["3", "krñd", "4"]` | Nunca se pide clave |
| CP-10 | Aceptar clave 1 | Valor límite | RF-07 | `validar_clave("1")` | Válida |
| CP-11 | Aceptar clave 26 | Valor límite | RF-07 | `validar_clave("26")` | Válida |
| CP-12 | Rechazar clave 0 | Valor límite | RF-07 | `validar_clave("0")` | Inválida |
| CP-13 | Rechazar clave 27 | Valor límite | RF-07 | `validar_clave("27")` | Inválida |
| CP-14 | Rechazar clave no entera | Equivalencia (inválida) | RF-07 | `"abc"`, `"3.5"`, `""` | Inválida |
| CP-15 | Volver a pedir la clave tras un error | Requisitos | RF-07 | `["1", "hola", "27", "3", "4"]` | Error de clave y luego resultado `krñd` |
| CP-16 | Quitar tildes en minúsculas | Equivalencia | RF-08 | `cifrar("canción", 1)` | `"dbñdjpñ"` |
| CP-17 | Quitar tildes en mayúsculas | Equivalencia | RF-08 | `cifrar("Árbol", 1)` | `"Bscpm"` |
| CP-18 | Cifrar un mensaje simple | Requisitos | RF-09 | `cifrar("hola", 3)` | `"krñd"` |
| CP-19 | La ñ es parte del alfabeto | Valor límite | RF-09 | `cifrar("n", 1)`, `cifrar("ñ", 1)` | `"ñ"`, `"o"` |
| CP-20 | Descifrar un mensaje simple | Requisitos | RF-10 | `descifrar("krñd", 3)` | `"hola"` |
| CP-21 | Ida y vuelta con las 26 claves | Propiedad | RF-10 | `descifrar(cifrar("El ñandú", k), k)`, k = 1..26 | `"El ñandu"` en todas |
| CP-22 | Vuelta circular hacia adelante | Valor límite | RF-11 | `cifrar("xyz", 3)` | `"abc"` |
| CP-23 | Vuelta circular hacia atrás | Valor límite | RF-11 | `descifrar("abc", 3)` | `"xyz"` |
| CP-24 | Clave máxima | Valor límite | RF-11 | `cifrar("a", 26)`, `cifrar("b", 26)` | `"z"`, `"a"` |
| CP-25 | Conservar mayúsculas y minúsculas | Tabla de decisión | RF-12 | `cifrar("Hola Mundo", 3)` | `"Krñd Oxpgr"` |
| CP-26 | Conservar la Ñ mayúscula | Tabla de decisión | RF-12 | `cifrar("Ñandú", 2)` | `"Pcofw"` |
| CP-27 | No cambiar espacios, dígitos ni signos | Tabla de decisión | RF-13 | `cifrar("¡Hola, 2026!", 3)` | `"¡Krñd, 2026!"` |
| CP-28 | Mensaje sin letras queda igual | Equivalencia | RF-13 | `cifrar("123 ?!", 5)` | `"123 ?!"` |
| CP-29 | Mostrar claro y cifrado uno debajo del otro | Requisitos | RF-14 | `["1", "hola", "3", "4"]` | Una línea con `hola` y la siguiente con `krñd` |
| CP-30 | Probar todas da 26 resultados con su clave | Requisitos | RF-15 | `probar_todas("krñd")` | 26 pares, claves 1..26 en orden |
| CP-31 | Probar todas encuentra el mensaje | Requisitos | RF-15 | `probar_todas("krñd")` | El par de la clave 3 es `(3, "hola")` |
| CP-32 | Volver al menú después de cada resultado | Requisitos | RF-16 | `["1", "hola", "3", "2", "krñd", "3", "4"]` | El menú aparece 3 veces |
| CP-33 | Mostrar la cantidad procesada al salir | Caja gris | RF-17 | `["1","hola","3","3","krñd","5","4"]` | Muestra 2 y `app.procesados == 2` (la opción 5 no cuenta) |

Fíjate que **los casos de valor límite y de tabla de decisión son los que encuentran los defectos sembrados**
(clave 26 → CP-11; `"   "` → CP-07; `n`→`ñ` → CP-19; `z` → CP-22; `Árbol` → CP-17). Eso es lo que debes poder
explicar en la sustentación.

### 9.5 Pasos 6 a 9: revisar, agrupar, priorizar, cobertura

Copia la celda `[36]` **sin cambios**. Funciona sola. Agrupa los casos en, por ejemplo: `Menú`, `Validación`,
`Normalización`, `Cifrado`, `Formato`, `Resultados`, `Sesión`.

✔ **Verifica:** imprime "Cobertura de requisitos por diseño: 17/17 = 100 %". Si sale menos, falta un RF en `CASOS`.

---

## Paso 10. Sección 9: Datos de prueba

**Qué es:** valores de entrada de 4 tipos: Normales, Límite, Negativos y De error.

En César conviene que los datos sean de **la clave** (que es la entrada que se valida con mensaje), y de forma opcional
del mensaje. Adapta `generar_datos_prueba`:

```python
def generar_datos_prueba(semilla=SEMILLA, cantidad_normales=5):
    rng = random.Random(semilla)
    datos = []
    for _ in range(cantidad_normales):
        datos.append(("Normal", str(rng.randint(2, 25)), True, "-"))   # claves típicas
    datos += [
        ("Límite",   "1",   True,  "-"),
        ("Límite",   "26",  True,  "-"),
        ("Límite",   "0",   False, MENSAJES["clave"]),
        ("Límite",   "27",  False, MENSAJES["clave"]),
        ("Negativo", "-3",  False, MENSAJES["clave"]),
        ("Negativo", "3.5", False, MENSAJES["clave"]),
        ("Negativo", "tres",False, MENSAJES["clave"]),
        ("Error",    "",    False, MENSAJES["clave"]),
        ("Error",    "   ", False, MENSAJES["clave"]),
    ]
    return datos
```

Puedes hacer una segunda lista `DATOS_MENSAJE` (normal `"Hola"`, error `""`, `"   "`, negativo `"\t"` …) si quieres
probar también `validar_mensaje`.

✔ **Verifica:** existen los 4 tipos (`Normal`, `Límite`, `Negativo`, `Error`); el checklist lo exige.

---

## Paso 11. Sección 10: Ejecución automatizada (unittest)

### 11.1 La clase de pruebas

Igual que `PruebasPuntoYFama`, crea `PruebasCifradoCesar(unittest.TestCase)` con **un método `test_cpXX_...` por caso**.
Usa la variable global `SUT`. Hay dos estilos de prueba; usa el que corresponda al caso:

```python
SUT = sut_v1

class PruebasCifradoCesar(unittest.TestCase):

    # Estilo 1: prueba de unidad (funciones puras) → RF-07..RF-13, RF-15
    def test_cp18_cifrar_simple(self):
        self.assertEqual(SUT.cifrar("hola", 3), "krñd")

    def test_cp21_ida_y_vuelta_26_claves(self):
        for k in range(1, 27):
            with self.subTest(clave=k):
                self.assertEqual(SUT.descifrar(SUT.cifrar("El ñandú", k), k), "El ñandu")

    # Estilo 2: prueba de sesión (consola simulada) → RF-01..RF-06, RF-14, RF-16, RF-17
    def test_cp07_rechaza_mensaje_solo_espacios(self):
        salida, _ = simular_sesion(SUT, ["1", "   ", "hola", "3", "4"])
        self.assertIn(MENSAJES["mensaje"], salida)

    def test_cp33_cuenta_mensajes_procesados(self):
        salida, app = simular_sesion(SUT, ["1", "hola", "3", "3", "krñd", "5", "4"])
        self.assertEqual(app.procesados, 2)                      # caja gris
        self.assertTrue(any("2" in linea for linea in salida[-2:]))

    # ... un método por cada CP del catálogo
```

Consejos:
- Para **orden** (CP-08) busca los índices: `salida.index(pedido_mensaje) < salida.index(pedido_clave)`.
- Para **"uno debajo del otro"** (CP-29) busca la línea que contiene `hola` y verifica que la siguiente contiene `krñd`.
- Si la v1.0 tiene el defecto sin módulo, CP-22 dará **ERROR** (excepción), no FAIL. La función `ejecutar_pruebas` del
  profesor ya cuenta `failures + errors`, así que igual queda como "Falló".
- Si un defecto produce un bucle infinito, `simular_sesion` lanza `RuntimeError` y la prueba falla en vez de colgar el
  notebook. Por eso es importante.

Al final de la celda copia la verificación del profesor (cambia el nombre de la clase):

```python
metodos = [m for m in dir(PruebasCifradoCesar) if m.startswith("test_cp")]
ids_automatizados = {"CP-" + re.search(r"test_cp(\d+)", m).group(1) for m in metodos}
assert ids_automatizados == {c["id"] for c in CASOS}, "El catálogo y las pruebas no coinciden"
```

> Ojo con los ID: usa siempre dos dígitos (`CP-01`, no `CP-1`) y nombra los métodos `test_cp01_...`, o la expresión
> regular no casará.

### 11.2 Ejecución

Copia `ejecutar_pruebas` y `resumen` (celda `[43]`) sin cambios, ejecuta `resultados_v1 = ejecutar_pruebas(sut_v1)` y
adapta `probar_datos` (celda `[46]`) para que use `sut.validar_clave(dato)`.

✔ **Verifica:** fallan **exactamente** los casos que esperas por tus defectos sembrados. Si falla otro, o tu v1.0 tiene
un defecto no planeado (¡bien! regístralo) o el caso está mal escrito (corrígelo). Anota cuál de las dos fue.

---

## Paso 12. Sección 11: Matriz de trazabilidad

Copia la celda `[48]` sin cambios. Recorre `REQUISITOS` y `CASOS`, así que funciona sola.

✔ **Verifica:** cobertura 17/17 = 100 % y los RF "Con fallos" son justamente los que rompen tus defectos sembrados.
Escribe en markdown una conclusión de 2–3 líneas: qué RF quedaron sin verificar y por qué.

---

## Paso 13. Sección 12: Gestión de defectos

1. Copia `ESTADOS`, la clase `Defecto` y `mostrar_defectos` (celda `[50]`) sin cambios.
2. **Registro:** crea la lista `defectos` agrupando los casos fallidos que tienen el **mismo síntoma**. Ejemplo:

```python
defectos = [
    Defecto("DEF-01", "La ñ no forma parte del alfabeto: n+1 da o",
            ["CP-18", "CP-19", "CP-20", "CP-25"],   # ← los que realmente fallen en tu ejecución
            "Cifrar 'n' con clave 1. Se espera 'ñ' y se obtiene 'o'."),
    Defecto("DEF-02", "La clave 26 se rechaza",
            ["CP-11"],
            "Validar la clave '26'. Se espera válida y se obtiene el mensaje de error."),
    # ...
]
```

   Copia la verificación `assert registrados == fallidos_v1`: te obliga a no dejar fallos sin registrar.
3. **Clasificación, análisis y asignación:** diccionario `CLASIFICACION` con severidad, prioridad y **causa raíz
   técnica** (por ejemplo: *"Se usa `range(1, 26)`, que excluye el 26"*). Guarda `criticos_abiertos_v1`.
4. **Corrección:** escribe la **v1.1** (funciones `_v2` y `AplicacionV2`) con un comentario `# corrige DEF-XX` en cada
   cambio, crea `sut_v2` y avanza los defectos a "Corregido".
5. **Verificación y regresión:** `resultados_v2 = ejecutar_pruebas(sut_v2)`, `probar_datos(sut_v2, ...)` y el cálculo de
   `fallos_nuevos` (copia la celda `[59]`).
6. **Cierre:** copia la celda `[61]`.

✔ **Verifica:** todos los defectos terminan en "Closed" y `fallos_nuevos` es "ninguno". Si quieres demostrar más
dominio, deja **un** defecto mal corregido en v1.1 para mostrar que se queda en "Corregido" y vuelve al desarrollador
(explícalo en markdown).

---

## Paso 14. Sección 13: Criterios de parada

Copia `CRITERIOS` y `evaluar_parada` (celda `[63]`) sin cambios; usa `REQUISITOS` con tu marca de "crítico".
Ejecuta para v1.0 (debe dar **NO SE PUEDE LIBERAR**) y para v1.1 (debe dar **SE PUEDE LIBERAR**).

✔ **Verifica:** escribe una frase interpretando el resultado (por qué v1.0 no se libera: qué criterio incumple).

---

## Paso 15. Sección 14: Revisión y aprobación

Copia la celda `[65]`. Ajusta:
- El nombre de los integrantes en `revisado_por` / `aprobado_por` (o deja "(simulado)" como el profesor).
- Si agregaste o quitaste criterios u objetivos, ajusta los números del `CHECKLIST` (`len(OBJETIVOS) == 7`, etc.).
- Agrega un punto propio, por ejemplo: `("Los supuestos están documentados", len(SUPUESTOS) > 0)` si guardaste los
  supuestos del Paso 0.3 en una variable `SUPUESTOS`.

✔ **Verifica:** la decisión es "Aprobado".

---

## Paso 16. Sección 15: Documento del plan

Copia `md_tabla` y `generar_documento_plan` (celda `[67]`) y cambia **todo el texto fijo** de Punto y Fama:
- Título: "Plan de pruebas: Cifrado César".
- Introducción: describe la app (consola, alfabeto de 27 letras, fin educativo).
- Entorno: igual (PC, Python 3, Jupyter/Colab, sin red).
- Datos: "Fuente: generador con semilla fija y valores escritos a mano" con tus tipos.
- Riesgos: usa tu lista `riesgos` y `defectos`.
- Agrega una sección **"Supuestos"** después de la Introducción con la tabla del Paso 0.3.

✔ **Verifica:** busca con Ctrl+F en el notebook las palabras **"Punto", "Fama", "secreto", "intento", "REQ-"**. Si
aparecen, quedó texto del profesor sin adaptar.

---

## Paso 17. Sección 16: Herramientas

Copia la celda `[69]` y actualiza la columna "Dónde la usamos" con tus números de sección. Puedes añadir
`pytest` y `unittest.mock` como alternativa para probar `input()`/`print()` reales.

---

## Lista final de entrega

- [ ] Título corregido a "Cifrado César"; sin restos de "Punto y Fama".
- [ ] "Restart Kernel & Run All" ejecuta todo sin excepciones (los fallos de unittest de v1.0 son esperados).
- [ ] 7 objetivos medibles, alcance dentro/fuera, 7 enfoques justificados.
- [ ] FMEA con RPN y nivel; los riesgos altos tienen casos de prioridad Alta.
- [ ] Estimación bottom-up + PERT, cronograma y Gantt con fechas reales.
- [ ] 3 técnicas de diseño mostradas con ejemplos de César (equivalencia, límites, tabla de decisión).
- [ ] Catálogo con un caso por lo menos por cada RF (cobertura 100 %).
- [ ] Datos de prueba de los 4 tipos.
- [ ] Una prueba automática por caso (el `assert` de catálogo vs pruebas pasa).
- [ ] Matriz de trazabilidad v1.0, defectos registrados → cerrados, regresión en v1.1.
- [ ] Criterios de parada: v1.0 no se libera, v1.1 sí.
- [ ] Checklist de revisión "Aprobado" y documento final generado.
- [ ] Supuestos/ambigüedades documentados.

## Errores comunes a evitar

1. **Alfabeto de 26 letras en el oráculo.** Si tú mismo calculas los esperados sin la ñ, tus pruebas "pasarán" con
   un programa malo. Ejemplo: `hola` + 3 es `krñd`, **no** `krod`.
2. **Probar solo con `print` mirando la pantalla.** Eso es prueba manual; la metodología pide `assert` automáticos.
3. **Olvidar el `"4"` final** en las sesiones simuladas.
4. **Copiar celdas sin ejecutar en orden.** Varias funciones usan variables globales (`SUT`, `CASOS`, `resultados_v1`).
5. **Que los defectos sembrados no tengan relación con el FMEA.** Cada defecto debería poder rastrearse:
   riesgo (FMEA) → caso (catálogo) → fallo (ejecución) → defecto (DEF) → corrección (v1.1) → cierre.
   Esa cadena es la idea central de todo el plan.
