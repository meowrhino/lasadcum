# Traspaso: la web y el blog a la cuenta de laSADCUM

Se le pasa una copia del repositorio a su cuenta de GitHub, y la publica **Workers Builds en su
Cloudflare** con `lasadcum.com`: la web (`dist/`) y el Worker del blog (`worker/index.mjs`), con
sus posts en D1 y sus fotos en R2, todo en su cuenta. El de meowrhino se queda de archivo en
`meowrhino.github.io/lasadcum/` (sin indexar, con los posts de ejemplo). Desde el traspaso son
dos repositorios separados: los cambios, en el suyo.

Tiempo: unos 30 minutos, más lo que tarden los DNS.

**Estado (2026-12-03)**: traspasada el 2026-11-05 a `lasadcum-sketch/web`. Desde el 2026-12-03
sale en **`lasadcum.com`** (y `www.`), todavía con `noindex`: falta el `url` de `data/site.json`,
que es su primer cambio en el paso 7. Queda: su ordenador (paso 7), lo de indexar (pasos 6 y 8)
y que nos den acceso a su Cloudflare (paso 5).

## Antes

- [x] `main` al día y sin cambios a medias (`git status` limpio), y `node build/build.mjs` sin ✗.
- [ ] Traen el ordenador con **VS Code y git** (Mac: `xcode-select --install`; `git --version` lo comprueba).
- [x] Tienen cuenta de GitHub. Su usuario: `<su-usuario>`.
- [x] Su cuenta de Cloudflare con `lasadcum.com` dentro (el DNS).
- [x] **R2 activado** en su Cloudflare (*R2 Object Storage* → *Purchase R2 Plan*, el gratis). Pide
      una tarjeta aunque no cobre: que la pongan ellos. Sin R2, el primer deploy falla.
- [x] La contraseña del blog, la que han elegido. **No se escribe en el repo** (es público): solo
      en Cloudflare, paso 3.

## 1. Su copia, sin historial

- [x] En su cuenta, **New repository** → `lasadcum`, vacío (sin README ni licencia). Puede ser
      **privado**: lo publica Cloudflare, no Pages.
- [x] Desde esta carpeta:
      ```bash
      rm -rf /tmp/lasadcum && mkdir /tmp/lasadcum && git archive HEAD | tar -x -C /tmp/lasadcum
      cd /tmp/lasadcum && rm -r CLAUDE.md TRASPASO.md manus .claude
      git init -b main && git add -A && git commit -m "La web de laSADCUM"
      git push https://github.com/<su-usuario>/lasadcum.git main
      ```
      (si pide permiso, que nos añada antes como colaboradores, paso 5). Nada de `push --mirror`.
- [x] En su copia no van `CLAUDE.md`, `TRASPASO.md`, `manus/` ni `.claude/` (son nuestros; `.claude/` se
      quitó el 2026-12-03, antes de que clonaran). `GUIA.md` y
      `README.md` sí.

## 2. Workers Builds, en su Cloudflare

- [x] *Workers & Pages* → *Create* → *Import a repository* → su `lasadcum`. Lo que sale por
      defecto vale; **Project name: `lasadcum`** (el `name` de `wrangler.jsonc`: si ponen otro,
      falla).
- [x] **Antes del primer deploy, el bucket de R2**: *R2 Object Storage* → *Create bucket* →
      `lasadcum-blog`. Wrangler no lo crea (lasadcum, 2026-11-05: falló con "R2 bucket not
      found"); D1 sí, solo, con el primer deploy.
- [x] Sale en `lasadcum.<su-subdominio>.workers.dev`, con `noindex` (todavía sin `url`).

## 3. La contraseña del blog

- [x] *Workers* → **lasadcum** → *Settings* → *Variables and Secrets* → *Add* → tipo **Secret**,
      nombre `PASSWORD`, valor: la suya. La escriben ellos. **No en *Build → Variables and
      secrets*** (eso solo lo ve el build) **ni como *Text*** (el siguiente deploy lo borra):
      lasadcum, 2026-11-05. Si falta, `/api/login` lo dice.
- [x] En `…workers.dev/admin/`: entra con la contraseña y **sortir** cierra la sesión.

## 4. El dominio

- [x] (2026-12-03) *Workers* → **lasadcum** → *Settings* → *Domains & Routes* → *Add* → *Custom domain*:
      `lasadcum.com`, y otro con `www.lasadcum.com`. Si el dominio apuntaba a Cargo, quitar antes
      esos registros DNS (lasadcum: dos `A`, 3.215.100.79 y 3.234.189.133, y `www` → `domain.cargo.site`).
- [ ] Después, en *Domains & Routes*, `workers.dev` → *Disable* (y *Preview URLs*), para que la web
      salga en una sola dirección. La copia del domingo no lo nota si ya está el `url` de abajo.
- [ ] En su copia, `data/site.json` → `"url": "https://lasadcum.com"`, commit y push (lo hacen
      ellos, como en la GUIA: es su primer cambio). Desde aquí se indexa.

## 5. Que nos dejen entrar

- [x] GitHub, su repo: *Settings* → *Collaborators* → `meowrhino`, con **Write**.
- [ ] Cloudflare: *Manage account* → *Members* → nuestro correo, para ver los builds y los logs
      del Worker.

## 6. Comprobar en lasadcum.com

- [x] (2026-12-03) La portada, `/trabajos/`, un proyecto, `/calendario/`, `/about/` y lo mismo en `/es/` y `/en/`.
- [ ] `view-source:`: `canonical` y `og:url` con `lasadcum.com`, y **sin** `noindex`.
      `/robots.txt` dice `Allow`; `/sitemap.xml`, con su dominio.
- [ ] Compartir un proyecto por WhatsApp: sale su foto.
- [x] **El blog, desde su móvil**: `/admin/`, la contraseña, un post de prueba con una foto de la
      cámara → sale en `/blog/` y su foto en el about, y en `…/media/…` acaba en **`.webp`** (si
      acaba en `.jpg`, no ha cargado el códec de imgToWeb: la consola lo dice). Luego **esborrar**, y ya no sale.
- [x] En `/about/`, la firma `web: meowrhino.studio`.
- [x] (2026-11-17) **La copia del domingo** (`.github/workflows/copia.yml`): en su GitHub, *Actions* →
      «copia del blog» → *Run workflow*, una vez, y sale un commit «copia del blog: …» con
      `data/blog.json` y `assets/img/blog/`. Desde ahí corre sola cada domingo en su repo.
- [x] (2026-11-17) **En nuestra copia, la copia del domingo pasa a manual**: en `copia.yml` de
      `meowrhino/lasadcum`, quitar el `schedule:` (con su `cron`) y dejar solo
      `workflow_dispatch`. Si no, los dos repos copian lo mismo cada semana.

## 7. En su ordenador

Con ellos delante, siguiendo [GUIA.md](GUIA.md) (punto 0):

- [ ] Clonan **su** repo, en una carpeta **fuera de Google Drive** (ni iCloud ni Dropbox).
- [ ] Su nombre para git, en la terminal de VS Code **de su ordenador**: `git config --global
      user.name "…"` y `git config --global user.email "…"` (el de su cuenta de GitHub).
- [ ] Live Server: **Go Live** y ve la vista previa (si otra web ya tiene el puerto 5500, pararla).
- [ ] El cambio del `url` (paso 4), Commit → Sync, y en GitHub la bolita verde de Cloudflare.

## 8. Al acabar

- [x] (2026-12-03) El dominio, en su Cloudflare y en el Worker (paso 4). Hasta el `url` (paso 7),
      `noindex` y Google no ve nada.
- [ ] Search Console con su cuenta de Google: dar de alta `lasadcum.com` como **propiedad de
      dominio** (el TXT, en su DNS de Cloudflare) y, en *Sitemaps*, enviar
      `https://lasadcum.com/sitemap.xml`. En *Inspección de URLs*, `https://lasadcum.com/blog/` →
      *Solicitar indexación*: así entran antes los posts y sus fotos (llevan `alt` con el texto
      del post, para Google Imágenes). Que salgan al buscar «lasadcum» tarda semanas.
- [x] Fila de lasadcum en `JAMstack/inventario.md` con las dos direcciones.
- [x] Nuestra copia sigue en github.io con `noindex` y los posts de ejemplo: no compite en Google.
