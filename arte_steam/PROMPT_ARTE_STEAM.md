# Prompt para Claude (web): subir el arte nuevo de STRAY BULLET a Steamworks (diciembre 2026)

Copia todo lo que hay debajo de la línea y pégalo en Claude (con acceso al navegador).

---

Eres mi ayudante para **cambiar todas las imágenes de la tienda y de la biblioteca de Steam** de mi juego
**STRAY BULLET** (AppID **5536170**) y de su DLC **STRAY BULLET - Pack Fundador** (AppID **5614510**) en Steamworks
(partner.steamgames.com). Yo ya he iniciado sesión en el navegador.

## Por qué
El arte anterior eran ilustraciones generadas. El nuevo son **capturas reales del juego**: el campo de paintball al
atardecer, las balas del juego con sus skins (oro, plata, rojo), el humo de una granada. Solo se conserva el logo.
Steam pide que el arte de la tienda represente el juego, así que esto lo mejora.

## Reglas
- **No escribas contraseñas, códigos de Steam Guard ni datos bancarios o fiscales.** Si algo los pide, para y avísame.
- **No pulses "Publicar", "Enviar para revisión" ni "Preparar para publicar" sin preguntarme.** Sube las imágenes y
  guarda; antes de publicar, enséñame un resumen de lo que cambiaste.
- **No cambies textos, precios, fechas, etiquetas, capturas de pantalla ni los iconos del juego** (el de la comunidad y
  el del cliente se quedan como están): solo las imágenes de esta lista.
- Si Steamworks rechaza una imagen (tamaño, peso, formato), dime cuál y el mensaje exacto; no la edites tú.
- Si no puedes subir un archivo desde una URL, descárgalo y súbelo; si tampoco puedes, dime el nombre del archivo y yo
  lo elijo en el selector (los tengo en mi PC en `E:\space\CallOfBullet\bullet\arte_steam\`).

## Las imágenes (todas con el tamaño exacto que pide Steam)
Base de las URL: `https://raw.githubusercontent.com/juldiaro/bullet/main/arte_steam/`

### Juego (AppID 5536170) — Steamworks > Editar la página de la tienda > Recursos gráficos
| Recurso de Steam | Archivo |
|---|---|
| Cápsula de cabecera (Header Capsule) 920×430 | `juego/header_capsule_920x430.png` |
| Cápsula pequeña (Small Capsule) 462×174 | `juego/small_capsule_462x174.png` |
| Cápsula principal (Main Capsule) 1232×706 | `juego/main_capsule_1232x706.png` |
| Cápsula vertical (Vertical Capsule) 748×896 | `juego/vertical_capsule_748x896.png` |
| Fondo de la página (Page Background) 1438×810 | `juego/page_background_1438x810.png` |

### Juego — Recursos de la biblioteca (Library Assets)
| Recurso de Steam | Archivo |
|---|---|
| Cápsula de la biblioteca (Library Capsule) 600×900 | `juego/library_capsule_600x900.png` |
| Cabecera de la biblioteca (Library Header) 920×430 | `juego/library_header_920x430.png` |
| Héroe de la biblioteca (Library Hero) 3840×1240 | `juego/library_hero_3840x1240.png` |
| Logo de la biblioteca (Library Logo) 1280×720 | `juego/library_logo_1280x720.png` |

- El héroe **no lleva logo** a propósito (Steam pone el logo encima). Los personajes están a la derecha.
- En la herramienta de posición del logo: **abajo a la izquierda**, que no tape a los personajes, y guárdalo.
- El logo es el mismo de antes; si Steamworks dice que no hay cambios, déjalo como está.

### DLC Pack Fundador (AppID 5614510) — su página de tienda > Recursos gráficos
Hay **dos juegos de imágenes**, cada uno en **español e inglés**:

**1. Arte base (el normal, sin fechas).** Las 7 balas **sin el cono de tráfico** (el cono es de tiempo limitado), y
como texto solo el logo de STRAY BULLET y el nombre del DLC («PACK FUNDADOR» / «FOUNDER PACK»), así que la casilla de
Steam «no contiene texto adicional aparte del logo» es verdad. Sube la versión en inglés como la predeterminada y la española en el idioma **Español - España** (y también en
**Español - Latinoamérica**).

| Recurso de Steam | Inglés (predeterminado) | Español |
|---|---|---|
| Cápsula de cabecera 920×430 | `dlc_pack_fundador/ingles/header_capsule_920x430.png` | `dlc_pack_fundador/espanol/header_capsule_920x430.png` |
| Cápsula pequeña 462×174 | `dlc_pack_fundador/ingles/small_capsule_462x174.png` | `dlc_pack_fundador/espanol/small_capsule_462x174.png` |
| Cápsula principal 1232×706 | `dlc_pack_fundador/ingles/main_capsule_1232x706.png` | `dlc_pack_fundador/espanol/main_capsule_1232x706.png` |
| Cápsula vertical 748×896 | `dlc_pack_fundador/ingles/vertical_capsule_748x896.png` | `dlc_pack_fundador/espanol/vertical_capsule_748x896.png` |

**2. Arte promocional (Artwork Override con fechas).** La bala del centro **lleva el cono de tráfico** y salen los
regalos de tiempo limitado: recuadro «x10» (10 cajas de suministros) y el cono con «EDICIÓN LIMITADA» /
«LIMITED EDITION». Ese texto es
promocional, así que **no va en el arte base**: va en un **Artwork Override** del DLC (Steamworks > página de tienda
del DLC > Recursos gráficos > sustitución del arte / «Artwork Override»), con fecha de inicio la de hoy (o la de
publicación) y **fecha de fin el 31 de enero de 2028, 23:59 (hora del Pacífico)**, cuando se acaba el cono. Al terminar
el override, Steam vuelve solo al arte base. En el formulario del override marca que es contenido promocional.

| Recurso de Steam | Inglés (predeterminado) | Español |
|---|---|---|
| Cápsula de cabecera 920×430 | `dlc_pack_fundador_promo/ingles/header_capsule_920x430.png` | `dlc_pack_fundador_promo/espanol/header_capsule_920x430.png` |
| Cápsula pequeña 462×174 | `dlc_pack_fundador_promo/ingles/small_capsule_462x174.png` | `dlc_pack_fundador_promo/espanol/small_capsule_462x174.png` |
| Cápsula principal 1232×706 | `dlc_pack_fundador_promo/ingles/main_capsule_1232x706.png` | `dlc_pack_fundador_promo/espanol/main_capsule_1232x706.png` |
| Cápsula vertical 748×896 | `dlc_pack_fundador_promo/ingles/vertical_capsule_748x896.png` | `dlc_pack_fundador_promo/espanol/vertical_capsule_748x896.png` |

- La cápsula pequeña no lleva los recuadros (no caben), pero en la promo sí sale el cono.
- Si Steamworks no deja poner fechas a un override, o pide otra cosa que no esté aquí, **para y dime qué muestra**; no
  subas el arte con «x10» / «EDICIÓN LIMITADA» como arte base.

Salen las 7 balas del pack (HUNTER, MAGNUM, FULL METAL, YUNQUE, PLOMO, BONEBREAKER y PACIFISTA) con sus colores
originales; en la promo, la del centro con el cono de tráfico. Si Steam pide para el DLC algún otro recurso que no tenga,
dímelo y lo genero.

## Inventario de Steam (solo si te lo confirmo)
Para que el DLC dé las 10 cajas y el cono, Steam necesita las definiciones de objetos nuevas:
`https://raw.githubusercontent.com/juldiaro/bullet/main/itemdefs.json` (añade el objeto 1008 «Cono de tráfico», no
intercambiable pero vendible en el Mercado, y las promociones 108 y 109 para quien tiene el DLC 5614510).
Steamworks > (juego 5536170) > Servicios comunitarios > Inventario de Steam > Definiciones de objetos: **pregúntame
antes de subirlo**; tras subirlo, dime si Steam muestra algún error.

## Al terminar
1. Abre la vista previa de la tienda del juego y la del DLC y comprueba que se ven las imágenes nuevas.
2. Hazme una lista: qué recurso subiste, si Steam lo aceptó y si falta algo.
3. Pregúntame antes de "Publicar" / "Preparar para publicar" (los recursos gráficos necesitan publicarse y pasar la
   revisión de Steam para verse en la tienda).
