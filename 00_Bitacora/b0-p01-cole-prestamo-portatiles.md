

- **Alumno:** Lautaro Martín Casquet
- **Bloque:** B0 — Prerrequisitos
- **Fase / ejercicio:** Fase 0.8 · Práctica 01 · Cole: préstamo de portátiles
- **Fecha de inicio:** 19/10/2026
- **Fecha de entrega:** 13/12/2026 (recuperación)

---

## 🎯 Qué se pedía

Crear desde cero una bóveda de Obsidian (`Boveda_HTML_Centro`) con un proyecto HTML de préstamo de portátiles y su propio repositorio Git en `01_Proyecto`, conectado por SSH a un repositorio vacío de GitHub. Había que guardar tres versiones de la web (página inicial, equipo 01 en mantenimiento y ampliación con normas, contacto e imagen), dejar los vídeos fuera con `.gitignore`, visitar el primer commit y volver a `main`, y grabarlo todo en vídeo.

## ⌨️ Comandos y pasos importantes

- `git --version` — ver que Git está instalado.
- `git config --global user.name` / `user.email` — comprobar que la identidad de los commits es la mía.
- `ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub` — comprobar que existen las dos claves sin enseñarlas.
- `ssh -T git@github.com` — comprobar que GitHub me reconoce por SSH.
- `pwd` — comprobar que estoy en `01_Proyecto` antes de hacer `git init`.
- `git init` y `git branch -M main` — crear el repositorio y llamar `main` a la rama.
- `git remote add origin git@github.com:Lauta-Martin-SMR/sor-web-prestamo-portatiles-cole.git` y `git remote -v` — conectar y comprobar el remoto.
- `git status` / `git status --short --untracked-files=all` — ver qué está sin seguimiento, modificado o preparado.
- `git diff -- web/index.html` — ver el cambio de la portada antes de prepararlo.
- `git add <ruta>` — preparar un archivo concreto para el siguiente commit.
- `git diff --cached --stat` — resumen de lo que ya está preparado.
- `git check-ignore -v web/videos/revision-01.mp4 web/videos/revision-02.mp4` — ver qué regla ignora cada vídeo.
- `git commit -m "..."` — guardar una versión en local.
- `git push -u origin main` / `git push` — subir los commits a GitHub.
- `git log --oneline` — ver el historial con el código corto de cada commit.
- `git switch --detach <código>` y `git switch main` — visitar el primer commit y volver.

## 🛠️ Qué he hecho

**En clase (vídeo, 19/10/2026):**

1. Empecé a grabar con OBS enseñando la tarea de Teams y mi perfil. En Git Bash comprobé la versión de Git, mi nombre y correo, las dos claves y el saludo de `ssh -T` con mi usuario `Lauta-Martin-SMR`.
2. En Obsidian creé la bóveda `Boveda_HTML_Centro` en Documentos (fuera de OneDrive) y las carpetas `00_Grabaciones`, `01_Proyecto` (en el vídeo se ve como `01_Proyectos`), `00_Bitacora` y `web`.
3. Creé la nota de la bitácora y el `.gitignore` con el Bloc de notas, y la portada `index.html` con el editor. La abrí en el navegador y salía «Equipo 01: disponible.».
4. Abrí Git Bash en la carpeta del proyecto, comprobé con `pwd` la ruta e hice `git init`, `git branch -M main` y `git status`.
5. Creé el repositorio vacío en GitHub (sin README, sin .gitignore y sin licencia) y añadí `origin` por SSH.
6. Preparé los archivos, hice el primer commit y el primer `git push -u origin main`, y lo comprobé en GitHub.
7. Cambié el equipo 01 a «reservado para mantenimiento», hice las páginas de normas y contacto, metí la imagen y los enlaces, y lo probé en el navegador.
8. Guardé la ampliación con un commit y la subí.

**Repositorio que entregué (22/10/2026):** en `sor-web-prestamo-portatiles-cole` solo quedaron dos commits: «Crear pagina inicial de prestamos» y «Reservar equipo 01 para mantenimiento».

**Recuperación (diciembre de 2026):** cloné `sor-web-prestamo-portatiles-cole` en `Boveda_HTML_Centro/01_Proyecto` y corregí lo que faltaba:

1. Arreglé el `.gitignore` poniendo el asterisco (`*.mp4`, `*.mkv`, `*.mov`) y renombré la portada a `web/index.html`, en un commit de corrección.
2. Hice la ampliación igual que dice la guía: carpetas `imagenes/` y `videos/`, `portatil.png`, dos clips `revision-01.mp4` y `revision-02.mp4`, `normas.html`, `contacto.html` y los enlaces e imagen en la portada. Comprobé con `git check-ignore -v` que los dos clips quedan ignorados por `*.mp4`, preparé los cuatro archivos uno a uno, revisé con `git diff --cached --stat` y lo guardé con el commit «Anadir normas contacto e imagen de prestamos».
3. Visité el primer commit con `git switch --detach`, vi que la portada volvía a poner «disponible» sin imagen ni enlaces, y volví a `main` sin perder nada.
4. Subí esta bitácora en un último commit documental.

## 🚩 Qué me ha fallado y cómo lo he resuelto

- Al principio el `.gitignore` y la bitácora se guardaron con `.txt` al final. `git status --short --untracked-files=all` mostraba `?? .gitignore.txt` y `?? 00_Bitacora/b0-p01-cole-prestamo-portatiles.md.txt`. Les quité la extensión `.txt` y volví a comprobar el estado.
- En el primer `git add` salió: `warning: in the working copy of '00_Bitacora/b0-p01-cole-prestamo-portatiles.md', LF will be replaced by CRLF the next time Git touches it`. Es solo un aviso de los saltos de línea de Windows; no impide el commit.
- Al hacer el commit del cambio de estado salió `nothing to commit, working tree clean` y el `git push` dio `Everything up-to-date`, porque la portada ya iba guardada así y no había nada nuevo que preparar.
- Al final, `git commit -m "Completar bitácora de la práctica"` volvió a dar `nothing to commit, working tree clean`: la bitácora no tenía cambios nuevos.
- En el vídeo trabajé con un repositorio llamado `cole-prestamo-portatiles`, y luego entregué `sor-web-prestamo-portatiles-cole`, que se quedó con solo dos commits, sin la ampliación ni el cierre, y sin la bitácora.
- En el `.gitignore` entregado escribí `.mp4`, `.mkv` y `.mov` sin asterisco. Así solo ignora archivos que se llamen exactamente «.mp4», no los clips. Lo corregí a `*.mp4`, `*.mkv` y `*.mov`.
- La portada quedó guardada como `web/Index.html.md`, así que el navegador no la abría como HTML. La renombré a `web/index.html`.
- Las marcas de tiempo del vídeo no correspondían a sus etapas. Las he vuelto a poner mirando el vídeo. La visita al primer commit y la vuelta a `main` no se ven en la grabación, así que esa marca no la he puesto.

## 🤔 Respuestas a las preguntas

1. **¿Por qué `git init` en `01_Proyecto` y no en la raíz de la bóveda?** Porque solo quiero versionar el proyecto (web, bitácora y `.gitignore`). En la raíz están `.obsidian` y `00_Grabaciones` con el vídeo, que no tienen que ir a Git ni a GitHub.
2. **¿Qué mostró `git status` antes de `add`, después de `add` y después de `commit`?** Antes, `No commits yet` y en rojo como _Untracked files_ `.gitignore`, `00_Bitacora/` y `web/`. Después de `git add`, los mismos archivos en verde como _Changes to be committed_ (`new file`). Después del commit, `nothing to commit, working tree clean`.
3. **¿Por qué un repositorio de GitHub propio y `git remote add origin`?** Para tener una copia del historial en internet que el profesor puede ver. `git remote add origin` guarda la dirección SSH de ese repositorio para que `git push` sepa a dónde subir, sin escribirla cada vez.
4. **¿Por qué las páginas nuevas salen en `git status` pero no en `git diff -- web/index.html`?** Porque ese diff solo compara la portada con su versión anterior. Las páginas nuevas no están en seguimiento, Git todavía no tiene una versión suya para comparar, y además no son `index.html`.
5. **¿Cómo he comprobado que los vídeos existen pero no se suben?** Los vi en la carpeta `web/videos` con el explorador, y `git check-ignore -v` dijo que la regla `*.mp4` del `.gitignore` ignora los dos. Tampoco aparecen en `git status` ni en GitHub.
6. **¿Qué muestra `git diff --cached --stat` después de preparar los cuatro archivos?** Un resumen de lo preparado: `web/contacto.html`, `web/imagenes/portatil.png`, `web/index.html` y `web/normas.html`, con las líneas añadidas en cada uno (la imagen como archivo binario) y el total de cuatro archivos cambiados. Ningún vídeo.
7. **¿Qué cambia al visitar el primer commit y qué recupero al volver a `main`?** En el primer commit Git está en _HEAD detached_: la portada vuelve a poner «Equipo 01: disponible.» sin imagen ni enlaces, y normas, contacto e imagen desaparecen. Al volver a `main` recupero la última versión con mantenimiento, imagen y enlaces, y `git log` sigue mostrando todos los commits.
8. **¿Por qué esta web necesita historial y qué aportaría GitHub con otro técnico?** Porque la web cambia con cada petición de la empresa y hay que saber qué se entregó, cuándo y por qué, y poder volver a una versión que funcionaba si algo sale mal. Con GitHub otro técnico podría descargar el proyecto, ver mis cambios y subir los suyos al mismo repositorio.
9. **Si mañana corrijo una errata en `normas.html`, ¿qué pasos repito y cuáles no?** Repito: editar, `git status`, `git diff -- web/normas.html`, `git add web/normas.html`, `git commit -m "..."` y `git push`. No repito `git init`, `git branch -M main`, `git remote add origin` ni el `git push -u`, porque ya están hechos.

## 🔗 Enlaces

- **Repositorio:** https://github.com/Lauta-Martin-SMR/sor-web-prestamo-portatiles-cole
- **Vídeo de esta práctica:** https://youtu.be/vPk6A3FX2Mg
- **Playlist:** https://www.youtube.com/playlist?list=PLNdzcgU_rSgQ

## 💭 Dudas / a repasar

- Por qué un patrón sin `*` en el `.gitignore` no ignora los clips: tengo que repasar cómo funcionan los patrones.
- Que «estado limpio» no significa que se haya hecho `push`: hay que mirar también GitHub.
- Usar `git add` archivo por archivo en vez de `git add web/` para controlar exactamente lo que entra en cada commit.