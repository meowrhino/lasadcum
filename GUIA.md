# Guía: cómo actualizar la web de laSADCUM

Esta guía es para cambiar la web sin depender de nadie: un trabajo nuevo, una fecha del
calendario, el texto del about… Todo se hace con **Visual Studio Code**, un programa gratuito:
cambiáis los ficheros en el ordenador y, al subirlos, la web se publica sola.

> **La regla de oro**: solo se tocan **dos carpetas**: `data/` (lo general: el about, el
> calendario, el menú, el CV de Guillem) y `projects/` (cada trabajo, con sus fotos). Lo demás
> es el código: mejor no tocarlo.

Cuando subís un cambio, la web se actualiza sola en **1 o 2 minutos**. Si os equivocáis en algo,
la web **no se rompe**: se queda como estaba hasta que lo arregléis (punto 9, *Si algo sale en rojo*).
El blog va aparte: se escribe desde la propia web (punto 8).

**¿Qué queréis hacer?**

| | |
|---|---|
| Una pieza nueva (un trabajo, con su página) | punto 4 |
| Una fecha en el calendario | punto 5 |
| Un enlace: en el calendario, o dentro de un texto | puntos 5 y 3 |
| Cambiar el about, el CV de Guillem, Instagram… | punto 6 |
| Escribir en el blog | punto 8 |
| Algo sale en rojo | punto 9 |

Una sección nueva en el menú (al lado de about, calendari, treballs…) no se hace desde aquí:
pedídnosla.

---

## 0. Antes de empezar (solo la primera vez)

1. Haceos una cuenta en [github.com](https://github.com) y pasadnos el nombre de usuario.
2. Os pasamos **una copia de la web a vuestra cuenta**: desde ese momento es vuestra.
3. Instalad **Visual Studio Code**: https://code.visualstudio.com
4. Abridlo y traed la web: a la izquierda, el icono de las ramas (**Source Control**) →
   **Clone Repository** → **Clone from GitHub** → entrad con vuestra cuenta → elegid la web →
   elegid una carpeta del ordenador → **Open**. Si pide instalar Git, aceptad.
   **Esa carpeta, fuera de Google Drive o Dropbox**: se pelean con los ficheros de Git.
5. Decidle a git quién sois (si no, el primer **Commit** se para): en VS Code, *Terminal* →
   *New Terminal*, y estas dos líneas, con vuestro nombre y el correo de la cuenta de GitHub:
   `git config --global user.name "laSADCUM"` y `git config --global user.email "lasadcum@gmail.com"`.
6. Instalad la extensión **Live Server** (en VS Code, el icono de los cuadraditos → buscad
   "Live Server" → **Install**). Es para ver los cambios antes de subirlos (punto 7).

Para preparar las fotos, **imgToWeb**: https://meowrhino.github.io/imgToWeb/ (las pasa al
formato de la web, `.webp`, al tamaño justo). **Abridlo con Chrome o Firefox**, no con Safari:
Safari no sabe hacer `.webp`.

---

## 1. Cómo está organizado

```
data/
  site.json          ← lo general: las listas de treballs, el menú, Instagram, Vimeo, la newsletter
  about.json         ← el texto del about, en ca, es y en
  agenda.json        ← el calendario: una fecha, un bloque
  guillem.json       ← la bio y el CV de Guillem (about → Guillem Jiménez)
projects/
  navaja/
    project.json     ← el texto, los créditos, los vídeos…
    img/1.webp       ← las fotos, por número: 1.webp, 2.webp, 3.webp…
  everafter/
  …
```

**Un trabajo, una carpeta.** El nombre de la carpeta es también su dirección en la web
(`projects/navaja/` → `lasadcum.com/trabajos/navaja/`): minúsculas, números y guiones, sin
acentos ni espacios.

---

## 2. Cómo se hace un cambio

1. **Antes de nada, bajad la última versión**: en la barra de abajo del todo, las flechas ⟳
   (**Sync**). Así tenéis lo que está publicado.
2. A la izquierda, abrid el fichero (por ejemplo `data/agenda.json`) y cambiad lo que haga
   falta. Guardad con **Cmd+S**.
   Si algo sale **subrayado en rojo**, hay una coma o unas comillas mal, o un campo mal
   escrito: arregladlo antes de seguir (punto 9). **VS Code os ayuda**: si pasáis el ratón por
   encima de un campo (`"title"`, `"year"`…) os dice qué es, y dentro de las llaves,
   **Ctrl+Espacio** os enseña qué campos se pueden poner. Lo sabe por la primera línea de cada
   JSON (`"$schema": …`): **no la borréis**.
3. Mirad cómo queda (punto 7) si queréis.
4. A la izquierda, el icono de las ramas (**Source Control**): escribid en una línea qué habéis
   cambiado ("calendario: fechas de febrero") y pulsad **Commit**.
5. Pulsad **Sync Changes** (el mismo botón azul). Ya está.

**Para ver si se ha publicado**: en la página de la web en GitHub, al lado del último cambio sale
una bolita: amarilla mientras se publica, verde ✓ cuando ya está, roja ✗ si algo ha fallado
(entonces, el punto 9).

---

## 3. Los tres idiomas

Cualquier texto se puede escribir de dos maneras:

```json
"title": "NAVAJA"
"kind": { "ca": "peça escènica", "es": "pieza escénica", "en": "stage piece" }
```

La primera, para lo que no se traduce (nombres, títulos de obra). La segunda, para todo lo
demás. **Si falta un idioma, sale el catalán** (o el que haya). Los textos largos van en
párrafos: una lista de textos, cada uno entre comillas y separados por comas:

```json
"text": {
  "ca": ["Primer paràgraf.", "Segon paràgraf."],
  "es": ["Primer párrafo.", "Segundo párrafo."],
  "en": ["First paragraph.", "Second paragraph."]
}
```

Dentro de un texto, `**así**` sale en negrita y `[así](https://…)` es un enlace: entre
corchetes lo que se lee, entre paréntesis a dónde lleva, la dirección entera con `https://`.
Por ejemplo: `"Més informació [AQUÍ](https://www.cccb.org/…)."` Los enlaces a otras webs se
abren en una pestaña nueva, solos.

---

## 4. Añadir un trabajo

1. **Copiad la carpeta de un trabajo parecido** dentro de `projects/` (clic derecho → *Copy* y
   *Paste*) y ponedle el nombre nuevo: `projects/nombre-del-trabajo/`.
2. **Las fotos**: pasadlas por imgToWeb, que las llama `1.webp`, `2.webp`… y metedlas en su
   `img/` (borrad las de la carpeta que habéis copiado). Arrastrarlas a la columna de la
   izquierda de VS Code ya vale.
3. **El `project.json`**: cambiad los campos (la tabla, abajo).
4. **Que salga en la web**: en `data/site.json` → `lists`, añadid el nombre de la carpeta a la
   lista que toque, en el sitio en que tiene que salir:

```json
"propias": {
  "name": { "ca": "Produccions pròpies", "es": "Producciones propias", "en": "Own productions" },
  "projects": ["everafter", "nombre-del-trabajo", "navaja", …]
}
```

Un trabajo que va **dentro de otro** (como la cápsula dentro de ACLUCALLS) se pone así:
`{ "project": "aclucalls", "parts": ["capsula-aclucalls"] }`. Y uno que tiene que tener su
página pero **no salir en la lista** (para mandarlo a alguien): `{ "project": "x", "visible": false }`.

| campo | qué es | ejemplo |
|---|---|---|
| `title` | el título | `"NAVAJA"` |
| `year` | el año, sin comillas | `2024` |
| `kind` | *(opcional)* la línea gris de debajo del título | `{ "ca": "peça escènica / laSADCUM", … }` |
| `text` | el texto, en párrafos y por idioma | `{ "ca": ["…"], "es": ["…"], "en": ["…"] }` |
| `awards` | *(opcional)* los premios, uno por línea | `{ "ca": ["Premi …"], … }` |
| `credits` | la ficha artística, un rol por línea | `[{ "role": { "ca": "Direcció", "es": "Dirección", "en": "Director" }, "name": "Guillem Jiménez" }]` |
| `videos` | *(opcional)* YouTube (también los shorts, que salen en vertical) o Vimeo. Sin `title` dice «veure el tràiler» | `[{ "url": "https://youtu.be/…", "title": "Trailer" }]` |
| `full_note` | *(opcional)* `false` quita «Per veure la peça completa…» de debajo de los vídeos, si no hay vídeo completo | `false` |
| `photo_credit` | *(opcional)* quién ha hecho las fotos | `"Fotos: Alan Gomis"` |
| `cover` | la foto que sale al pasar el ratón por la lista de treballs y al compartir el enlace (WhatsApp, Instagram…). Por su número si es de las de la galería; si no, metedla en `img/` con un nombre (sin espacios ni acentos) y poned ese nombre, sin `.webp`: no sale en la página del trabajo | `"1"`, `"CURSOR"` |
| `photos` | las fotos, en el orden en que salen | `["1", "2", "3"]` |
| `description` | *(opcional)* lo que sale en Google y al compartir; si no está, el primer párrafo | `{ "ca": "…", … }` |

---

## 5. Añadir una fecha al calendario

En `data/agenda.json`, **copiad un bloque que ya esté** (de `{` a `},`, con la coma) y cambiad
los campos. El orden da igual: la web ordena por fecha y pasa sola al gris lo que ya ha pasado.

```json
{
  "date": "2027-02-25",
  "days": "25/02",
  "text": {
    "ca": "EVERAFTER / Mercat de les Flors, Barcelona (Espanya)",
    "es": "EVERAFTER / Mercat de les Flors, Barcelona (España)",
    "en": "EVERAFTER / Mercat de les Flors, Barcelona (Spain)"
  },
  "link": "https://mercatflors.cat/es/espectacle/everafter/"
},
```

| campo | qué es | ejemplo |
|---|---|---|
| `date` | el primer día, siempre `AAAA-MM-DD`: con esta se ordena | `"2027-02-25"` |
| `days` | cómo se escriben los días | `"25/02"`, `"24 i 25/05"`, `"05 al 28/05"` |
| `text` | qué y dónde | `"NAVAJA / La Mutant, Valencia (Espanya)"` |
| `link` | *(opcional)* a dónde lleva: entradas, la web del festival | `"https://…"` |

**Los enlaces del calendario**: con `link`, **toda la línea** se vuelve enlace (y se abre en una
pestaña nueva). Si el texto acaba en `- info`, `- entrades` o `- tickets`, ese trozo no sale: ya lo
dice el enlace. Sin `link`, la línea sale sin enlace, tal cual («Info aviat» incluido). El `link`
siempre empieza por `https://`; para llevar a una pieza vuestra, su dirección entera:
`"https://lasadcum.com/trabajos/everafter/"`.

---

## 6. El about, Guillem y lo general

- **El about**: `data/about.json`, un párrafo por línea en cada idioma.
- **La bio y el CV de Guillem**: `data/guillem.json`, en los tres idiomas como el about. `bio`, en
  párrafos; `cv`, una línea por cosa, en el orden en que salen (los nombres de las piezas, entre «»,
  iguales en los tres). `title_bio` y `title_cv` son los títulos en gris de cada parte. Hay una
  página por idioma: `lasadcum.com/about/guillem/`, `/es/about/guillem/` y `/en/about/guillem/`.
- **La foto del about**: una al azar de las del blog, distinta en cada visita; no hay que tocar nada.
- **Instagram, Vimeo, la newsletter, el correo**: `data/site.json`. El correo, `"email"`: sale el
  primero en contacte (con `null`, no sale).
- **Los textos fijos** (el menú, «veure el tràiler», «Per veure la peça completa…»):
  `data/site.json` → `menu`.
- **Los colores de la marca** (la-SAD-CUM sale con tres al azar en cada visita): `data/site.json`
  → `colors`, uno por línea. Para quitar uno, borrad su línea (y la coma, si era el último);
  para añadir, un nombre de color de HTML (`"gold"`; dentro de la lista, **Ctrl+Espacio** los
  enseña) o un código (`"#ff00aa"`). Tres como mínimo.

**Lo que sale en Google y al compartir**: el título de cada trabajo, su `description` (o el primer
párrafo) y su foto `cover`; en el resto de páginas, `description` de `data/site.json`. Mientras
`"url"` de `data/site.json` sea `null` (sin dominio), Google no la indexa.

---

## 7. Ver los cambios antes de subirlos

En VS Code, el botón **Go Live** (abajo a la derecha): se abre la web en el navegador, con
vuestros cambios, y se recarga sola cada vez que guardáis. Si algo no se publicaría (una foto que
no está, una coma), en vez de la página sale qué es y dónde. Los avisos (un texto que falta en un
idioma, una foto que pesa demasiado) salen en una franja amarilla arriba.

---

## 8. El blog

El blog **no se toca desde VS Code**: se escribe desde la web, también con el móvil, y sale al
momento, sin esperar a nada.

1. Entrad en **lasadcum.com/admin/** y poned la contraseña.
2. Escribid el texto (dejad una línea en blanco entre párrafos) y, si queréis, elegid una imagen:
   se pasa sola al formato de la web, no hace falta imgToWeb.
3. **publicar**. Sale arriba de todo en lasadcum.com/blog/, y su foto puede salir, al azar,
   en el about.

- **Corregir un post**: no se edita. Se borra (**esborrar**, al lado de su fecha) y se vuelve a
  publicar bien. Lo borrado deja de salir, también su foto, pero no se pierde del todo: si fue
  sin querer, escribidnos.
- **Una copia de todo el blog, cada domingo**: lo que sale en el blog se copia solo a vuestro
  GitHub, los textos en `data/blog.json` y las fotos en `assets/img/blog/`. No tenéis que hacer
  nada. **La copia no se edita**: va de la web a GitHub, no al revés. Si cambiáis
  `blog.json` o ponéis una foto en `assets/img/blog/`, no sale en la web, y el domingo
  siguiente se rehace y se pierde. Para publicar o corregir, siempre /admin/. Si la queréis al momento: en GitHub,
  *Actions* → «copia del blog» → *Run workflow*. Como la copia sube un cambio a GitHub, el
  domingo VS Code os dirá que hay algo nuevo: **Sync** lo baja. Si un domingo GitHub abre un
  aviso (*Issues*) «La copia del blog ha fallado», la web está bien: volved a lanzarla (*Run
  workflow*) y, si vuelve a fallar, escribidnos. Cuando vuelve a ir, el aviso se cierra solo.
- Lo **esborrat** sale de la copia, pero no se pierde: con la sesión abierta,
  lasadcum.com/api/export descarga los textos de todo, también lo borrado (las fotos siguen en
  Cloudflare → R2 → `lasadcum-blog`).
- **Cambiar la contraseña**: en Cloudflare, *Workers & Pages* → **lasadcum** → *Settings* →
  *Variables and Secrets* → `PASSWORD` → editar. Después hay que volver a entrar. Ojo: es el
  *Variables and Secrets* de arriba, tipo **Secret**; no el de *Build*, que el blog no ve.
- **sortir**, abajo del todo en /admin/, cierra la sesión (en un ordenador que no es vuestro).

---

## 9. Si algo sale en rojo

**Casi siempre es una coma.** Lo que más pasa:

- **Una coma de más** al final de una lista o de un bloque: `["1", "2",]` → `["1", "2"]`.
- **Una coma de menos** entre dos bloques: `} {` → `}, {`.
- **Unas comillas sin cerrar**: `"title": "NAVAJA` → `"title": "NAVAJA"`.
- **Una foto que no está**: en `photos` pone `"7"` pero en `img/` no hay `7.webp`.
- **Un nombre de carpeta mal escrito** en `data/site.json` → `lists`.

Si la bolita del último cambio sale roja ✗, pulsadla: el mensaje dice qué fichero y qué línea.
La web sigue como estaba hasta que lo arregléis y volváis a subir. Si no sale, escribidnos.

---

Web: [meowrhino.studio](https://meowrhino.studio)
