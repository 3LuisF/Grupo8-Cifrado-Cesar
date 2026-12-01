# Guía paso a paso: Plan de pruebas del Cifrado César (Grupo 8)

Esta guía te dice **qué hacer en cada celda** de `proyecto.ipynb` para replicar la metodología del notebook
*Sesion07_Punto_y_Fama_Test_Planning*, pero aplicada a tu sistema (Cifrado César, RF-01 a RF-17).

Cada paso tiene:
- **Qué es** (el concepto, en una línea).
- **Qué hacer** (las celdas que debes crear).
- **Cómo se ve en César** (el código completo de la celda, listo para pegar).
- **✔ Verifica** (cómo saber que el paso quedó bien antes de seguir).

> Regla de oro: en Punto y Fama **cada sección produce una variable de Python** (`OBJETIVOS`, `ALCANCE_DENTRO`, `riesgos`,
> `CASOS`, ...) y la sección 15 junta todas esas variables en el documento final. Haz lo mismo: si una sección no deja
> una variable, el documento final no la podrá usar.

> Todo el código de esta guía se ejecutó completo, en orden, antes de escribirla. Con él, la v1.0 falla
> **exactamente 11 de 33 casos** (CP-07, 11, 17, 18, 19, 20, 21, 22, 24, 25, 26) y la v1.1 pasa **33 de 33**.
> Si tu notebook da otros números, compara tu celda con la de la guía.

---

## Paso 0. Antes de empezar

### 0.1 Mapa de equivalencias Punto y Fama → Cifrado César

| En Punto y Fama | En tu proyecto |
|---|---|
| `REQ-01` … `REQ-08` (8 requisitos) | `RF-01` … `RF-17` (17 requisitos, ya los tienes en `REQUISITOS`) |
| `generar_secreto`, `validar_intento`, `evaluar`, `PartidaV1` | `quitar_tildes`, `desplazar`, `cifrar`, `descifrar`, `probar_todas`, `validar_opcion`, `validar_mensaje`, `validar_clave`, `AplicacionV1` |
| "Una partida simulada" con una lista de intentos | "Una sesión simulada" con una lista de entradas del usuario (opción, mensaje, clave…) |
| Límites: longitud 3/4/5, intento 10/11 | Límites: clave 0/1/26/27, opción 0/5, letras `z`/`a` (vuelta circular), `n`/`ñ`/`o` |
| Tabla de decisión: ¿está en el secreto? ¿misma posición? | Tabla de decisión: ¿es letra del alfabeto? ¿es mayúscula? ¿pasa de la z / de la a? |
| 22 casos (CP-01 … CP-22) | 33 casos (CP-01 … CP-33) |
| 4 defectos sembrados (DEF-01 … DEF-04) | 5 defectos sembrados (DEF-01 … DEF-05), uno por cada riesgo R-01 … R-05 del FMEA |
| `PruebasPuntoYFama` | `PruebasCifradoCesar` |
| `DATOS_PRUEBA` de intentos | `DATOS_PRUEBA` de claves |

### 0.2 Estructura de celdas: igual que Punto y Fama

Los encabezados del notebook deben ser **los mismos del profesor**, no "Paso X" de esta guía:

| Celda(s) del profesor | Encabezado en tu notebook |
|---|---|
| [0] | `# Planificación de pruebas aplicada: el programa "Cifrado César"` + Cómo usarlo + Nota |
| [1] | `## Fases del plan` (el diagrama; ya lo tienes) |
| [2]–[3] | `### Preparación` |
| [4]–[10] | `## 1. Introducción y sistema bajo prueba` (con `### Reglas del Cifrado César`, `### Versión 1.0 del programa`, `### Una sesión simulada`) |
| [11]–[13] | `## 2. Objetivos de prueba` |
| [14]–[15] | `## 3. Alcance de las pruebas` |
| [16]–[19] | `## 4. Enfoque de pruebas` + `### Caja negra frente a caja blanca` |
| [20]–[21] | `## 5. Análisis de riesgos (FMEA)` |
| [22]–[23] | `## 6. Recursos y estimación` |
| [24]–[27] | `## 7. Cronograma` |
| [28]–[36] | `## 8. Diseño de casos de prueba` (técnicas 1, 2, 3, catálogo, pasos 6 a 9) |
| [37]–[39] | `## 9. Datos de prueba` |
| [40]–[46] | `## 10. Ejecución automatizada` |
| [47]–[48] | `## 11. Matriz de trazabilidad` |
| [49]–[61] | `## 12. Gestión de defectos` (pasos 1 a 7) |
| [62]–[63] | `## 13. Criterios de parada` |
| [64]–[65] | `## 14. Revisión y aprobación del plan` |
| [66]–[67] | `## 15. Documento del plan de pruebas` |
| [68]–[69] | `## 16. Herramientas` |

Cada sección del profesor tiene **una celda markdown que explica el concepto** y **una o más celdas de código** que
producen la variable. Mantén ese patrón: markdown de teoría → código → (opcional) markdown de interpretación.

### 0.3 Correcciones al `proyecto.ipynb` actual

1. El título dice "Cifrado Cesar" (sin tilde) → **"Cifrado César"**.
2. Agrega debajo del título el párrafo de "Cómo usarlo" y la "Nota" (como en la celda [0] del profesor):

   > **Cómo usarlo:** ejecuta las celdas en orden, de arriba hacia abajo. Solo se usan la biblioteca estándar de Python
   > y pandas.
   >
   > **Nota:** algunas pruebas van a fallar a propósito. El programa tiene errores sembrados para que los encuentres y
   > los gestiones.

3. Hoy tienes **dos** funciones `tabla` (una con HTML en la celda de requisitos y otra con pandas en la de preparación).
   Deja solo la de pandas, en la celda de Preparación, y mueve `REQUISITOS` **después** de las reglas del cifrado
   (orden del profesor: Preparación → Introducción → Reglas → Requisitos → Versión 1.0).
4. Revisa la columna **Crítico**. Hoy marcaste como críticos RF-02, 04, 06, 07, 09, 10, 11 y 15. Pregúntate:
   *si este requisito falla, ¿la aplicación deja de servir para su propósito?* Por ejemplo, RF-12 (mayúsculas) **no** es
   crítico (el mensaje se entiende), pero RF-11 (vuelta circular) **sí** (con una `z` el programa puede romperse).
   Escribe esa justificación en una celda markdown: te la pueden preguntar. (La guía usa tu marcación tal cual.)

### 0.4 Supuestos sobre los requisitos (trabajo de tester)

Un buen tester detecta lo que el requisito **no dice**. Crea una celda markdown `### Supuestos` al final de la sección 1
y una celda de código con la variable `SUPUESTOS` (la usarán la revisión y el documento final).

```python
SUPUESTOS = [
    ("S-1", "¿Cómo se escriben las opciones del menú?", "Con los números 1, 2, 3 y 4. Se ignoran espacios a los lados."),
    ("S-2", "¿Una clave con espacios (' 3 ') o con signo ('+3', '03') es válida?",
     "Sí: se acepta todo lo que int() de Python convierte a un entero entre 1 y 26."),
    ("S-3", "¿Un mensaje sin letras ('123 ?!') es válido?", "Sí: RF-05 solo prohíbe vacío o solo espacios. Sale igual."),
    ("S-4", "¿Las mayúsculas con tilde (Á) también se normalizan?", "Sí: RF-08 dice 'las vocales con tilde', sin excluir mayúsculas."),
    ("S-5", "¿Qué pasa con ü y letras extranjeras (ç, à)?", "Se dejan sin cambios: no están en el alfabeto de 27 letras."),
    ("S-6", "¿'Probar todas las claves' cuenta como mensaje procesado (RF-17)?",
     "Sí, cuenta 1. Las entradas inválidas no cuentan."),
    ("S-7", "En RF-14, ¿el texto de entrada se muestra con tildes o normalizado?",
     "Se muestra tal como lo escribió el usuario; el resultado sale sin tildes."),
]
tabla(["ID", "Pregunta abierta", "Supuesto adoptado"], SUPUESTOS)
```

---

## Paso 1. Preparación (equivale a las celdas [2]–[3])

**Qué es:** importar módulos, fijar semilla y fecha, y definir la función `tabla`.

**Qué hacer:** markdown `### Preparación` (copia el texto del profesor sobre la semilla) y esta celda de código.
`random` casi no se usa (el César es determinista), pero lo necesita el generador de datos del Paso 10.

```python
import random
import re
import inspect
import unittest
from dataclasses import dataclass, field
from datetime import date, timedelta
from types import SimpleNamespace

import pandas as pd
from IPython.display import display

SEMILLA = 2026
FECHA_INICIO = date(2026, 11, 23)  # lunes; fecha fija para que el cronograma sea reproducible


def tabla(encabezados, filas):
    """Muestra una tabla con formato de pandas, texto a la izquierda y columnas ajustadas al contenido."""
    df = pd.DataFrame([list(f) for f in filas], columns=list(encabezados))
    df.index = range(1, len(df) + 1)  # índice desde 1

    estilos = [
        {"selector": "", "props": [("width", "auto"), ("table-layout", "auto")]},
        {"selector": "th", "props": [("text-align", "left"), ("white-space", "nowrap")]},
        {"selector": "td", "props": [("text-align", "left"), ("white-space", "nowrap")]},
    ]

    display(df.style.set_table_styles(estilos))


print("Preparación lista. Semilla:", SEMILLA)
```

✔ **Verifica:** "Restart & Run All" no da errores hasta aquí.

---

## Paso 2. Sección 1: Introducción y sistema bajo prueba (celdas [4]–[10])

### 2.1 Celdas markdown
- `## 1. Introducción y sistema bajo prueba`: qué es un plan de pruebas, SDLC, defecto, SUT (reutiliza el texto del
  profesor; cambia la última línea por "el sistema bajo prueba es la aplicación Cifrado César").
- `### Reglas del Cifrado César`: resume el modelo verbal del PDF en viñetas:
  - Alfabeto español de 27 letras: `abcdefghijklmnñopqrstuvwxyz` (la `ñ` va en la posición 14, contando desde 0).
  - La clave es un entero entre 1 y 26 (0 y 27 dejarían el mensaje igual).
  - Cifrar = avanzar cada letra *clave* posiciones; descifrar = retroceder.
  - El alfabeto es circular (después de la `z` viene la `a`).
  - Solo cambian las letras; mayúsculas siguen mayúsculas; tildes se quitan antes.
  - **Ejemplo:** `hola` con clave 3 → `krñd` (la `l` pasa a `ñ`, no a `o`, porque la ñ cuenta).
  - Cierra con la frase del profesor: *"Los requisitos son las reglas que el programa debe cumplir. Cada uno tiene un
    identificador (RF-01, RF-02...) para poder rastrearlo."*
- Celda de código `REQUISITOS` (la que ya tienes, mostrada con `tabla`).

### 2.2 Versión 1.0 del programa (celdas [7]–[8])

Markdown `### Versión 1.0 del programa` con el aviso del profesor:

> Esta es la primera versión del programa. Así la entrega el equipo de desarrollo.
> **Importante:** esta versión contiene defectos sembrados a propósito. No los busques todavía. El plan de pruebas los
> irá descubriendo. El código tiene cuatro partes: constantes y textos, transformación del texto (tildes y
> desplazamiento), validación de entradas, y una clase `Aplicacion` que controla la consola.

En Punto y Fama el profesor entregó el código. En tu caso **lo escribes tú**. Dos decisiones clave:

**Decisión A: separar la lógica de la consola (diseño para la prueba).**
Una aplicación que usa `input()` y `print()` directamente es difícil de probar automáticamente. Por eso:
- La lógica va en **funciones puras** (reciben datos, devuelven datos, no imprimen).
- La consola va en una clase `AplicacionV1` que **recibe** las funciones de leer y escribir. En uso real le pasas
  `input` y `print`; en las pruebas le pasas funciones falsas que leen de una lista.
- La clase guarda las funciones de lógica como **atributos de clase**. Así, en la v1.1, `AplicacionV2` hereda de
  `AplicacionV1` y solo reemplaza las funciones corregidas (no hay que copiar toda la clase).

**Decisión B: sembrar defectos en la v1.0.**
La metodología necesita que algunas pruebas fallen; si no, las secciones 12 (defectos) y 13 (parada) quedan vacías.
Se siembran **5 defectos**, uno por cada riesgo R-01 … R-05 de tu FMEA:

| Defecto | Cómo está sembrado en v1.0 | Requisito | Riesgo |
|---|---|---|---|
| DEF-01 | `ALFABETO_V1` tiene 26 letras (sin ñ) | RF-09, RF-10, RF-12 | R-01 |
| DEF-02 | `ALFABETO_V1[i + pasos]` sin `% len(...)` → `IndexError` al pasar de la z | RF-10, RF-11 | R-02 |
| DEF-03 | `clave in range(1, 26)` (error de "uno menos": excluye el 26) | RF-07 | R-03 |
| DEF-04 | `if valor == ""` en lugar de `if valor.strip() == ""` | RF-05 | R-04 |
| DEF-05 | `str.maketrans("áéíóú", "aeiou")` (olvida las mayúsculas) | RF-08 | R-05 |

> **Por qué estos y no otros:** cada defecto hace fallar casos **distintos**, así ninguno tapa a otro. Fíjate en un
> detalle de caja blanca que vale oro en la sustentación: sin `%`, retroceder desde la `a` (`descifrar("abc", 3)`)
> **funciona por casualidad**, porque en Python `lista[-3]` es válido. Por eso CP-23 pasa en v1.0 y CP-22 no.

> **Importante:** tu `proyecto.ipynb` actual tiene una v1.0 casi correcta (solo trae el defecto DEF-05). Reemplaza esa
> celda por esta. Si no, las secciones 10 a 13 no tendrán qué mostrar y tu FMEA (que ya menciona DEF-01 … DEF-05)
> no coincidirá con la ejecución.

```python
ALFABETO = "abcdefghijklmnñopqrstuvwxyz"   # 27 letras: el alfabeto correcto del modelo verbal
CLAVE_MIN, CLAVE_MAX = 1, 26
OPCIONES = {"1": "Cifrar", "2": "Descifrar con clave", "3": "Probar todas las claves", "4": "Salir"}
PEDIR = {
    "opcion": "Elige una opción (1-4): ",
    "mensaje": "Escribe el mensaje: ",
    "clave": "Escribe la clave (1-26): ",
}
MENSAJES = {
    "opcion": "Opción no válida. Escribe un número del 1 al 4.",
    "mensaje": "El mensaje no puede estar vacío ni tener solo espacios.",
    "clave": "La clave debe ser un número entero entre 1 y 26.",
}
BIENVENIDA = ("Bienvenido al Cifrado César. Cada letra del mensaje se cambia por la que está "
              "tantas posiciones más adelante en el alfabeto como indique la clave.")

ALFABETO_V1 = "abcdefghijklmnopqrstuvwxyz"


def quitar_tildes_v1(texto):
    return texto.translate(str.maketrans("áéíóú", "aeiou"))


def desplazar_v1(texto, pasos):
    resultado = []
    for c in texto:
        if c.lower() in ALFABETO_V1:
            nueva = ALFABETO_V1[ALFABETO_V1.index(c.lower()) + pasos]
            resultado.append(nueva.upper() if c.isupper() else nueva)
        else:
            resultado.append(c)
    return "".join(resultado)


def cifrar_v1(texto, clave):
    return desplazar_v1(quitar_tildes_v1(texto), clave)


def descifrar_v1(texto, clave):
    return desplazar_v1(quitar_tildes_v1(texto), -clave)


def probar_todas_v1(texto):
    return [(k, descifrar_v1(texto, k)) for k in range(CLAVE_MIN, CLAVE_MAX + 1)]


def validar_opcion_v1(valor):
    valor = valor.strip()
    if valor in OPCIONES:
        return True, valor
    return False, MENSAJES["opcion"]


def validar_mensaje_v1(valor):
    if valor == "":
        return False, MENSAJES["mensaje"]
    return True, valor


def validar_clave_v1(valor):
    try:
        clave = int(valor)
    except ValueError:
        return False, MENSAJES["clave"]
    if clave in range(1, 26):
        return True, clave
    return False, MENSAJES["clave"]


class AplicacionV1:
    validar_opcion = staticmethod(validar_opcion_v1)
    validar_mensaje = staticmethod(validar_mensaje_v1)
    validar_clave = staticmethod(validar_clave_v1)
    cifrar = staticmethod(cifrar_v1)
    descifrar = staticmethod(descifrar_v1)
    probar_todas = staticmethod(probar_todas_v1)

    def __init__(self, leer=input, escribir=print):
        self.leer, self.escribir = leer, escribir
        self.procesados = 0

    def pedir(self, que, validar):
        while True:
            valido, resultado = validar(self.leer(PEDIR[que]))
            if valido:
                return resultado
            self.escribir(resultado)  # mensaje de error

    def mostrar_menu(self):
        self.escribir("MENÚ")
        for numero, nombre in OPCIONES.items():
            self.escribir(f"  {numero}. {nombre}")

    def ejecutar(self):
        self.escribir(BIENVENIDA)
        while True:
            self.mostrar_menu()
            opcion = self.pedir("opcion", self.validar_opcion)
            if opcion == "4":
                self.escribir(f"Mensajes procesados en la sesión: {self.procesados}")
                self.escribir("Hasta pronto.")
                return
            mensaje = self.pedir("mensaje", self.validar_mensaje)
            if opcion == "1":
                clave = self.pedir("clave", self.validar_clave)
                self.escribir(f"Texto claro:   {mensaje}")
                self.escribir(f"Texto cifrado: {self.cifrar(mensaje, clave)}")
            elif opcion == "2":
                clave = self.pedir("clave", self.validar_clave)
                self.escribir(f"Texto cifrado: {mensaje}")
                self.escribir(f"Texto claro:   {self.descifrar(mensaje, clave)}")
            else:
                for clave, texto in self.probar_todas(mensaje):
                    self.escribir(f"Clave {clave:>2}: {texto}")
            self.procesados += 1


# Agrupamos la versión en un solo objeto para poder probarla completa
sut_v1 = SimpleNamespace(nombre="v1.0", quitar_tildes=quitar_tildes_v1, desplazar=desplazar_v1,
                         cifrar=cifrar_v1, descifrar=descifrar_v1, probar_todas=probar_todas_v1,
                         validar_opcion=validar_opcion_v1, validar_mensaje=validar_mensaje_v1,
                         validar_clave=validar_clave_v1, Aplicacion=AplicacionV1)
print("Versión cargada:", sut_v1.nombre)
```

> Contrato de las funciones de validación (lo usan las pruebas y los datos de prueba): devuelven
> `(True, valor_convertido)` si el dato es válido, o `(False, mensaje_de_error)` si no lo es.
> Ojo: la variable `MENSAJES` está aquí y no en la sección 9 como en Punto y Fama, porque la aplicación la necesita
> para mostrar los errores. Es una diferencia intencional.

### 2.3 Una sesión simulada (equivale a "Una partida simulada", celdas [9]–[10])

Markdown `### Una sesión simulada`, adaptando el texto del profesor:

> El notebook no pide datos al usuario. En su lugar, simula una sesión con una lista de entradas ya definidas: la
> función `leer` toma la siguiente entrada de la lista y la función `escribir` guarda cada línea en una lista `salida`.
> Observa las respuestas de la aplicación. ¿Te parecen correctas según las reglas?

Esta función es la herramienta clave de todo el notebook (la usan los casos de sesión del Paso 11):

```python
def simular_sesion(sut, entradas):
    """Ejecuta la aplicación con entradas predefinidas y devuelve (líneas de salida, aplicación)."""
    pendientes = iter(entradas)
    salida = []

    def leer(texto_pedido=""):
        salida.append(texto_pedido)  # el pedido también queda en la salida, como en la consola
        try:
            return next(pendientes)
        except StopIteration:
            raise RuntimeError("La aplicación pidió más datos de los previstos (¿bucle infinito?)")

    def escribir(*partes):
        salida.append(" ".join(str(p) for p in partes))

    app = sut.Aplicacion(leer=leer, escribir=escribir)
    app.ejecutar()
    return salida, app


salida, app = simular_sesion(sut_v1, ["1", "Hola Mundo", "3", "3", "krñd", "4"])
print("\n".join(salida))
```

Las entradas significan: opción 1 (cifrar), mensaje, clave 3, opción 3 (probar todas), mensaje, opción 4 (salir).
**Toda sesión simulada debe terminar con `"4"`** o la aplicación seguirá pidiendo datos (y `simular_sesion` lanzará
`RuntimeError` en vez de colgar el notebook).

✔ **Verifica:** la salida muestra la bienvenida, el menú, `Texto cifrado: Krod Pxqgr` (¡mal! debería ser
`Krñd Oxpgr`), la lista de 26 claves y "Mensajes procesados en la sesión: 2". Termina con la pregunta del profesor:
*¿te parecen correctas las respuestas?* El lector atento notará que la `l` no pasó a `ñ`.

---

## Paso 3. Sección 2: Objetivos de prueba (celdas [11]–[13])

**Qué es:** convertir los 7 objetivos generales en objetivos **medibles** (métrica + meta).

**Qué hacer:** una celda markdown con la teoría y la lista de 7 objetivos generales (cópiala del profesor), una celda
de código con `OBJETIVOS` **mostrada con `tabla`** (no como tabla markdown: el documento final la lee de la variable),
y la celda de ejercicio.

```python
OBJETIVOS = [
    ("Cumplir los requisitos",
     "Cada requisito RF-01 a RF-17 tiene al menos un caso de prueba que pasa.",
     "Cobertura de requisitos = 100 %"),
    ("Identificar defectos",
     "Encontrar los defectos de la versión 1.0 antes de entregarla.",
     "Defectos registrados y analizados = 100 % de los fallos"),
    ("Verificar la funcionalidad",
     "Cifrar y luego descifrar con la misma clave devuelve el mensaje (sin tildes) para las 26 claves.",
     "Ida y vuelta correcta = 26/26 claves"),
    ("Asegurar la calidad",
     "La versión que se entrega pasa casi todas las pruebas.",
     "Casos que pasan >= 95 %"),
    ("Reducir el riesgo de fallos",
     "Los riesgos con RPN alto tienen casos de prueba de prioridad alta.",
     "Riesgos altos cubiertos = 100 %"),
    ("Asegurar la seguridad",
     "La app es educativa y no protege datos reales. Se verifica que ninguna entrada inválida "
     "(opción, mensaje o clave) produzca un error no controlado.",
     "Excepciones no controladas con entradas inválidas = 0"),
    ("Aumentar la satisfacción del usuario",
     "Cada entrada inválida muestra un mensaje claro y vuelve a pedir el dato.",
     "Entradas inválidas sin mensaje de error = 0"),
]

tabla(["Objetivo", "Objetivo medible para Cifrado César", "Métrica y meta"], OBJETIVOS)
```

Celda de ejercicio (como la [13] del profesor):

```python
# Ejemplo: mi_objetivo = ('Rendimiento', 'Cifrar un mensaje de 10 000 caracteres es rápido', 'Tiempo < 50 ms')
# Escribe tu solución aquí.
```

✔ **Verifica:** `len(OBJETIVOS) == 7` (el checklist del Paso 15 lo comprobará). Borra la celda suelta
`len(OBJETIVOS) == 7` y la tabla markdown duplicada que tienes hoy: el checklist ya hace esa revisión.

---

## Paso 4. Sección 3: Alcance (celdas [14]–[15])

**Qué es:** qué se prueba y qué no, justificado por complejidad, riesgo y recursos.

Markdown: copia la teoría del profesor (tres factores: complejidad, riesgo, recursos; el alcance se revisa).

```python
ALCANCE_DENTRO = [
    ("Menú y navegación", "RF-01, RF-02, RF-03, RF-16", "Complejidad media: muchos caminos de entrada"),
    ("Captura y validación de datos", "RF-04, RF-05, RF-06, RF-07", "Riesgo alto: errores de límite en la clave"),
    ("Normalización de tildes", "RF-08", "Riesgo alto: vocales con tilde quedan sin cifrar"),
    ("Cifrado y descifrado", "RF-09, RF-10, RF-11", "Riesgo alto: lógica central; la ñ y la vuelta circular"),
    ("Conservación del formato", "RF-12, RF-13", "Riesgo medio: altera la lectura del mensaje"),
    ("Presentación de resultados", "RF-14, RF-15", "Complejidad media: 26 resultados con su clave"),
    ("Cierre y conteo de mensajes", "RF-17", "Riesgo medio: dato de cierre incorrecto"),
]

ALCANCE_FUERA = [
    ("Seguridad criptográfica real", "El modelo verbal dice que es educativo y fácil de romper"),
    ("Interfaz gráfica", "La aplicación es solo de consola"),
    ("Alfabetos distintos al español de 27 letras", "Fuera del alcance definido en el modelo verbal"),
    ("Guardar mensajes en archivos", "No es un requisito"),
    ("Pruebas de estrés con textos enormes", "No hay requisito de carga; solo un objetivo acotado de 10 000 caracteres"),
]

print("DENTRO DEL ALCANCE")
tabla(["Funcionalidad", "Requisitos", "Justificación"], ALCANCE_DENTRO)
print("\nFUERA DEL ALCANCE")
tabla(["Funcionalidad", "Motivo"], ALCANCE_FUERA)
```

Agrega una línea markdown al final: *"Este alcance se lee junto con los supuestos S-1 a S-7 de la sección 1."*

✔ **Verifica:** los 17 RF aparecen al menos una vez en `ALCANCE_DENTRO` (tu `assert` actual está bien; consérvalo).

---

## Paso 5. Sección 4: Enfoque de pruebas (celdas [16]–[19])

Markdown: copia la descripción de los 7 enfoques.

```python
ENFOQUE = [
    ("Caja negra", "Sí", "Los RF son claros; de ellos salen la mayoría de los casos"),
    ("Caja blanca", "Sí", "La función desplazar es corta; revisar su código revela riesgos (índices y alfabeto)"),
    ("Caja gris", "Parcial", "Se lee el atributo procesados de la aplicación para verificar el RF-17"),
    ("Manual", "Parcial", "Solo para la sesión simulada de la sección 1 y revisar que los textos se lean bien"),
    ("Automatizado", "Sí", "Las pruebas son rápidas y se repiten en cada versión (unittest)"),
    ("Exploratorio", "Parcial", "Una sesión corta con emojis, tabulaciones, ü, ç y mensajes muy largos"),
    ("Regresión", "Sí", "Se repiten todas las pruebas sobre la versión corregida"),
]
tabla(["Enfoque", "¿Se usa?", "Justificación para Cifrado César"], ENFOQUE)
```

### Caja negra frente a caja blanca (celdas [18]–[19])

Markdown, adaptado del profesor:

> Vamos a comparar los dos enfoques con la función `cifrar_v1`.
> - **Caja negra:** solo leemos el requisito y elegimos entradas con su resultado esperado.
> - **Caja blanca:** leemos el código y elegimos entradas que pongan a prueba cada línea. Aquí nos preguntamos:
>   ¿qué pasa cuando el índice se sale del alfabeto? ¿el alfabeto tiene las 27 letras?

Los casos de caja negra se eligen "típicos" (letras de la a a la m con claves pequeñas), como hizo el profesor con
`5678` y `4321`: pasan, y por eso dan una falsa confianza.

```python
print("CAJA NEGRA: casos elegidos solo con los requisitos")
casos_caja_negra = [("abc", 1, "bcd"), ("Cafe", 3, "Fdih")]
for texto, clave, esperado in casos_caja_negra:
    obtenido = cifrar_v1(texto, clave)
    print(f"  cifrar({texto!r}, {clave}): esperado {esperado!r}, obtenido {obtenido!r} ->",
          "coincide" if obtenido == esperado else "NO coincide")

print("\nCAJA BLANCA: primero leemos el código")
try:
    print(inspect.getsource(desplazar_v1))
except (OSError, TypeError):
    print("  (No se pudo mostrar el código en este entorno; revísalo en la celda de la versión 1.0)")

print("La línea del desplazamiento suma la clave al índice sin aplicar el módulo (%),")
print("y el alfabeto que usa no tiene la ñ. Entonces probamos esos dos bordes:")
for texto, clave, esperado in [("n", 1, "ñ"), ("xyz", 3, "abc")]:
    try:
        obtenido = repr(cifrar_v1(texto, clave))
    except Exception as error:
        obtenido = f"error {type(error).__name__}"
    print(f"  cifrar({texto!r}, {clave}): esperado {esperado!r}, obtenido {obtenido}")
print("\nLa caja blanca encontró un riesgo que la caja negra no detectó. Lo confirmaremos en la ejecución.")
```

Salida esperada: los dos de caja negra "coinciden"; los de caja blanca dan `'o'` en lugar de `'ñ'` e `IndexError`.

> Borra tu celda [24] actual ("en la v1.0 actual, tanto los casos de caja negra como los límites de caja blanca
> pasan..."): con la v1.0 sembrada ya no es cierta.

✔ **Verifica:** `len(ENFOQUE) == 7`.

---

## Paso 6. Sección 5: Análisis de riesgos (FMEA) (celdas [20]–[21])

**Qué es:** cada modo de fallo recibe Severidad, Ocurrencia y Detección (1–10). RPN = S × O × D.
Alto ≥ 200, Medio ≥ 100, Bajo < 100.

> **Atención: respeta la forma de la variable `riesgos` del profesor.** El checklist (`all(len(r) == 8 for r in riesgos)`)
> y el documento final (`r[6]` = RPN, `r[7]` = nivel) leen `riesgos` con 8 campos en este orden:
> `(ID, modo, requisito, S, O, D, RPN, nivel)`, ordenada de mayor a menor RPN. En tu notebook actual `riesgos` tiene
> otra forma (S, O, D sin calcular y la trazabilidad al final) y `filas_riesgos` tiene 10 campos: el documento final
> mostraría D y la trazabilidad en lugar de RPN y nivel. Usa los nombres del profesor: `MODOS_DE_FALLO` para los datos
> y `riesgos` para el resultado. La trazabilidad riesgo → caso va aparte, en `MITIGACION`.

```python
MODOS_DE_FALLO = [
    # (ID, modo de fallo, efecto, requisito, S, O, D)
    ("R-01", "La ñ no forma parte del alfabeto", "Letras mal desplazadas; el descifrado no recupera el mensaje",
     "RF-09", 9, 5, 6),
    ("R-02", "No hay vuelta circular al pasar de la z o de la a", "Error no controlado o letra incorrecta",
     "RF-11", 9, 5, 4),
    ("R-03", "Error en los límites de la clave (1 o 26)", "Se rechaza una clave válida o se acepta una inválida",
     "RF-07", 8, 6, 4),
    ("R-04", "Se acepta un mensaje de solo espacios", "Se procesa un mensaje que debía rechazarse",
     "RF-05", 7, 4, 5),
    ("R-05", "Las tildes no se normalizan (sobre todo en mayúsculas)", "Las vocales con tilde quedan sin cifrar",
     "RF-08", 7, 6, 5),
    ("R-06", "Se pierden las mayúsculas", "Texto cifrado con formato distinto", "RF-12", 5, 4, 5),
    ("R-07", "Se desplazan números o signos", "El mensaje pierde información", "RF-13", 6, 4, 6),
    ("R-08", "El contador cuenta entradas inválidas o no cuenta 'probar todas'", "Dato de cierre incorrecto",
     "RF-17", 7, 4, 7),
]


def nivel_riesgo(rpn):
    if rpn >= 200:
        return "Alto"
    if rpn >= 100:
        return "Medio"
    return "Bajo"


riesgos = []
for rid, modo, efecto, req, s, o, d in MODOS_DE_FALLO:
    rpn = s * o * d
    riesgos.append((rid, modo, req, s, o, d, rpn, nivel_riesgo(rpn)))

riesgos.sort(key=lambda r: r[6], reverse=True)
tabla(["ID", "Modo de fallo", "Req.", "S", "O", "D", "RPN", "Nivel"], riesgos)

# Ampliación propia: qué casos de prueba mitigan cada riesgo
MITIGACION = {
    "R-01": "CP-18, CP-19, CP-20, CP-25, CP-26",
    "R-02": "CP-21, CP-22, CP-23, CP-24",
    "R-03": "CP-10, CP-11, CP-12, CP-13, CP-14, CP-15",
    "R-04": "CP-06, CP-07",
    "R-05": "CP-16, CP-17",
    "R-06": "CP-25, CP-26",
    "R-07": "CP-27, CP-28",
    "R-08": "CP-33",
}
```

Resultado (ya calculado): R-01 = 270 (Alto), R-05 = 210 (Alto), R-08 = 196, R-03 = 192, R-02 = 180, R-07 = 144,
R-04 = 140 (Medios), R-06 = 100 (Medio).

Agrega un markdown `### Justificación de los riesgos altos` (ya lo tienes para R-01 y R-05; consérvalo).
Recuerda: **D alto = difícil de detectar**. Un `IndexError` se detecta fácil (D bajo); una letra mal desplazada en un
texto cifrado es difícil de notar a simple vista (D alto).

✔ **Verifica:** cada riesgo R-01 … R-05 corresponde a un defecto sembrado, y los riesgos altos (R-01, R-05) tienen
casos de prioridad **Alta** en el catálogo (Paso 9).

---

## Paso 7. Sección 6: Recursos y estimación (celdas [22]–[23])

Markdown: copia la teoría (5 tipos de recursos, bottom-up, juicio experto con PERT).

Cambia `"Analista"`, `"Desarrollador"` y `"Líder"` por los **nombres reales** de los integrantes (y en `RECURSOS`).

```python
RECURSOS = [
    ("Personal", "1 analista de pruebas, 1 desarrollador, 1 líder del proyecto (integrantes del grupo 8)"),
    ("Herramientas", "Python 3, unittest, pandas, Jupyter o Google Colab"),
    ("Infraestructura", "Un computador personal; no se necesitan servidores ni red"),
    ("Datos", "Claves normales, límite, negativas y de error (sección 9); mensajes de ejemplo de los casos"),
    ("Presupuesto", "Horas del personal (se calcula abajo)"),
]
tabla(["Recurso", "Detalle"], RECURSOS)

ACTIVIDADES = [
    # (ID, actividad, horas, depende de, responsable)
    ("A1", "Planificar y analizar riesgos", 6, [], "Analista"),
    ("A2", "Diseñar casos de prueba", 10, ["A1"], "Analista"),
    ("A3", "Preparar datos de prueba", 3, ["A2"], "Analista"),
    ("A4", "Automatizar pruebas", 12, ["A2"], "Analista"),
    ("A5", "Ejecutar pruebas v1.0", 3, ["A3", "A4"], "Analista"),
    ("A6", "Corregir defectos (v1.1)", 6, ["A5"], "Desarrollador"),
    ("A7", "Regresión y verificación", 3, ["A6"], "Analista"),
    ("A8", "Informe y cierre", 4, ["A7"], "Líder"),
]
horas_bottom_up = sum(a[2] for a in ACTIVIDADES)
print("\nEstimación bottom-up:", horas_bottom_up, "horas")

optimista, probable, pesimista = 36, 48, 72
horas_pert = (optimista + 4 * probable + pesimista) / 6
print(f"Juicio experto (PERT): {horas_pert:.1f} horas")

TARIFA_HORA = 50000  # pesos colombianos por hora (valor de ejemplo)
horas_plan = max(horas_bottom_up, horas_pert)
print(f"Horas planeadas (el mayor de los dos): {horas_plan:.1f}")
print(f"Presupuesto estimado: {horas_plan * TARIFA_HORA:,.0f} COP")
```

Con estos valores: bottom-up 47 h, PERT 50 h, plan 50 h, presupuesto 2.500.000 COP.

✔ **Verifica:** `len(RECURSOS) == 5` y los responsables son personas o roles de tu grupo.

---

## Paso 8. Sección 7: Cronograma (celdas [24]–[27])

Markdown: copia los 7 pasos del cronograma, la definición de dependencia y de Gantt.

Copia **sin cambios** la celda [25] (`HORAS_POR_DIA`, `sumar_dias_habiles`, cálculo de inicio/fin por dependencias,
`CRONOGRAMA` y Gantt de texto). Funciona sola porque lee `ACTIVIDADES` y `FECHA_INICIO`.

```python
HORAS_POR_DIA = 8


def sumar_dias_habiles(inicio, dias):
    """Avanza un número de días hábiles (lunes a viernes) desde una fecha."""
    fecha = inicio
    while dias > 0:
        fecha += timedelta(days=1)
        if fecha.weekday() < 5:
            dias -= 1
    return fecha


inicio_dia, fin_dia = {}, {}
for aid, nombre, horas, deps, resp in ACTIVIDADES:
    duracion = -(-horas // HORAS_POR_DIA)  # redondeo hacia arriba
    inicio_dia[aid] = max([fin_dia[d] for d in deps], default=0)
    fin_dia[aid] = inicio_dia[aid] + duracion

CRONOGRAMA = []
for aid, nombre, horas, deps, resp in ACTIVIDADES:
    fecha_ini = sumar_dias_habiles(FECHA_INICIO, inicio_dia[aid])
    fecha_fin = sumar_dias_habiles(FECHA_INICIO, fin_dia[aid] - 1)
    CRONOGRAMA.append((aid, nombre, resp, ", ".join(deps) or "-", fecha_ini, fecha_fin))

tabla(["ID", "Actividad", "Responsable", "Depende de", "Inicio", "Fin"], CRONOGRAMA)

total_dias = max(fin_dia.values())
print("\nDiagrama de Gantt (cada # es un día hábil)")
print(" " * 34 + "".join(str((d + 1) % 10) for d in range(total_dias)))
for aid, nombre, *_ in ACTIVIDADES:
    barra = "." * inicio_dia[aid] + "#" * (fin_dia[aid] - inicio_dia[aid])
    print(f"{aid} {nombre[:30]:<30} {barra.ljust(total_dias, '.')}")
print(f"\nDuración total: {total_dias} días hábiles, desde {FECHA_INICIO} hasta {CRONOGRAMA[-1][5]}")
```

Luego el markdown de matplotlib y la celda [27] (Gantt gráfico), cambiando solo el título:

```python
try:
    import matplotlib.pyplot as plt

    fig, ax = plt.subplots(figsize=(8, 3.5))
    for fila, (aid, nombre, *_) in enumerate(ACTIVIDADES):
        ax.barh(fila, fin_dia[aid] - inicio_dia[aid], left=inicio_dia[aid], color="#4C72B0")
    ax.set_yticks(range(len(ACTIVIDADES)))
    ax.set_yticklabels([f"{a[0]} {a[1]}" for a in ACTIVIDADES])
    ax.invert_yaxis()
    ax.set_xlabel("Días hábiles desde el inicio")
    ax.set_title("Cronograma de pruebas: Cifrado César")
    plt.tight_layout()
    plt.show()
except ImportError:
    print("matplotlib no está disponible. Usa el diagrama de texto de la celda anterior.")
```

Con las horas del Paso 7 salen 9 días hábiles: del lunes 23-nov-2026 al jueves 3-dic-2026 (A3 y A4 van en paralelo).

✔ **Verifica:** la fecha final cae antes de la fecha de entrega de tu proyecto. Si no, ajusta horas o paraleliza
actividades (cambia las dependencias) y explica el ajuste en markdown (es el paso 6 del cronograma: "revisar y ajustar").

---

## Paso 9. Sección 8: Diseño de casos de prueba (celdas [28]–[36])

Markdown `## 8. Diseño de casos de prueba`: definición de caso de prueba y los 9 pasos (cópialos).

### 9.1 Técnicas 1 y 2: partición de equivalencia y valores límite (celdas [29]–[30])

Markdown: copia las definiciones y cambia la última frase por *"En el Cifrado César, los límites son la clave (0, 1,
26 y 27), la opción del menú (0 y 5) y las letras de los bordes del alfabeto (z, a) y de la ñ (n, ñ, o)."*

```python
print("PARTICIÓN DE EQUIVALENCIA para las entradas")
tabla(["Variable", "Clase", "Tipo", "Ejemplo", "Resultado esperado"], [
    ("Opción", "Número del 1 al 4", "Válida", "2", "Aceptada"),
    ("Opción", "Número fuera del menú", "Inválida", "7", "Error y vuelve a pedir"),
    ("Opción", "No numérica o vacía", "Inválida", "x, (vacío)", "Error y vuelve a pedir"),
    ("Mensaje", "Al menos un carácter visible", "Válida", "hola", "Aceptado"),
    ("Mensaje", "Vacío", "Inválida", "(vacío)", "Error y vuelve a pedir"),
    ("Mensaje", "Solo espacios", "Inválida", "'   '", "Error y vuelve a pedir"),
    ("Clave", "Entero de 1 a 26", "Válida", "3", "Aceptada"),
    ("Clave", "Entero menor que 1", "Inválida", "-5", "Error y vuelve a pedir"),
    ("Clave", "Entero mayor que 26", "Inválida", "100", "Error y vuelve a pedir"),
    ("Clave", "No entero", "Inválida", "abc, 3.5", "Error y vuelve a pedir"),
    ("Carácter", "Letra minúscula / mayúscula / ñ", "Válida", "a, A, ñ", "Se desplaza conservando la forma"),
    ("Carácter", "Vocal con tilde", "Válida", "á, Á", "Se quita la tilde y se desplaza"),
    ("Carácter", "Dígito, espacio o signo", "Válida", "7, ' ', ¡", "Se copia igual"),
])

print("\nVALORES LÍMITE")
tabla(["Variable", "Valor", "Resultado esperado"], [
    ("Clave", "0", "Rechazada"),
    ("Clave", "1", "Aceptada"),
    ("Clave", "26", "Aceptada"),
    ("Clave", "27", "Rechazada"),
    ("Opción", "0 y 5", "Rechazadas"),
    ("Letra al cifrar", "z con clave 1", "a (vuelta circular)"),
    ("Letra al descifrar", "a con clave 1", "z (vuelta circular)"),
    ("Letra vecina de la ñ", "n con clave 1", "ñ"),
    ("Letra ñ", "ñ con clave 1", "o"),
    ("Clave máxima", "a con clave 26", "z"),
])
```

### 9.2 Técnica 3: tabla de decisión (celdas [31]–[32])

Markdown: *"Para cada carácter del mensaje hay tres condiciones: si es letra del alfabeto (después de quitar la
tilde), si es mayúscula y si el desplazamiento pasa del final o del inicio del alfabeto. Cada combinación da una sola
acción."*

```python
tabla(["Regla", "¿Letra del alfabeto?", "¿Mayúscula?", "¿Pasa de la z o de la a?", "Acción"], [
    ("R1", "No", "(no importa)", "(no importa)", "Se copia igual"),
    ("R2", "Sí", "No", "No", "Se desplaza y queda minúscula"),
    ("R3", "Sí", "Sí", "No", "Se desplaza y queda mayúscula"),
    ("R4", "Sí", "(no importa)", "Sí", "Se desplaza dando la vuelta y conserva la forma"),
])

print("\nCombinaciones de reglas usadas en los casos")
tabla(["Mensaje (clave)", "Reglas que se aplican", "Resultado esperado"], [
    ("hola (3)", "R2 x4", "krñd"),
    ("Hola Mundo (3)", "R3 x2, R2 x7, R1 x1", "Krñd Oxpgr"),
    ("xyz (3)", "R4 x3", "abc"),
    ("Ñandú (2)", "R3 x1, R2 x4", "Pcofw"),
    ("¡Hada, 2026! (3)", "R3 x1, R2 x3, R1 x8", "¡Kdgd, 2026!"),
    ("123 ?! (5)", "R1 x6", "123 ?!"),
])

print("\nTabla de decisión del menú")
tabla(["Opción", "¿Pide mensaje?", "¿Pide clave?", "Muestra", "¿Cuenta como procesado?", "Después"], [
    ("1 Cifrar", "Sí", "Sí", "Texto claro y texto cifrado", "Sí", "Menú"),
    ("2 Descifrar", "Sí", "Sí", "Texto cifrado y texto claro", "Sí", "Menú"),
    ("3 Probar todas", "Sí", "No", "26 líneas: clave y resultado", "Sí", "Menú"),
    ("4 Salir", "No", "No", "Cantidad de mensajes procesados", "-", "Termina"),
    ("Otra", "No", "No", "Mensaje de error", "No", "Vuelve a pedir la opción"),
])
```

### 9.3 El catálogo de casos (celdas [33]–[34])

Markdown: *"Ahora aplicamos los pasos 1 a 5: cada caso tiene identificador, objetivo, técnica, requisito, prioridad,
grupo, precondiciones, pasos, datos y resultado esperado."* y la definición de **precondición** con un ejemplo de
César: *"la aplicación está recién iniciada y muestra el menú"*.

Los mensajes de los casos de sesión usan `cada` → `fdgd` (letras antes de la `n` y sin vuelta) a propósito: así
CP-15, CP-29 y CP-31 prueban **su** requisito y no fallan por culpa del defecto de la ñ. Esto es el paso 6
("revisar y mejorar el caso"): un caso debe fallar solo por el requisito que verifica.

```python
def caso(id_, objetivo, tecnica, requisito, prioridad, grupo, precondicion, pasos, datos, esperado):
    return dict(id=id_, objetivo=objetivo, tecnica=tecnica, requisito=requisito, prioridad=prioridad,
                grupo=grupo, precondicion=precondicion, pasos=pasos, datos=datos, esperado=esperado)


APP = "Aplicación recién iniciada (sesión simulada)"
CASOS = [
    # --- Menú ---
    caso("CP-01", "Mostrar la bienvenida con una explicación", "Requisitos", "RF-01", "Baja", "Menú",
         APP, "Iniciar y salir", "4", "La primera línea da la bienvenida y explica la clave"),
    caso("CP-02", "Mostrar las 4 opciones del menú", "Requisitos", "RF-02", "Alta", "Menú",
         APP, "Iniciar y salir", "4", "Aparecen cifrar, descifrar con clave, probar todas y salir"),
    caso("CP-03", "Rechazar una opción fuera del menú", "Valor límite", "RF-03", "Media", "Menú",
         APP, "Elegir 5 y luego salir", "5, 4", "Error de opción y se vuelve a pedir"),
    caso("CP-04", "Rechazar una opción no numérica", "Equivalencia (inválida)", "RF-03", "Media", "Menú",
         APP, "Elegir x y luego salir", "x, 4", "Error de opción y se vuelve a pedir"),
    # --- Validación ---
    caso("CP-05", "Pedir el mensaje al cifrar", "Tabla de decisión", "RF-04", "Alta", "Validación",
         APP, "Cifrar un mensaje", "1, cada, 3, 4", "Se pide el mensaje"),
    caso("CP-06", "Rechazar un mensaje vacío", "Valor límite", "RF-05", "Media", "Validación",
         APP, "Cifrar con mensaje vacío y luego uno válido", "1, (vacío), cada, 3, 4",
         "Error de mensaje y se vuelve a pedir"),
    caso("CP-07", "Rechazar un mensaje de solo espacios", "Equivalencia (inválida)", "RF-05", "Media",
         "Validación", APP, "Cifrar con mensaje de espacios y luego uno válido", "1, '   ', cada, 3, 4",
         "Error de mensaje y se vuelve a pedir"),
    caso("CP-08", "Pedir la clave después del mensaje", "Tabla de decisión", "RF-06", "Alta", "Validación",
         APP, "Cifrar un mensaje", "1, cada, 3, 4", "El pedido de clave aparece después del de mensaje"),
    caso("CP-09", "No pedir clave en probar todas", "Tabla de decisión", "RF-06", "Media", "Validación",
         APP, "Probar todas las claves", "3, fdgd, 4", "Nunca se pide la clave"),
    caso("CP-10", "Aceptar la clave 1", "Valor límite", "RF-07", "Alta", "Validación",
         "Ninguna", "Validar la clave", "1", "Válida"),
    caso("CP-11", "Aceptar la clave 26", "Valor límite", "RF-07", "Alta", "Validación",
         "Ninguna", "Validar la clave", "26", "Válida"),
    caso("CP-12", "Rechazar la clave 0", "Valor límite", "RF-07", "Alta", "Validación",
         "Ninguna", "Validar la clave", "0", "Inválida"),
    caso("CP-13", "Rechazar la clave 27", "Valor límite", "RF-07", "Alta", "Validación",
         "Ninguna", "Validar la clave", "27", "Inválida"),
    caso("CP-14", "Rechazar una clave no entera", "Equivalencia (inválida)", "RF-07", "Media", "Validación",
         "Ninguna", "Validar la clave", "abc, 3.5, (vacío)", "Inválida"),
    caso("CP-15", "Volver a pedir la clave tras un error", "Requisitos", "RF-07", "Media", "Validación",
         APP, "Cifrar con clave 27 y luego 3", "1, cada, 27, 3, 4", "Error de clave y luego resultado fdgd"),
    # --- Normalización ---
    caso("CP-16", "Quitar tildes en minúsculas", "Equivalencia", "RF-08", "Alta", "Normalización",
         "Ninguna", "Cifrar", "café, clave 1", "dbgf"),
    caso("CP-17", "Quitar tildes en mayúsculas", "Equivalencia", "RF-08", "Alta", "Normalización",
         "Ninguna", "Cifrar", "Árbol, clave 1", "Bscpm"),
    # --- Cifrado ---
    caso("CP-18", "Cifrar un mensaje simple", "Requisitos", "RF-09", "Alta", "Cifrado",
         "Ninguna", "Cifrar", "hola, clave 3", "krñd"),
    caso("CP-19", "La ñ es parte del alfabeto", "Valor límite", "RF-09", "Alta", "Cifrado",
         "Ninguna", "Cifrar n y ñ", "n y ñ, clave 1", "ñ y o"),
    caso("CP-20", "Descifrar un mensaje simple", "Requisitos", "RF-10", "Alta", "Cifrado",
         "Ninguna", "Descifrar", "krñd, clave 3", "hola"),
    caso("CP-21", "Ida y vuelta con las 26 claves", "Requisitos", "RF-10", "Alta", "Cifrado",
         "Ninguna", "Cifrar y descifrar con la misma clave", "El ñandú, claves 1 a 26", "El ñandu en las 26"),
    caso("CP-22", "Vuelta circular hacia adelante", "Valor límite", "RF-11", "Alta", "Cifrado",
         "Ninguna", "Cifrar", "xyz, clave 3", "abc"),
    caso("CP-23", "Vuelta circular hacia atrás", "Valor límite", "RF-11", "Alta", "Cifrado",
         "Ninguna", "Descifrar", "abc, clave 3", "xyz"),
    caso("CP-24", "Clave máxima", "Valor límite", "RF-11", "Alta", "Cifrado",
         "Ninguna", "Cifrar a y b", "a y b, clave 26", "z y a"),
    # --- Formato ---
    caso("CP-25", "Conservar mayúsculas y minúsculas", "Tabla de decisión", "RF-12", "Media", "Formato",
         "Ninguna", "Cifrar", "Hola Mundo, clave 3", "Krñd Oxpgr"),
    caso("CP-26", "Conservar la Ñ mayúscula", "Tabla de decisión", "RF-12", "Media", "Formato",
         "Ninguna", "Cifrar", "Ñandú, clave 2", "Pcofw"),
    caso("CP-27", "No cambiar espacios, dígitos ni signos", "Tabla de decisión", "RF-13", "Media", "Formato",
         "Ninguna", "Cifrar", "¡Hada, 2026!, clave 3", "¡Kdgd, 2026!"),
    caso("CP-28", "Un mensaje sin letras queda igual", "Equivalencia", "RF-13", "Baja", "Formato",
         "Ninguna", "Cifrar", "123 ?!, clave 5", "123 ?!"),
    # --- Resultados ---
    caso("CP-29", "Mostrar claro y cifrado uno debajo del otro", "Requisitos", "RF-14", "Media", "Resultados",
         APP, "Cifrar un mensaje", "1, cada, 3, 4", "Línea con cada y la siguiente con fdgd"),
    caso("CP-30", "Probar todas da 26 resultados con su clave", "Requisitos", "RF-15", "Alta", "Resultados",
         "Ninguna", "Probar todas las claves", "fdgd", "26 pares con las claves 1 a 26 en orden"),
    caso("CP-31", "Probar todas encuentra el mensaje", "Requisitos", "RF-15", "Alta", "Resultados",
         "Ninguna", "Probar todas las claves", "fdgd", "El par de la clave 3 es (3, cada)"),
    # --- Sesión ---
    caso("CP-32", "Volver al menú después de cada resultado", "Requisitos", "RF-16", "Media", "Sesión",
         APP, "Cifrar, descifrar y salir", "1, cada, 3, 2, fdgd, 3, 4", "El menú aparece 3 veces"),
    caso("CP-33", "Mostrar la cantidad procesada al salir", "Caja gris", "RF-17", "Media", "Sesión",
         APP, "Cifrar, probar todas, opción inválida y salir", "1, cada, 3, 3, fdgd, 5, 4",
         "Muestra 2 y procesados == 2 (la opción 5 no cuenta)"),
]

tabla(["ID", "Objetivo", "Técnica", "Req.", "Prior.", "Datos", "Esperado"],
      [[c["id"], c["objetivo"], c["tecnica"], c["requisito"], c["prioridad"], c["datos"], c["esperado"]]
       for c in CASOS])
```

> Cada caso apunta a **un solo** requisito (como en Punto y Fama). La matriz de trazabilidad y los criterios de
> parada comparan `c["requisito"] == rid`; si escribes `"RF-09, RF-10"` en un caso, ese caso no contará para ninguno.

### 9.4 Pasos 6 a 9: revisar, agrupar, priorizar y medir la cobertura (celdas [35]–[36])

Copia el markdown y la celda [36] **sin cambios**:

```python
# Paso 6: revisión automática
ids = [c["id"] for c in CASOS]
assert len(ids) == len(set(ids)), "Hay identificadores repetidos"
for c in CASOS:
    vacios = [k for k, v in c.items() if not str(v).strip()]
    assert not vacios, f"{c['id']} tiene campos vacíos: {vacios}"
    assert c["requisito"] in REQUISITOS, f"{c['id']} apunta a un requisito que no existe"
print("Revisión del catálogo: correcta.", len(CASOS), "casos.")

# Paso 7: agrupar
grupos = {}
for c in CASOS:
    grupos.setdefault(c["grupo"], []).append(c["id"])
print("\nGrupos:")
tabla(["Grupo", "Casos"], [[g, ", ".join(v)] for g, v in grupos.items()])

# Paso 8: priorizar
print("\nCasos por prioridad:")
tabla(["Prioridad", "Cantidad"], [[p, sum(c["prioridad"] == p for c in CASOS)] for p in ["Alta", "Media", "Baja"]])

# Paso 9: cobertura de requisitos
cubiertos = {c["requisito"] for c in CASOS}
print(f"\nCobertura de requisitos por diseño: {len(cubiertos)}/{len(REQUISITOS)} "
      f"= {100 * len(cubiertos) / len(REQUISITOS):.0f} %")
```

✔ **Verifica:** "33 casos", 7 grupos, prioridades Alta 18 / Media 13 / Baja 2, y
"Cobertura de requisitos por diseño: 17/17 = 100 %".

---

## Paso 10. Sección 9: Datos de prueba (celdas [37]–[39])

**Qué es:** valores de entrada de 4 tipos: Normales, Límite, Negativos y De error.

Markdown: copia la teoría del profesor. En César los datos son de **la clave** (la entrada que se valida con más
clases). `MENSAJES` ya existe desde la sección 1; no la vuelvas a definir.

```python
def generar_datos_prueba(semilla=SEMILLA, cantidad_normales=5):
    rng = random.Random(semilla)
    datos = []
    for _ in range(cantidad_normales):
        datos.append(("Normal", str(rng.randint(2, 25)), True, "-"))  # claves típicas, lejos de los límites
    datos += [
        ("Límite", "1", True, "-"),
        ("Límite", "26", True, "-"),
        ("Límite", "0", False, MENSAJES["clave"]),
        ("Límite", "27", False, MENSAJES["clave"]),
        ("Negativo", "-3", False, MENSAJES["clave"]),
        ("Negativo", "3.5", False, MENSAJES["clave"]),
        ("Negativo", "tres", False, MENSAJES["clave"]),
        ("Error", "", False, MENSAJES["clave"]),
        ("Error", "   ", False, MENSAJES["clave"]),
    ]
    return datos


DATOS_PRUEBA = generar_datos_prueba()
tabla(["Tipo", "Dato", "¿Válido?", "Mensaje esperado"],
      [[t, repr(d), "Sí" if v else "No", m] for t, d, v, m in DATOS_PRUEBA])
```

Markdown final (celda [39]): *"Estos datos se usan en la sección 10 para probar la validación de la clave. La prueba
revisa dos cosas: si la clave se acepta o se rechaza, y si el mensaje de error es el esperado."*

✔ **Verifica:** existen los 4 tipos (`Normal`, `Límite`, `Negativo`, `Error`); el checklist lo exige.
Las claves normales con la semilla 2026 son 5, 12, 18, 18 y 22.

---

## Paso 11. Sección 10: Ejecución automatizada (celdas [40]–[46])

Markdown: copia el del profesor, cambiando "versión del juego" por "versión del programa".

### 11.1 La clase de pruebas (celda [41])

Una prueba `test_cpXX_...` por caso. Hay dos estilos:
- **Prueba de unidad** (funciones puras): CP-10 a CP-14, CP-16 a CP-28, CP-30, CP-31.
- **Prueba de sesión** (consola simulada con `simular_sesion`): CP-01 a CP-09, CP-15, CP-29, CP-32, CP-33.

```python
SUT = sut_v1


class PruebasCifradoCesar(unittest.TestCase):

    # --- Menú ---
    def test_cp01_bienvenida(self):
        salida, _ = simular_sesion(SUT, ["4"])
        self.assertIn("Cifrado César", salida[0])
        self.assertIn("clave", salida[0])

    def test_cp02_menu_cuatro_opciones(self):
        salida, _ = simular_sesion(SUT, ["4"])
        texto = "\n".join(salida)
        for nombre in ["Cifrar", "Descifrar con clave", "Probar todas las claves", "Salir"]:
            self.assertIn(nombre, texto)

    def test_cp03_rechaza_opcion_fuera_del_menu(self):
        salida, _ = simular_sesion(SUT, ["5", "4"])
        self.assertIn(MENSAJES["opcion"], salida)
        self.assertEqual(salida.count(PEDIR["opcion"]), 2)

    def test_cp04_rechaza_opcion_no_numerica(self):
        salida, _ = simular_sesion(SUT, ["x", "4"])
        self.assertIn(MENSAJES["opcion"], salida)
        self.assertEqual(salida.count(PEDIR["opcion"]), 2)

    # --- Validación ---
    def test_cp05_pide_mensaje(self):
        salida, _ = simular_sesion(SUT, ["1", "cada", "3", "4"])
        self.assertIn(PEDIR["mensaje"], salida)

    def test_cp06_rechaza_mensaje_vacio(self):
        salida, _ = simular_sesion(SUT, ["1", "", "cada", "3", "4"])
        self.assertIn(MENSAJES["mensaje"], salida)
        self.assertEqual(salida.count(PEDIR["mensaje"]), 2)

    def test_cp07_rechaza_mensaje_solo_espacios(self):
        salida, _ = simular_sesion(SUT, ["1", "   ", "cada", "3", "4"])
        self.assertIn(MENSAJES["mensaje"], salida)
        self.assertEqual(salida.count(PEDIR["mensaje"]), 2)

    def test_cp08_pide_clave_despues_del_mensaje(self):
        salida, _ = simular_sesion(SUT, ["1", "cada", "3", "4"])
        self.assertLess(salida.index(PEDIR["mensaje"]), salida.index(PEDIR["clave"]))

    def test_cp09_probar_todas_no_pide_clave(self):
        salida, _ = simular_sesion(SUT, ["3", "fdgd", "4"])
        self.assertNotIn(PEDIR["clave"], salida)

    def test_cp10_acepta_clave_1(self):
        self.assertTrue(SUT.validar_clave("1")[0])

    def test_cp11_acepta_clave_26(self):
        self.assertTrue(SUT.validar_clave("26")[0])

    def test_cp12_rechaza_clave_0(self):
        self.assertFalse(SUT.validar_clave("0")[0])

    def test_cp13_rechaza_clave_27(self):
        self.assertFalse(SUT.validar_clave("27")[0])

    def test_cp14_rechaza_clave_no_entera(self):
        for dato in ["abc", "3.5", ""]:
            with self.subTest(dato=dato):
                self.assertFalse(SUT.validar_clave(dato)[0])

    def test_cp15_vuelve_a_pedir_clave(self):
        salida, _ = simular_sesion(SUT, ["1", "cada", "27", "3", "4"])
        self.assertIn(MENSAJES["clave"], salida)
        self.assertEqual(salida.count(PEDIR["clave"]), 2)
        self.assertIn("Texto cifrado: fdgd", salida)

    # --- Normalización ---
    def test_cp16_quita_tildes_minusculas(self):
        self.assertEqual(SUT.cifrar("café", 1), "dbgf")

    def test_cp17_quita_tildes_mayusculas(self):
        self.assertEqual(SUT.cifrar("Árbol", 1), "Bscpm")

    # --- Cifrado ---
    def test_cp18_cifra_mensaje_simple(self):
        self.assertEqual(SUT.cifrar("hola", 3), "krñd")

    def test_cp19_la_enie_es_parte_del_alfabeto(self):
        self.assertEqual(SUT.cifrar("n", 1), "ñ")
        self.assertEqual(SUT.cifrar("ñ", 1), "o")

    def test_cp20_descifra_mensaje_simple(self):
        self.assertEqual(SUT.descifrar("krñd", 3), "hola")

    def test_cp21_ida_y_vuelta_26_claves(self):
        for k in range(1, 27):
            with self.subTest(clave=k):
                self.assertEqual(SUT.descifrar(SUT.cifrar("El ñandú", k), k), "El ñandu")

    def test_cp22_vuelta_circular_adelante(self):
        self.assertEqual(SUT.cifrar("xyz", 3), "abc")

    def test_cp23_vuelta_circular_atras(self):
        self.assertEqual(SUT.descifrar("abc", 3), "xyz")

    def test_cp24_clave_maxima(self):
        self.assertEqual(SUT.cifrar("a", 26), "z")
        self.assertEqual(SUT.cifrar("b", 26), "a")

    # --- Formato ---
    def test_cp25_conserva_mayusculas(self):
        self.assertEqual(SUT.cifrar("Hola Mundo", 3), "Krñd Oxpgr")

    def test_cp26_conserva_enie_mayuscula(self):
        self.assertEqual(SUT.cifrar("Ñandú", 2), "Pcofw")

    def test_cp27_no_cambia_espacios_digitos_signos(self):
        self.assertEqual(SUT.cifrar("¡Hada, 2026!", 3), "¡Kdgd, 2026!")

    def test_cp28_mensaje_sin_letras(self):
        self.assertEqual(SUT.cifrar("123 ?!", 5), "123 ?!")

    # --- Resultados ---
    def test_cp29_claro_y_cifrado_uno_debajo_del_otro(self):
        salida, _ = simular_sesion(SUT, ["1", "cada", "3", "4"])
        i = next(n for n, linea in enumerate(salida) if linea.startswith("Texto claro"))
        self.assertTrue(salida[i].endswith("cada"))
        self.assertTrue(salida[i + 1].startswith("Texto cifrado"))
        self.assertTrue(salida[i + 1].endswith("fdgd"))

    def test_cp30_probar_todas_26_resultados(self):
        resultados = SUT.probar_todas("fdgd")
        self.assertEqual([k for k, _ in resultados], list(range(1, 27)))

    def test_cp31_probar_todas_encuentra_el_mensaje(self):
        self.assertEqual(SUT.probar_todas("fdgd")[2], (3, "cada"))

    # --- Sesión ---
    def test_cp32_vuelve_al_menu(self):
        salida, _ = simular_sesion(SUT, ["1", "cada", "3", "2", "fdgd", "3", "4"])
        self.assertEqual(salida.count("MENÚ"), 3)

    def test_cp33_cuenta_mensajes_procesados(self):
        salida, app = simular_sesion(SUT, ["1", "cada", "3", "3", "fdgd", "5", "4"])
        self.assertEqual(app.procesados, 2)  # caja gris
        self.assertIn("Mensajes procesados en la sesión: 2", salida)


# Revisión: cada caso del catálogo tiene su prueba automática
metodos = [m for m in dir(PruebasCifradoCesar) if m.startswith("test_cp")]
ids_automatizados = {"CP-" + re.search(r"test_cp(\d+)", m).group(1) for m in metodos}
assert ids_automatizados == {c["id"] for c in CASOS}, "El catálogo y las pruebas no coinciden"
print(f"{len(metodos)} pruebas automáticas, una por cada caso del catálogo.")
```

Consejos:
- Usa siempre dos dígitos (`CP-01`, `test_cp01_...`), o la expresión regular no casará.
- Las pruebas con `subTest` (CP-14, CP-21) siguen contando como **un** caso: `ejecutar_pruebas` busca `test_cpXX` en
  el id, y el id de un subtest lo contiene.
- Con DEF-02, CP-21, CP-22 y CP-24 terminan en **ERROR** (`IndexError`), no en FAIL. `ejecutar_pruebas` suma
  `failures + errors`, así que igual quedan como "Falló".
- `unittest.main` ejecuta **todas** las clases `TestCase` del notebook. No definas otras clases de prueba.

### 11.2 La función de ejecución (celdas [42]–[44])

Copia el markdown y la celda [43] **sin cambios** (solo "versión del juego" → "versión del programa"):

```python
def ejecutar_pruebas(sut):
    global SUT
    SUT = sut
    print(f"Ejecutando las pruebas sobre la versión {sut.nombre}\n")
    programa = unittest.main(argv=[""], exit=False, verbosity=2)
    resultado = programa.result
    fallidas = set()
    for prueba, _ in resultado.failures + resultado.errors:
        numero = re.search(r"test_cp(\d+)", prueba.id())
        if numero:
            fallidas.add("CP-" + numero.group(1))
    return {c["id"]: ("Falló" if c["id"] in fallidas else "Pasó") for c in CASOS}


def resumen(resultados):
    pasadas = sum(r == "Pasó" for r in resultados.values())
    total = len(resultados)
    print(f"Pasaron {pasadas} de {total} casos ({100 * pasadas / total:.1f} %).")
    fallidos = [cid for cid, r in resultados.items() if r == "Falló"]
    print("Casos fallidos:", ", ".join(fallidos) if fallidos else "ninguno")
```

Celda [44], sola:

```python
resultados_v1 = ejecutar_pruebas(sut_v1)
```

### 11.3 Prueba de la validación con los datos de prueba (celdas [45]–[46])

```python
def probar_datos(sut, datos):
    filas, errores = [], 0
    for tipo, dato, valido_esperado, mensaje_esperado in datos:
        valido, mensaje = sut.validar_clave(dato)
        correcto = (valido == valido_esperado) and (valido or mensaje == mensaje_esperado)
        errores += not correcto
        filas.append([tipo, repr(dato), "Sí" if valido else "No", "Correcto" if correcto else "INCORRECTO"])
    tabla(["Tipo", "Dato", "¿Aceptado?", "Resultado"], filas)
    print(f"Datos con resultado incorrecto: {errores}")


probar_datos(sut_v1, DATOS_PRUEBA)
print()
resumen(resultados_v1)
```

✔ **Verifica:** "Pasaron 22 de 33 casos (66.7 %)", fallidos
**CP-07, CP-11, CP-17, CP-18, CP-19, CP-20, CP-21, CP-22, CP-24, CP-25, CP-26**, y en los datos "1 incorrecto"
(la clave `'26'`). Si falla otro caso, o tu v1.0 tiene un defecto no planeado (regístralo) o el caso está mal
escrito (corrígelo). Anota cuál de las dos fue.

---

## Paso 12. Sección 11: Matriz de trazabilidad (celdas [47]–[48])

Copia el markdown y la celda [48] **sin cambios**:

```python
def matriz_trazabilidad(resultados):
    filas = []
    for rid in REQUISITOS:
        casos_req = [c["id"] for c in CASOS if c["requisito"] == rid]
        fallidos = [cid for cid in casos_req if resultados[cid] == "Falló"]
        if not casos_req:
            estado = "Sin cubrir"
        elif fallidos:
            estado = "Con fallos"
        else:
            estado = "Verificado"
        filas.append([rid, ", ".join(casos_req), len(casos_req) - len(fallidos), len(fallidos), estado])
    return filas


filas_traza_v1 = matriz_trazabilidad(resultados_v1)
tabla(["Requisito", "Casos", "Pasan", "Fallan", "Estado"], filas_traza_v1)

con_casos = sum(1 for f in filas_traza_v1 if f[4] != "Sin cubrir")
verificados = sum(1 for f in filas_traza_v1 if f[4] == "Verificado")
print(f"\nCobertura de requisitos: {con_casos}/{len(REQUISITOS)} = {100 * con_casos / len(REQUISITOS):.0f} %")
print(f"Requisitos verificados (todos sus casos pasan): {verificados}/{len(REQUISITOS)}")
```

✔ **Verifica:** cobertura 17/17 = 100 %; "Con fallos" exactamente RF-05, RF-07, RF-08, RF-09, RF-10, RF-11 y RF-12;
verificados 10/17. Escribe una conclusión de 2–3 líneas: los fallos se concentran en la lógica del alfabeto (núcleo
del producto) y en los límites de la validación.

---

## Paso 13. Sección 12: Gestión de defectos (celdas [49]–[61])

### 13.0 Estados y clase `Defecto` (celdas [49]–[50])

Copia el markdown de los 7 pasos y la celda [50] **sin cambios**:

```python
ESTADOS = ["Nuevo", "Clasificado", "Analizado", "Asignado", "Corregido", "Verificado", "Closed"]


@dataclass
class Defecto:
    id: str
    resumen: str
    casos: list
    pasos: str
    severidad: str = "-"
    prioridad: str = "-"
    causa_raiz: str = "-"
    asignado_a: str = "-"
    estado: str = "Nuevo"
    historial: list = field(default_factory=list)

    def avanzar(self, nuevo_estado, nota=""):
        actual = ESTADOS.index(self.estado)
        siguiente = ESTADOS.index(nuevo_estado)
        if siguiente != actual + 1:
            raise ValueError(f"{self.id}: no se puede pasar de {self.estado} a {nuevo_estado}")
        self.estado = nuevo_estado
        self.historial.append((nuevo_estado, nota))


def mostrar_defectos(defectos):
    tabla(["ID", "Resumen", "Casos", "Sev.", "Prior.", "Asignado a", "Estado"],
          [[d.id, d.resumen, ", ".join(d.casos), d.severidad, d.prioridad, d.asignado_a, d.estado]
           for d in defectos])
```

### 13.1 Paso 1: registro (celdas [51]–[52])

Agrupa los casos fallidos que muestran el **mismo síntoma**:

```python
defectos = [
    Defecto("DEF-01", "La ñ no forma parte del alfabeto: la n pasa a o y la ñ no se desplaza",
            ["CP-18", "CP-19", "CP-20", "CP-25", "CP-26"],
            "Cifrar 'n' con clave 1. Se espera 'ñ' y se obtiene 'o'."),
    Defecto("DEF-02", "Error al pasar de la z: no hay vuelta circular hacia adelante",
            ["CP-21", "CP-22", "CP-24"],
            "Cifrar 'xyz' con clave 3. Se espera 'abc' y se obtiene IndexError."),
    Defecto("DEF-03", "La clave 26 se rechaza",
            ["CP-11"],
            "Validar la clave '26'. Se espera válida y se obtiene el mensaje de error."),
    Defecto("DEF-04", "Se acepta un mensaje de solo espacios",
            ["CP-07"],
            "Elegir cifrar y escribir '   '. Se espera el error de mensaje y la aplicación pide la clave."),
    Defecto("DEF-05", "Las vocales mayúsculas con tilde no se normalizan",
            ["CP-17"],
            "Cifrar 'Árbol' con clave 1. Se espera 'Bscpm' y se obtiene 'Áscpm'."),
]

fallidos_v1 = {cid for cid, r in resultados_v1.items() if r == "Falló"}
registrados = {cid for d in defectos for cid in d.casos}
assert registrados == fallidos_v1, f"Casos fallidos sin registrar: {fallidos_v1 - registrados}"
print("Todos los casos fallidos quedaron registrados.\n")
mostrar_defectos(defectos)
```

### 13.2 Pasos 2, 3 y 4: clasificación, análisis y asignación (celdas [53]–[54])

```python
CLASIFICACION = {
    "DEF-01": ("Alta", "Alta", "El alfabeto del código tiene 26 letras: se escribió sin la ñ."),
    "DEF-02": ("Alta", "Alta", "Se suma la clave al índice sin aplicar el módulo (%) del tamaño del alfabeto."),
    "DEF-03": ("Alta", "Alta", "Se usa range(1, 26), que excluye el 26."),
    "DEF-04": ("Media", "Media", "Se compara el mensaje con '' en lugar de quitar antes los espacios (strip)."),
    "DEF-05": ("Media", "Alta", "La tabla de reemplazo de tildes solo incluye las vocales minúsculas."),
}

for d in defectos:
    severidad, prioridad, causa = CLASIFICACION[d.id]
    d.severidad, d.prioridad = severidad, prioridad
    d.avanzar("Clasificado", f"Severidad {severidad}, prioridad {prioridad}")
    d.causa_raiz = causa
    d.avanzar("Analizado", causa)
    d.asignado_a = "Desarrollador"
    d.avanzar("Asignado", "Asignado al desarrollador")

criticos_abiertos_v1 = [d.id for d in defectos if d.severidad == "Alta"]
mostrar_defectos(defectos)
print()
tabla(["ID", "Causa raíz"], [[d.id, d.causa_raiz] for d in defectos])
```

### 13.3 Paso 5: corrección, versión 1.1 (celdas [55]–[56])

Cada cambio lleva el comentario `# corrige DEF-XX`. `validar_opcion` no cambia, así que se reutiliza la de la v1.0.

```python
def quitar_tildes_v2(texto):
    return texto.translate(str.maketrans("áéíóúÁÉÍÓÚ", "aeiouAEIOU"))  # corrige DEF-05


def desplazar_v2(texto, pasos):
    resultado = []
    for c in texto:
        if c.lower() in ALFABETO:  # corrige DEF-01: alfabeto de 27 letras
            nueva = ALFABETO[(ALFABETO.index(c.lower()) + pasos) % len(ALFABETO)]  # corrige DEF-02
            resultado.append(nueva.upper() if c.isupper() else nueva)
        else:
            resultado.append(c)
    return "".join(resultado)


def cifrar_v2(texto, clave):
    return desplazar_v2(quitar_tildes_v2(texto), clave)


def descifrar_v2(texto, clave):
    return desplazar_v2(quitar_tildes_v2(texto), -clave)


def probar_todas_v2(texto):
    return [(k, descifrar_v2(texto, k)) for k in range(CLAVE_MIN, CLAVE_MAX + 1)]


def validar_mensaje_v2(valor):
    if valor.strip() == "":  # corrige DEF-04
        return False, MENSAJES["mensaje"]
    return True, valor


def validar_clave_v2(valor):
    try:
        clave = int(valor)
    except ValueError:
        return False, MENSAJES["clave"]
    if CLAVE_MIN <= clave <= CLAVE_MAX:  # corrige DEF-03
        return True, clave
    return False, MENSAJES["clave"]


class AplicacionV2(AplicacionV1):
    # La consola no cambia: solo se reemplazan las funciones corregidas
    validar_mensaje = staticmethod(validar_mensaje_v2)
    validar_clave = staticmethod(validar_clave_v2)
    cifrar = staticmethod(cifrar_v2)
    descifrar = staticmethod(descifrar_v2)
    probar_todas = staticmethod(probar_todas_v2)


sut_v2 = SimpleNamespace(nombre="v1.1", quitar_tildes=quitar_tildes_v2, desplazar=desplazar_v2,
                         cifrar=cifrar_v2, descifrar=descifrar_v2, probar_todas=probar_todas_v2,
                         validar_opcion=validar_opcion_v1, validar_mensaje=validar_mensaje_v2,
                         validar_clave=validar_clave_v2, Aplicacion=AplicacionV2)

for d in defectos:
    d.avanzar("Corregido", "Corrección incluida en la versión 1.1")
mostrar_defectos(defectos)
```

### 13.4 Paso 6: verificación y regresión (celdas [57]–[59])

Markdown: copia el del profesor (se ejecutan **todas** las pruebas, no solo las que fallaron).

```python
resultados_v2 = ejecutar_pruebas(sut_v2)
```

```python
probar_datos(sut_v2, DATOS_PRUEBA)
print()
resumen(resultados_v2)

fallos_nuevos = [cid for cid, r in resultados_v2.items() if r == "Falló" and cid not in fallidos_v1]
print("Fallos nuevos (efectos secundarios):", fallos_nuevos or "ninguno")
```

### 13.5 Paso 7: cierre (celdas [60]–[61])

```python
for d in defectos:
    casos_ok = all(resultados_v2[cid] == "Pasó" for cid in d.casos)
    if casos_ok and not fallos_nuevos:
        d.avanzar("Verificado", "Todos sus casos pasan en la v1.1 y no hay efectos secundarios")
        d.avanzar("Closed", "Defecto cerrado")
    else:
        print(f"{d.id} no se puede cerrar: sigue fallando.")

mostrar_defectos(defectos)

print("\nHistorial completo de DEF-01:")
tabla(["Estado", "Nota"], defectos[0].historial)
```

✔ **Verifica:** v1.1 "Pasaron 33 de 33 casos (100.0 %)", datos con 0 incorrectos, fallos nuevos "ninguno" y los 5
defectos en "Closed". (Opcional, para demostrar más dominio: deja **un** defecto mal corregido en v1.1 y muestra que
se queda en "Corregido" y vuelve al desarrollador. Si lo haces, la sección 13 dirá "NO SE PUEDE LIBERAR" también para
la v1.1; explícalo en markdown.)

---

## Paso 14. Sección 13: Criterios de parada (celdas [62]–[63])

Markdown: copia la teoría y los tres criterios (95 % de casos, 100 % de requisitos críticos verificados, 0 defectos
de severidad alta abiertos). Celda [63] **sin cambios**:

```python
CRITERIOS = {
    "porcentaje_pasados_min": 95.0,
    "criticos_verificados_min": 100.0,
    "defectos_criticos_abiertos_max": 0,
}


def evaluar_parada(resultados, defectos_criticos_abiertos):
    pasados = 100 * sum(r == "Pasó" for r in resultados.values()) / len(resultados)

    criticos = [rid for rid, (_, critico) in REQUISITOS.items() if critico]
    verificados = [rid for rid in criticos
                   if all(resultados[c["id"]] == "Pasó" for c in CASOS if c["requisito"] == rid)]
    pct_criticos = 100 * len(verificados) / len(criticos)

    filas = [
        ("Casos que pasan", f"{pasados:.1f} %", f">= {CRITERIOS['porcentaje_pasados_min']} %",
         pasados >= CRITERIOS["porcentaje_pasados_min"]),
        ("Requisitos críticos verificados", f"{pct_criticos:.1f} %", f">= {CRITERIOS['criticos_verificados_min']} %",
         pct_criticos >= CRITERIOS["criticos_verificados_min"]),
        ("Defectos críticos abiertos", len(defectos_criticos_abiertos),
         f"<= {CRITERIOS['defectos_criticos_abiertos_max']}",
         len(defectos_criticos_abiertos) <= CRITERIOS["defectos_criticos_abiertos_max"]),
    ]
    tabla(["Criterio", "Valor", "Meta", "¿Cumple?"], [[a, b, c, "Sí" if d else "No"] for a, b, c, d in filas])
    liberar = all(f[3] for f in filas)
    print("Decisión:", "SE PUEDE LIBERAR" if liberar else "NO SE PUEDE LIBERAR, hay que seguir probando")
    return liberar


print("Versión 1.0")
liberar_v1 = evaluar_parada(resultados_v1, criticos_abiertos_v1)

print("\nVersión 1.1")
criticos_abiertos_v2 = [d.id for d in defectos if d.severidad == "Alta" and d.estado != "Closed"]
liberar_v2 = evaluar_parada(resultados_v2, criticos_abiertos_v2)
```

✔ **Verifica:** v1.0 → 66.7 % de casos, 50.0 % de críticos verificados (4 de 8: RF-02, 04, 06, 15), 3 defectos
críticos abiertos → **NO SE PUEDE LIBERAR**. v1.1 → 100 %, 100 %, 0 → **SE PUEDE LIBERAR**. Escribe una frase
interpretando el resultado (por qué v1.0 no se libera: incumple los tres criterios).

---

## Paso 15. Sección 14: Revisión y aprobación (celdas [64]–[65])

Markdown: copia la teoría (interesados, documento vivo). La celda [65] con un punto extra para los supuestos:

```python
CHECKLIST = [
    ("Los objetivos de prueba están definidos (7)", len(OBJETIVOS) == 7),
    ("El alcance indica qué entra y qué no", bool(ALCANCE_DENTRO) and bool(ALCANCE_FUERA)),
    ("El enfoque está justificado", len(ENFOQUE) == 7),
    ("Los riesgos tienen RPN calculado", all(len(r) == 8 for r in riesgos)),
    ("Los recursos y la estimación están completos", len(RECURSOS) == 5 and horas_plan > 0),
    ("El cronograma tiene fechas y dependencias", len(CRONOGRAMA) == len(ACTIVIDADES)),
    ("Cada requisito tiene al menos un caso", {c["requisito"] for c in CASOS} == set(REQUISITOS)),
    ("Hay datos normales, límite, negativos y de error",
     {t for t, *_ in DATOS_PRUEBA} == {"Normal", "Límite", "Negativo", "Error"}),
    ("Los criterios de parada están definidos", len(CRITERIOS) == 3),
    ("Los supuestos sobre los requisitos están documentados", len(SUPUESTOS) > 0),  # punto propio
]

tabla(["Punto de revisión", "¿Cumple?"], [[p, "Sí" if ok else "No"] for p, ok in CHECKLIST])

plan_completo = all(ok for _, ok in CHECKLIST)
APROBACION = {
    "revisado_por": "Equipo del proyecto, equipo de calidad y gerencia (simulado)",
    "aprobado_por": "Gerente del proyecto (simulado)",
    "fecha": str(FECHA_INICIO - timedelta(days=3)),
    "version_plan": "1.0",
    "decision": "Aprobado" if plan_completo else "Devuelto para ajustes",
}
print()
tabla(["Campo", "Valor"], list(APROBACION.items()))
```

✔ **Verifica:** los 10 puntos en "Sí" y la decisión "Aprobado". Si "Los riesgos tienen RPN calculado" sale "No",
tu `riesgos` no tiene la forma del Paso 6.

---

## Paso 16. Sección 15: Documento del plan (celdas [66]–[67])

Markdown: copia la lista de las 11 secciones. **Mantén las 11**: los supuestos van dentro de la Introducción, no
como sección nueva.

```python
def md_tabla(encabezados, filas):
    lineas = ["| " + " | ".join(encabezados) + " |", "|" + "---|" * len(encabezados)]
    lineas += ["| " + " | ".join(str(c) for c in fila) + " |" for fila in filas]
    return "\n".join(lineas)


def generar_documento_plan():
    total = len(CASOS)
    pasan_v2 = sum(r == "Pasó" for r in resultados_v2.values())
    partes = [
        "# Plan de pruebas: Cifrado César",
        f"Versión del plan: {APROBACION['version_plan']} | Estado: {APROBACION['decision']} "
        f"| Aprobado por: {APROBACION['aprobado_por']} | Fecha: {APROBACION['fecha']}",

        "## 1. Introducción",
        "Este plan describe las pruebas de la aplicación de consola Cifrado César: cifra y descifra mensajes "
        "desplazando cada letra en el alfabeto español de 27 letras (incluye la ñ) y prueba las 26 claves "
        "posibles. Tiene un fin educativo y no protege información real.",
        md_tabla(["Requisito", "Descripción"], [[r, t] for r, (t, _) in REQUISITOS.items()]),
        "**Dentro del alcance:** " + "; ".join(a[0] for a in ALCANCE_DENTRO) + ".",
        "**Fuera del alcance:** " + "; ".join(a[0] for a in ALCANCE_FUERA) + ".",
        "**Supuestos sobre los requisitos:**",
        md_tabla(["ID", "Pregunta", "Supuesto"], SUPUESTOS),

        "## 2. Objetivos de prueba",
        md_tabla(["Objetivo", "Métrica y meta"], [[o[1], o[2]] for o in OBJETIVOS]),

        "## 3. Enfoque de pruebas",
        md_tabla(["Enfoque", "¿Se usa?", "Justificación"], ENFOQUE),
        "**Roles:** el analista diseña, automatiza y ejecuta; el desarrollador corrige; el líder aprueba.",

        "## 4. Cronograma",
        md_tabla(["ID", "Actividad", "Responsable", "Inicio", "Fin"],
                 [[c[0], c[1], c[2], c[4], c[5]] for c in CRONOGRAMA]),
        f"Esfuerzo planeado: {horas_plan:.0f} horas. Presupuesto: {horas_plan * TARIFA_HORA:,.0f} COP.",

        "## 5. Entorno de pruebas",
        "Hardware: un computador personal. Software: Python 3, pandas y Jupyter o Google Colab. "
        "Red: no se necesita.",

        "## 6. Datos de prueba",
        "Fuente: generador de claves con semilla fija (" + str(SEMILLA) + ") y valores escritos a mano. "
        "Tipos: " + ", ".join(f"{t} ({sum(d[0] == t for d in DATOS_PRUEBA)})"
                              for t in ["Normal", "Límite", "Negativo", "Error"]) + ".",

        "## 7. Casos de prueba",
        md_tabla(["ID", "Descripción", "Esperado", "Estado v1.0", "Estado v1.1"],
                 [[c["id"], c["objetivo"], c["esperado"], resultados_v1[c["id"]], resultados_v2[c["id"]]]
                  for c in CASOS]),

        "## 8. Automatización",
        f"Herramienta: unittest. Se automatizaron {total} de {total} casos. Las pruebas de consola usan una "
        "sesión simulada que reemplaza input() y print(). Las mismas pruebas se usan para la regresión.",

        "## 9. Riesgos y problemas",
        md_tabla(["ID", "Modo de fallo", "RPN", "Nivel"], [[r[0], r[1], r[6], r[7]] for r in riesgos]),
        "Mitigación: los riesgos de nivel alto y medio tienen casos de prioridad alta.",
        md_tabla(["Defecto", "Resumen", "Severidad", "Estado"],
                 [[d.id, d.resumen, d.severidad, d.estado] for d in defectos]),

        "## 10. Reportes y comunicación",
        "Se entrega un informe después de cada ejecución al equipo de desarrollo y al líder del proyecto. "
        "Formato: este documento con las tablas de resultados.",

        "## 11. Conclusión",
        f"La versión 1.0 pasó {sum(r == 'Pasó' for r in resultados_v1.values())} de {total} casos y se "
        f"registraron {len(defectos)} defectos. La versión 1.1 pasó {pasan_v2} de {total} casos. "
        + ("Se cumplen los criterios de parada y se recomienda liberar la versión 1.1."
           if liberar_v2 else "No se cumplen los criterios de parada; se recomienda seguir probando."),
    ]
    return "\n\n".join(partes)


documento = generar_documento_plan()
try:
    from IPython.display import Markdown, display
    display(Markdown(documento))
except ImportError:
    print(documento)
```

✔ **Verifica:** busca con Ctrl+F en el notebook las palabras **"Punto", "Fama", "secreto", "intento", "partida",
"REQ-", "juego"**. Si aparecen, quedó texto del profesor sin adaptar.

---

## Paso 17. Sección 16: Herramientas (celdas [68]–[69])

Copia el markdown y la celda, con una fila extra para la simulación de consola:

```python
HERRAMIENTAS = [
    ("Análisis de riesgos (FMEA)", "Sección 5", "Hojas de cálculo; módulos de riesgo de Jira"),
    ("Estimación", "Sección 6", "Hojas de cálculo; datos históricos en Jira"),
    ("Diagrama de Gantt", "Sección 7", "Microsoft Project; vista de cronograma de Jira"),
    ("Diseño y gestión de casos", "Sección 8", "TestRail, HP ALM, Jira"),
    ("Automatización de pruebas", "Sección 10", "unittest o pytest (código); Selenium, Appium, TestComplete (interfaces)"),
    ("Simulación de la consola", "Secciones 1 y 10", "unittest.mock (patch de input/print); pytest con capsys y monkeypatch"),
    ("Matriz de trazabilidad", "Sección 11", "TestRail, HP ALM"),
    ("Gestión de defectos", "Sección 12", "Jira, HP ALM"),
]
tabla(["Técnica", "Dónde la usamos", "Herramientas reales"], HERRAMIENTAS)
```

---

## Lista final de entrega

- [ ] Título "Cifrado César", "Cómo usarlo" y "Nota"; encabezados `## 1.` … `## 16.` como el profesor.
- [ ] "Restart Kernel & Run All" ejecuta todo sin excepciones (los fallos de unittest de v1.0 son esperados).
- [ ] Supuestos S-1 a S-7 documentados en `SUPUESTOS`.
- [ ] 7 objetivos medibles, alcance dentro/fuera, 7 enfoques justificados, demostración caja negra vs blanca.
- [ ] FMEA con RPN y nivel en `riesgos` (8 campos, ordenado); los riesgos altos tienen casos de prioridad Alta.
- [ ] Estimación bottom-up + PERT, cronograma y Gantt con fechas reales.
- [ ] 3 técnicas de diseño con ejemplos de César (equivalencia, límites, tabla de decisión).
- [ ] Catálogo de 33 casos, cobertura 17/17 = 100 %.
- [ ] Datos de prueba de los 4 tipos.
- [ ] Una prueba automática por caso (el `assert` de catálogo vs pruebas pasa).
- [ ] v1.0: 22/33; matriz de trazabilidad; 5 defectos registrados → cerrados; regresión v1.1: 33/33.
- [ ] Criterios de parada: v1.0 no se libera, v1.1 sí.
- [ ] Checklist de revisión "Aprobado" y documento final generado.

## Errores comunes a evitar

1. **Alfabeto de 26 letras en el oráculo.** Si tú mismo calculas los esperados sin la ñ, tus pruebas "pasarán" con
   un programa malo. Ejemplo: `hola` + 3 es `krñd`, **no** `krod`.
2. **Probar solo con `print` mirando la pantalla.** Eso es prueba manual; la metodología pide `assert` automáticos.
3. **Olvidar el `"4"` final** en las sesiones simuladas.
4. **Copiar celdas sin ejecutar en orden.** Varias funciones usan variables globales (`SUT`, `CASOS`, `resultados_v1`).
5. **Cambiar la forma de las variables del profesor** (`riesgos`, `CASOS`, `DATOS_PRUEBA`, `CRONOGRAMA`): el checklist
   y el documento final dependen de ella.
6. **Que los defectos sembrados no tengan relación con el FMEA.** Cada defecto debe poder rastrearse:
   riesgo (FMEA) → caso (catálogo) → fallo (ejecución) → defecto (DEF) → corrección (v1.1) → cierre.
   Esa cadena es la idea central de todo el plan:

| Riesgo | Casos que lo detectan | Defecto | Corrección en v1.1 |
|---|---|---|---|
| R-01 ñ fuera del alfabeto | CP-18, 19, 20, 25, 26 | DEF-01 | `ALFABETO` de 27 letras |
| R-02 sin vuelta circular | CP-21, 22, 24 | DEF-02 | `% len(ALFABETO)` |
| R-03 límites de la clave | CP-11 | DEF-03 | `CLAVE_MIN <= clave <= CLAVE_MAX` |
| R-04 mensaje de espacios | CP-07 | DEF-04 | `valor.strip() == ""` |
| R-05 tildes en mayúscula | CP-17 | DEF-05 | `maketrans` con `ÁÉÍÓÚ` |

---

## Anexo: comparación con *Sesion07_Punto_y_Fama_Test_Planning*

Comparación celda por celda entre el notebook del profesor y esta guía. **Mismo procedimiento** = la guía produce la
misma celda (teoría + código + variable) con el mismo algoritmo; solo cambian los datos del dominio.

| Celda(s) PyF | Contenido en Punto y Fama | Paso de la guía | Variable(s) producida(s) | ¿Mismo procedimiento? |
|---|---|---|---|---|
| [0] | Título, cómo usarlo, nota de errores sembrados | 0.3 | — | Sí |
| [1] | Diagrama de fases | 0.2 | — | Sí (ya está en tu notebook) |
| [2]–[3] | Preparación: imports, `SEMILLA`, `FECHA_INICIO`, `tabla` | 1 | `SEMILLA`, `FECHA_INICIO`, `tabla` | Sí (idéntica) |
| [4]–[6] | Introducción, reglas del juego, `REQUISITOS` | 2.1 | `REQUISITOS` | Sí |
| [7]–[8] | Versión 1.0 con defectos sembrados + `sut_v1` | 2.2 | `sut_v1`, `MENSAJES` | Sí (5 defectos en vez de 4) |
| [9]–[10] | Partida simulada | 2.3 | `simular_sesion` | Sí (adaptada a consola) |
| [11]–[13] | 7 objetivos medibles + ejercicio | 3 | `OBJETIVOS` | Sí |
| [14]–[15] | Alcance dentro/fuera | 4 | `ALCANCE_DENTRO`, `ALCANCE_FUERA` | Sí |
| [16]–[17] | 7 enfoques | 5 | `ENFOQUE` | Sí |
| [18]–[19] | Caja negra vs caja blanca | 5 | — | Sí (misma conclusión) |
| [20]–[21] | FMEA, `nivel_riesgo`, RPN ordenado | 6 | `MODOS_DE_FALLO`, `riesgos` | Sí (+ `MITIGACION`, ampliación) |
| [22]–[23] | Recursos, bottom-up, PERT, presupuesto | 7 | `RECURSOS`, `ACTIVIDADES`, `horas_plan`, `TARIFA_HORA` | Sí |
| [24]–[27] | Cronograma, Gantt texto y matplotlib | 8 | `CRONOGRAMA`, `inicio_dia`, `fin_dia` | Sí (idéntico) |
| [28]–[30] | 9 pasos, equivalencia, valores límite | 9.1 | — | Sí |
| [31]–[32] | Tabla de decisión + combinaciones | 9.2 | — | Sí (+ tabla del menú, ampliación) |
| [33]–[34] | Catálogo con `caso(...)` de 10 campos | 9.3 | `CASOS` | Sí (33 casos en vez de 22) |
| [35]–[36] | Revisión, grupos, prioridad, cobertura | 9.4 | `grupos`, `cubiertos` | Sí (idéntico) |
| [37]–[39] | Datos de prueba de 4 tipos con generador | 10 | `DATOS_PRUEBA` | Sí (claves en vez de intentos) |
| [40]–[41] | Clase unittest, una prueba por caso + `assert` | 11.1 | `PruebasCifradoCesar` | Sí |
| [42]–[44] | `ejecutar_pruebas`, `resumen`, ejecución v1.0 | 11.2 | `resultados_v1` | Sí (idéntico) |
| [45]–[46] | `probar_datos` | 11.3 | — | Sí (`validar_clave`) |
| [47]–[48] | Matriz de trazabilidad | 12 | `filas_traza_v1` | Sí (idéntico) |
| [49]–[50] | Estados y clase `Defecto` | 13.0 | `ESTADOS`, `Defecto` | Sí (idéntico) |
| [51]–[52] | Registro + `assert` de fallos registrados | 13.1 | `defectos`, `fallidos_v1` | Sí |
| [53]–[54] | Clasificación, causa raíz, asignación | 13.2 | `CLASIFICACION`, `criticos_abiertos_v1` | Sí |
| [55]–[56] | Versión 1.1 con `# corrige DEF-XX` | 13.3 | `sut_v2` | Sí (hereda la consola) |
| [57]–[59] | Regresión y fallos nuevos | 13.4 | `resultados_v2`, `fallos_nuevos` | Sí (idéntico) |
| [60]–[61] | Cierre e historial | 13.5 | — | Sí (idéntico) |
| [62]–[63] | Criterios de parada v1.0 y v1.1 | 14 | `CRITERIOS`, `liberar_v1`, `liberar_v2` | Sí (idéntico) |
| [64]–[65] | Checklist y aprobación | 15 | `CHECKLIST`, `APROBACION` | Sí (+1 punto: supuestos) |
| [66]–[67] | Documento de 11 secciones | 16 | `documento` | Sí (mismas 11 secciones) |
| [68]–[69] | Herramientas reales | 17 | `HERRAMIENTAS` | Sí (+1 fila) |

**Resultado de la comparación:** las 70 celdas del profesor tienen su equivalente en la guía, en el mismo orden, y
cada sección deja la misma variable que el profesor usa después. Los resultados son paralelos:

| Indicador | Punto y Fama | Cifrado César (con esta guía) |
|---|---|---|
| Requisitos | 8 (7 críticos) | 17 (8 críticos) |
| Casos / cobertura por diseño | 22 / 100 % | 33 / 100 % |
| Pasan en v1.0 | 15 de 22 (68.2 %) | 22 de 33 (66.7 %) |
| Defectos registrados | 4 (2 de severidad alta) | 5 (3 de severidad alta) |
| Pasan en v1.1 / fallos nuevos | 22 de 22 / ninguno | 33 de 33 / ninguno |
| Decisión de parada | v1.0 no, v1.1 sí | v1.0 no, v1.1 sí |
| Checklist de revisión | 9 puntos, Aprobado | 10 puntos, Aprobado |

**Diferencias intencionales** (no rompen el procedimiento, se justifican por el dominio):

1. **Sesión simulada en vez de partida simulada.** Punto y Fama prueba una clase sin entrada/salida; César es una
   aplicación de consola con 8 de sus 17 requisitos sobre la interacción (RF-01 a RF-06, RF-16, RF-17). Por eso
   existe `simular_sesion` y hay dos estilos de prueba.
2. **`MENSAJES` se define en la sección 1** y no en la 9, porque la aplicación los muestra al usuario.
3. **Supuestos (`SUPUESTOS`).** El profesor no los tiene porque sus requisitos son cerrados; los del César dejan
   preguntas abiertas (S-1 a S-7). Van dentro de la Introducción del documento para conservar las 11 secciones.
4. **`MITIGACION`, tabla de decisión del menú y fila extra de herramientas**: ampliaciones; no cambian ninguna
   variable que el profesor use.

**Lo que hay que corregir en tu `proyecto.ipynb` actual para que coincida** (encontrado al comparar):

| # | En tu notebook hoy | Qué hacer | Paso |
|---|---|---|---|
| 1 | Título sin tilde; sin "Cómo usarlo" ni "Nota" | Corregir y agregar | 0.3 |
| 2 | Encabezados "Paso 2. Sección 1…", "Paso 3. Sección 2…" | Usar `## 1. Introducción…`, `## 2. Objetivos…` | 0.2 |
| 3 | Dos funciones `tabla` (HTML y pandas); `REQUISITOS` antes de Preparación | Dejar solo la de pandas; mover `REQUISITOS` | 0.3 |
| 4 | v1.0 casi correcta (solo DEF-05) | Reemplazar por la v1.0 con los 5 defectos sembrados | 2.2 |
| 5 | `validar_opcion_v1` y `validar_mensaje_v1` devuelven siempre el mensaje de error | Respetar el contrato `(True, valor)` / `(False, error)` | 2.2 |
| 6 | Sin celda de reglas completa ni teoría de la sección 1 | Agregar markdown de plan de pruebas, SDLC, SUT | 2.1 |
| 7 | No existe la celda de Supuestos (aunque el texto la menciona) | Crear `SUPUESTOS` | 0.4 |
| 8 | `OBJETIVOS` no se muestra con `tabla`; tabla markdown duplicada; celda suelta `len(OBJETIVOS) == 7` | Mostrar con `tabla`, quitar duplicados | 3 |
| 9 | Celda [24]: "caja negra y caja blanca pasan" | Reemplazar por la demostración del Paso 5 | 5 |
| 10 | `riesgos` con S, O, D sin calcular y trazabilidad; `filas_riesgos` de 10 campos | Usar `MODOS_DE_FALLO` → `riesgos` de 8 campos ordenada | 6 |
| 11 | Faltan las secciones 6 a 16 | Seguir los pasos 7 a 17 | 7–17 |
