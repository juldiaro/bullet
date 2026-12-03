# Prompt para Claude (web): subir el arte nuevo de STRAY BULLET a Steamworks (diciembre 2026)

Copia todo lo que hay debajo de la línea y pégalo en Claude (con acceso al navegador).

---

Eres mi ayudante para **cambiar todas las imágenes de la tienda y de la biblioteca de Steam** de mi juego
**STRAY BULLET** (AppID **5536170**) y de su DLC **STRAY BULLET - Pack Fundador** (AppID **5614510**) en Steamworks
(partner.steamgames.com). Yo ya he iniciado sesión en el navegador.

## Por qué
El arte anterior eran ilustraciones generadas. El nuevo son **capturas reales del juego**: el campo de paintball al
atardecer, las balas del juego con sus skins (oro, plata, rojo), la explosión del Kamikaze. Solo se conserva el logo.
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
| Recurso de Steam | Archivo |
|---|---|
| Cápsula de cabecera 920×430 | `dlc_pack_fundador/header_capsule_920x430.png` |
| Cápsula pequeña 462×174 | `dlc_pack_fundador/small_capsule_462x174.png` |
| Cápsula principal 1232×706 | `dlc_pack_fundador/main_capsule_1232x706.png` |
| Cápsula vertical 748×896 | `dlc_pack_fundador/vertical_capsule_748x896.png` |

Salen las 7 balas del pack (HUNTER, MAGNUM, FULL METAL, YUNQUE, PLOMO, BONEBREAKER y PACIFISTA) con colores
metalizados, el texto «PACK FUNDADOR» y lo que regala ahora el pack: **10 cajas de suministros** (recuadro «x10») y el
sombrero **Cono de tráfico** (edición limitada, hasta el 31 de enero de 2027). Si Steam pide para el DLC algún otro
recurso de esta lista que no tenga, dímelo y lo genero.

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
