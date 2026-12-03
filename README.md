# STRAY BULLET - Inventario de Steam

Iconos y definiciones de los objetos del Inventario de Steam del juego (AppID 5536170).

- `icons/`: un PNG de 512 x 512 por objeto (fondo transparente). Steam los lee de este repositorio, que tiene que ser PÚBLICO: `https://raw.githubusercontent.com/juldiaro/bullet/main/icons/<archivo>.png`.
- `itemdefs.json`: 73 objetos (sombreros, gafas y colores), la caja (100: se gana jugando), su contenido (101), el regalo por tiempo de juego (102), la recompensa por retos (107: como mucho 5 cajas al día) y las recetas de mejorar (120-123: 10 de una rareza por 1 de la siguiente). Nada se vende. Se sube en Steamworks > Inventario de Steam > Definiciones de objetos.
- `probabilidades.txt`: lo que puede salir en la caja.

Lo genera el editor de Unity: menú *Bullet/6. Inventario de Steam (iconos y JSON)*.
