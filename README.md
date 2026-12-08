# What's on an Army's Phone? 📱💜

Celular interactivo hecho solo con **HTML y CSS** para AO3: se desbloquea con un código y adentro tiene WhatsApp, X, Galería, Notas, Calendario, Música y más.

- 📖 **Leelo en AO3:** https://archiveofourown.org/works/96200871
- 🖼 **Las imágenes están en otro repositorio de mi cuenta:** [Army-phone-pictures](https://github.com/nicolaisromanovz-maker/Army-phone-pictures)

---

## Qué hay acá

| Archivo | Para qué sirve |
|---|---|
| `army-phone-fic.html` | El HTML del capítulo, tal cual está en AO3 |
| `army-phone-fic.css` | El Work Skin, es decir, el diseño del celular |
| `plantilla/plantilla-celular.html` | Un celular chiquito para armar el tuyo: pantalla bloqueada, WhatsApp, Galería y Notas |
| `plantilla/cambiar-codigo.html` | Una página para ponerle tu propio código al celular |

---

## Cómo armar tu propio celular

### 1. Cargá el diseño (Work Skin) en AO3
1. En AO3 andá a **Dashboard → Skins → My Work Skins → Create Work Skin**.
2. Ponele un título, por ejemplo `Celular`.
3. En **CSS** pegá todo el contenido de `army-phone-fic.css`.
4. Tocá **Submit**.

### 2. Subí tus imágenes
1. Creá un repositorio **público** en GitHub, por ejemplo `mis-imagenes`.
2. Entrá a **Add file → Upload files**, arrastrá tus fotos y tocá **Commit changes**.
3. El link de cada foto queda así:
   ```
   https://cdn.jsdelivr.net/gh/TU-USUARIO/mis-imagenes@main/foto1.jpg
   ```
   Cambiá `TU-USUARIO`, `mis-imagenes` y `foto1.jpg` por los tuyos. Respetá las mayúsculas.

> Cualquier otra página de imágenes sirve, siempre que el link sea **directo**, es decir, que termine en `.jpg`, `.png` o `.jpeg`.

### 3. Escribí tu historia en la plantilla
Abrí `plantilla/plantilla-celular.html` con el Bloc de notas y cambiá los textos por los tuyos.

**Notificaciones de la pantalla bloqueada**
```html
<div class="notif"><span class="notif-app">WhatsApp · 21:40</span><span class="notif-tit">Amiga</span>contame YA 😭</div>
```

**Mensajes de un chat**: `msg otro` es lo que te escriben (a la izquierda) y `msg yo` es lo que escribís vos (a la derecha).
```html
<div class="msg otro"><div class="burbuja"><span>¿y? ¿cómo te fue?</span><span class="msg-hora">21:38</span></div></div>
<div class="msg yo"><div class="burbuja"><span>TE TENGO QUE CONTAR TODO</span><span class="msg-hora">21:39</span></div></div>
```

**Otro chat**: copiá un bloque completo, desde `<details class="chat">` hasta su `</details>`, pegalo abajo y cambiale el nombre y los mensajes.

**Foto con imagen en la Galería**: reemplazá un bloque `<details class="foto">…</details>` por este. Va el mismo link en los dos lugares.
```html
<details class="foto"><summary><span class="mini"><img src="LINK" alt="" /></span><span class="cerrar">✕ Cerrar</span></summary><div class="foto-grande foto-real"><img src="LINK" alt="" /><div class="foto-texto">Texto de la foto</div></div></details>
```

**Avatar con foto en un chat**: cambiá `<span class="av">🌷</span>` por
```html
<span class="av av-foto"><img src="LINK" alt="" /></span>
```
El avatar aparece dos veces en cada chat (en la lista y arriba de la conversación). Cambialo en los dos lugares.

**Fondo de pantalla**
- Pantalla bloqueada: pegá `<img class="fondo" src="LINK" alt="" />` justo después de **cada** `<div class="bloqueo">`. Son dos.
- Pantalla de inicio: pegá `<img class="fondo" src="LINK" alt="" />` justo después de `<div class="inicio">`.
- Usá imágenes verticales, con la forma de una captura de pantalla del celular, para que no se deformen.

**Nota**: copiá un bloque `<details class="despl">…</details>` y cambiá el título y el texto.

### 4. Ponele tu código
1. Abrí `plantilla/cambiar-codigo.html` con doble clic. Se abre en el navegador.
2. Pegá todo tu HTML, escribí el código nuevo (de 4 a 8 números) y, si querés, una pista.
3. Tocá **Generar** y después **Copiar resultado**.

La plantilla viene con el código **1234**.

### 5. Publicalo en AO3
1. Entrá a **Post → New Work**.
2. En **Select Work Skin** elegí el skin que creaste en el paso 1.
3. En el texto del capítulo tocá **HTML** y pegá todo tu HTML.
4. Tocá **Preview**. Si todo se ve bien, tocá **Post**.

---

## Para tener en cuenta
- AO3 **borra** el JavaScript y los `style="…"` escritos dentro del HTML. Todo el diseño tiene que estar en el Work Skin.
- Todo lo que se toca en el celular funciona con `<details>` y `<summary>`: al tocar, se abre; al tocar de nuevo, se cierra.
- Los colores de los íconos de las apps son clases que ya están en el CSS. Cambiá `bg-25d366` por otra de estas:
  `bg-25d366` verde · `bg-ea4335` rojo · `bg-000000` negro · `bg-ffffff` blanco · `bg-f5c242` amarillo · `bg-1a73e8` azul · `bg-fb7701` naranja · `bg-fc3c5f` rosa · `bg-ff0033` rojo YouTube · `bg-3d2a6b` violeta oscuro · `bg-8e5bd9` violeta · `bg-00b1ea` celeste
- Si una imagen no se ve, abrí el link en el navegador. Si ahí tampoco aparece, revisá que el repositorio sea público y que el nombre del archivo esté escrito exactamente igual.
