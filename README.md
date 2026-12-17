> **English summary** · CompTIA::Lab is a single-file web platform (HTML, CSS and vanilla JavaScript, no dependencies) to practice CompTIA Security+ SY0-701 exams. It supports multiple local profiles, timed practice exams, attempt history, per-domain score statistics drawn with pure SVG, and importable JSON question banks. All data stays in the browser's localStorage. I built it to prepare for my own Security+ certification.

---


# CompTIA::Lab — Plataforma de exámenes SY0-701

Plataforma web para practicar exámenes tipo test de CompTIA Security+ (SY0-701). Todo el proyecto vive en un único archivo (`plataforma.html`): HTML, CSS y JavaScript, sin librerías externas ni CDN. Puede abrirse directamente desde el disco (`file://`) o servirse desde una URL (por ejemplo, GitHub Pages); en ambos casos, tus perfiles y tu histórico se guardan localmente en el navegador de este dispositivo. Las gráficas están dibujadas a mano con SVG puro.

## Cómo abrirlo

Puedes usarlo de dos formas:

- **Localmente**: haz doble clic en [`plataforma.html`](plataforma.html) y se abrirá en tu navegador por defecto (funciona directamente con `file://`, no necesita servidor).
- **Desde una URL**: si el proyecto está publicado (por ejemplo, en GitHub Pages), simplemente abre esa dirección en tu navegador.

En ambos casos, los datos (perfiles, exámenes importados, histórico) se guardan en el `localStorage` del navegador de este dispositivo — nunca se envían a ningún servidor.

## Uso

### 1. Perfiles

Al abrir la plataforma por primera vez se te pedirá crear un perfil. La idea es que varias personas puedan compartir el mismo ordenador sin mezclar sus resultados:

- **Crear**: escribe un nombre y pulsa "Crear perfil". No hay límite de perfiles.
- **Seleccionar**: haz clic en la tarjeta de un perfil para activarlo. Puedes cambiar de perfil en cualquier momento desde el botón "Cambiar perfil" del menú superior.
- **Borrar**: el icono 🗑 de cada tarjeta elimina el perfil y **todo su histórico** (pide confirmación antes de hacerlo). No afecta a los exámenes importados, que son compartidos por todos los perfiles.

### 2. Exámenes disponibles: automáticos y manuales

Hay dos formas de que un examen aparezca en la lista de "Exámenes", y ambas conviven sin problema:

**a) Carga automática desde el repositorio.** Al iniciar, la plataforma hace `fetch('examenes/index.json')` (ruta **relativa**, sin `/` inicial — necesario porque el sitio puede servirse desde un subdirectorio en GitHub Pages) y, por cada entrada de ese índice, obtiene el `.json` correspondiente dentro de [`examenes/`](examenes/), lo descifra y lo añade a la lista, disponible para todos los perfiles. No hace falta hacer nada: si el repositorio incluye exámenes en `examenes/` y están listados en `examenes/index.json`, aparecen solos.

Esta carga es best-effort y nunca rompe la app: si `examenes/index.json` no existe, no responde, o el sitio se abre con `file://` (donde los navegadores suelen bloquear `fetch` por CORS), la plataforma simplemente sigue funcionando solo con lo que se importe manualmente — sin mostrar ningún error al usuario (queda un aviso discreto en la consola del navegador, para depurar). Lo mismo si un examen individual del índice falla al cargarse: los demás se cargan igual.

El formato de `examenes/index.json` es un array simple:

```json
[
  { "archivo": "diagnostico-01.json", "id": "diagnostico-01", "titulo": "Diagnóstico inicial SY0-701" }
]
```

**b) Importación manual.** Desde la pestaña "Importar", pulsa "Elegir archivo .json" y selecciona un examen con el formato descrito más abajo. La plataforma:

1. Valida que el archivo tenga la estructura correcta.
2. Descifra automáticamente `respuesta_correcta` y la retroalimentación de cada pregunta (cifrado César, ver más abajo) — ya sea el `feedback` por opción (formato recomendado) o el campo `explicacion` único (formato antiguo, ver [Retrocompatibilidad](#retrocompatibilidad-formato-antiguo)).
3. Comprueba que la respuesta descifrada coincide con una de las opciones — si no coincide, avisa con un error claro (normalmente indica que el archivo no está cifrado con César +7 o está corrupto).
4. Guarda el examen ya descifrado en `localStorage`, disponible para **todos** los perfiles de esta plataforma.

Si importas un archivo con un `id` de examen que ya existe **en tus importaciones manuales**, se actualiza (sobrescribe) ese examen conservando el histórico de intentos ya registrado.

**Sin duplicados entre ambas vías**: si un examen cargado automáticamente del repositorio tiene el mismo `id` que uno importado manualmente, no se duplica en la lista — se muestra la versión importada manualmente.

### 3. Resolver un examen

Desde "Exámenes", pulsa "Comenzar prueba" (o "Repetir prueba" si ya lo hiciste antes). Todas las preguntas son de opción múltiple: se responde tocando/clicando la opción, nunca escribiendo texto.

**Retroalimentación al instante, por opción.** En cuanto tocas una opción, la pregunta muestra un mensaje explicando específicamente esa elección:

- Si tocaste la opción **correcta**: un mensaje verde (✓ "Correcto") explica por qué esa opción es la acertada.
- Si tocaste una opción **incorrecta**: un mensaje rojo (✗ "Incorrecto") explica por qué esa opción concreta está mal, y además se marca visualmente cuál era la opción correcta.
- Puedes cambiar tu respuesta tocando otra opción: el mensaje se actualiza para la nueva elección.
- El color nunca es el único indicador: cada estado lleva su icono (✓/✗) y su etiqueta de texto ("Correcto"/"Incorrecto"), para que sea accesible sin depender de la percepción del color.

Debes responder todas las preguntas antes de poder enviar el examen. Al enviarlo verás:

- La nota final en porcentaje.
- Cada pregunta corregida (✓ correcta / ✗ incorrecta), marcando cuál era la respuesta correcta.
- La retroalimentación de tu respuesta y, si fallaste, también la de la respuesta correcta — la misma explicación por opción que viste durante la prueba.

### 4. Histórico

Cada vez que repites un examen se guarda un intento nuevo con su fecha y su porcentaje de acierto. **No se borra nada al repetir**: el intento más reciente pasa a ser el "actual" en la lista de exámenes, pero todo el histórico queda disponible para las estadísticas.

### 5. Estadísticas

En la pestaña "Estadísticas" (por perfil activo) encontrarás:

- **Evolución por intento**: gráfica de líneas (SVG) con el % de acierto de cada intento a lo largo del tiempo.
- **Desglose por dominio**: gráfica de barras (SVG) con el % de acierto agregado por dominio del temario SY0-701, para detectar fortalezas y debilidades.
- **Resumen**: promedio general, mejor nota, número de pruebas completadas y tendencia (comparación entre tus dos últimos intentos).

### 6. Exportar resumen

El botón "Exportar resumen" (dentro de Estadísticas) descarga un archivo `.json` con todo el histórico del perfil activo: cada intento (examen, fecha, %, desglose por dominio) y los totales agregados. Pensado para compartirlo y recibir análisis o exámenes nuevos personalizados a partir de él.

## Cifrado César (+7) — cómo funciona

Los exámenes se distribuyen con campos ofuscados: `respuesta_correcta` y la retroalimentación de cada pregunta (`feedback`, con una entrada por opción — o `explicacion` en el formato antiguo). Se usa un cifrado César clásico con **desplazamiento +7** sobre el alfabeto latino.

**Importante:** en el formato `feedback`, las **cuatro** entradas (`A`, `B`, `C`, `D`) van cifradas, no solo la de la opción correcta. Si solo se cifrara la de la respuesta correcta, esa sería la única que se "vería rara" en el `.json` y delataría la respuesta sin necesidad de descifrar nada — cifrar las cuatro evita justo eso.

> ⚠️ **Esto NO es seguridad real.** Un César es reversible en segundos por cualquiera (incluso a mano, o con las mismas funciones de este archivo). Su único objetivo es evitar que alguien lea la respuesta correcta "a simple vista" al abrir el `.json`, no proteger el contenido de un ataque real. La clave (el desplazamiento +7) es pública y está documentada aquí a propósito, para que cualquiera pueda generar sus propios exámenes compatibles.

**Mecanismo exacto:**

- Solo se desplazan las letras `A-Z` y `a-z` (26 posiciones, con salto circular: la `Z` cifrada da `G`, la `z` da `g`).
- Se conserva mayúsculas/minúsculas.
- **Todo lo demás se deja tal cual**: espacios, dígitos, signos de puntuación, y también las vocales acentuadas (á, é, í, ó, ú), la `ñ`/`Ñ` y cualquier otro carácter fuera de `A-Z`/`a-z`.
- **Cifrar** = desplazar +7. **Descifrar** = desplazar -7 (equivalente a +19).

Ejemplo mínimo (una letra de respuesta):

```
"A" cifrado con César +7 → "H"
```

Ejemplo con una explicación completa (respeta acentos, comas y puntos):

```
Original: El salting anade un valor aleatorio antes de aplicar el hash, evitando ataques de diccionario.
Cifrado:  Ls zhsapun huhkl bu chsvy hslhavypv hualz kl hwspjhy ls ohzo, lcpahukv hahxblz kl kpjjpvuhypv.
```

```
Original: La confidencialidad, la integridad y la disponibilidad forman la triada CIA.
Cifrado:  Sh jvumpklujphspkhk, sh pualnypkhk f sh kpzwvupipspkhk mvythu sh ayphkh JPH.
```

Pseudocódigo del cifrado (idéntico al implementado en `plataforma.html`):

```
para cada caracter del texto:
  si es A-Z:  caracter = ((caracter - 'A' + desplazamiento) mod 26) + 'A'
  si es a-z:  caracter = ((caracter - 'a' + desplazamiento) mod 26) + 'a'
  si no:      caracter queda igual

cifrar   -> desplazamiento = +7
descifrar -> desplazamiento = -7
```

Con esto, cualquiera puede escribir un pequeño script (Python, JS, lo que sea) que genere exámenes compatibles con esta plataforma: solo hay que aplicar exactamente esta regla a `respuesta_correcta` y a cada entrada de `feedback` antes de guardar el `.json`.

## Formato del archivo de examen (.json)

Un archivo de examen es un único objeto JSON con esta forma. El campo `feedback` (retroalimentación por opción) es el formato **recomendado**:

```json
{
  "id": "cripto-01",
  "titulo": "Criptografía y PKI - Nivel básico",
  "descripcion": "Repaso de hashing, cifrado simétrico/asimétrico, PKI y certificados.",
  "version": 1,
  "preguntas": [
    {
      "id": 1,
      "dominio": "Criptografia",
      "enunciado": "¿Qué técnica añade un valor aleatorio a una contraseña antes de aplicar el hash?",
      "opciones": {
        "A": "Salting",
        "B": "Cifrado",
        "C": "Esteganografía",
        "D": "Encoding"
      },
      "respuesta_correcta": "H",
      "feedback": {
        "A": "Jvyyljav. Ls zhsapun hñhkl hslhavyplkhk hualz kls ohzo, lcpahukv hahxblz kl kpjjpvuhypv f yhpuivd ahislz.",
        "B": "Pujvyyljav. Ls jpmyhkv wyvalnl jvumpklujphspkhk, wlyv uv lz sh aéjupjh xbl ylmblygh ls ohzo kl buh jvuayhzlñh.",
        "C": "Pujvyyljav. Sh lzalnhuvnyhmíh vjbsah khavz kluayv kl vayv hyjopcv, uv mvyahsljl jvuayhzlñhz.",
        "D": "Pujvyyljav. Lujvkpun lz buh ayhuzmvythjpóu ylclyzpisl, uv hñhkl hslhavyplkhk up wyvalnl jvuayh mblygh iybah."
      }
    }
  ]
}
```

Descifrando cada entrada de `feedback` con César -7 se obtiene:

- `A`: "Correcto. El salting añade aleatoriedad antes del hash, evitando ataques de diccionario y rainbow tables."
- `B`: "Incorrecto. El cifrado protege confidencialidad, pero no es la técnica que refuerza el hash de una contraseña."
- `C`: "Incorrecto. La esteganografía oculta datos dentro de otro archivo, no fortalece contraseñas."
- `D`: "Incorrecto. Encoding es una transformación reversible, no añade aleatoriedad ni protege contra fuerza bruta."

(Nótese que las vocales acentuadas y la `ñ` pasan sin cifrar, tal como se explica más arriba — solo se desplazan las letras `A-Z`/`a-z`.)

Campos del examen:

| Campo | Tipo | Cifrado | Descripción |
|---|---|---|---|
| `id` | string | no | Identificador único del examen. Si se reimporta un archivo con el mismo `id`, se actualiza el examen. |
| `titulo` | string | no | Título mostrado en la lista de exámenes. |
| `descripcion` | string | no | Descripción corta (opcional). |
| `version` | número | no | Versión del examen (opcional, informativo). |
| `preguntas` | array | — | Lista de preguntas. Puede tener cualquier número de elementos. |

Campos de cada pregunta:

| Campo | Tipo | Cifrado | Descripción |
|---|---|---|---|
| `id` | string o número | no | Identificador único de la pregunta dentro del examen. |
| `dominio` | string | no | Uno de los dominios del temario SY0-701, por ejemplo: `Conceptos generales`, `Amenazas`, `Arquitectura`, `Operaciones de seguridad`, `Gestion de riesgos y gobernanza`, `Criptografia`. Se usa para el desglose por dominio del panel de estadísticas. |
| `enunciado` | string | no | Texto de la pregunta. |
| `opciones` | objeto | no | Pares `letra: texto`, mínimo 2 alternativas (normalmente `A`-`D`). |
| `respuesta_correcta` | string | **sí (César +7)** | Letra de la opción correcta, cifrada. Ejemplo: `A` → `H`. |
| `feedback` | objeto | **sí (César +7), las 4 entradas** | Una entrada por cada letra de `opciones`. El texto de la opción correcta explica por qué acierta; el de cada opción incorrecta explica por qué falla esa opción concreta. **Las cuatro deben ir cifradas**, no solo la de la respuesta correcta — así ninguna se delata por ir en claro. |

### Retrocompatibilidad (formato antiguo)

Los exámenes generados con el esquema anterior (una única `explicacion` cifrada en vez de `feedback`) se siguen importando y funcionando sin cambios:

```json
{
  "id": 1,
  "dominio": "Criptografia",
  "enunciado": "¿Qué técnica añade un valor aleatorio a una contraseña antes de aplicar el hash?",
  "opciones": { "A": "Salting", "B": "Cifrado", "C": "Esteganografía", "D": "Encoding" },
  "respuesta_correcta": "H",
  "explicacion": "Ls zhsapun huhkl bu chsvy hslhavypv hualz kl hwspjhy ls ohzo, lcpahukv hahxblz kl kpjjpvuhypv."
}
```

En este caso, la plataforma descifra `explicacion` y la muestra como retroalimentación **general** sin importar qué opción haya tocado el usuario (correcta o incorrecta) — no hay un mensaje distinto por opción, pero el examen es totalmente funcional. Cada pregunta debe traer `feedback` **o** `explicacion`; si no trae ninguno de los dos, la importación se rechaza con un error explicando qué falta.

`feedback` es el formato recomendado para exámenes nuevos porque da una explicación específica de por qué cada opción concreta es correcta o incorrecta.

## Nota honesta sobre la ofuscación

El cifrado César usado aquí **no es un mecanismo de seguridad**. Cualquiera con un mínimo de curiosidad (o esta misma página) puede descifrarlo en segundos. Solo sirve para que la respuesta correcta y la retroalimentación no salten a la vista al abrir el `.json` en un editor de texto. Si necesitas proteger contenido de verdad, esto no es la herramienta adecuada.

## Estructura del proyecto

```
plataforma.html          → toda la aplicación (HTML + CSS + JS)
README.md                → este archivo
examenes/                → exámenes .json cargados automáticamente al iniciar
examenes/index.json      → índice de exámenes disponibles (archivo, id, título)
examenes/<archivo>.json  → cada examen, con las mismas claves que un examen importado manualmente
```

Para añadir un examen a la carga automática: coloca el `.json` (con el formato descrito abajo) dentro de `examenes/` y agrega una entrada en `examenes/index.json` con su `archivo`, `id` y `titulo`.
