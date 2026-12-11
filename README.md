# Faderarte

Taller de dibujo en el navegador. Interfaz en **español** y **ruso** (botones ES / RU). Se puede instalar como app en el móvil.

Abrilo en https://luisfader.github.io/faderarte/

## Instalar en el móvil
- **Android (Chrome)**: abrí la página y tocá «Instalar app» (o menú ⋮ → «Instalar aplicación» / «Agregar a la pantalla principal»).
- **iPhone / iPad (Safari)**: botón Compartir → «Agregar a pantalla de inicio».
- Una vez instalada se abre a pantalla completa, con su propio ícono, y funciona sin conexión.

# Lienzo

## Herramientas
- **Lápiz** (B): grafito 2H, H, HB, 2B, 4B, 6B, 8B, lápiz de color y carbonilla, con textura de papel.
- **Lapicera** (P): trazo limpio y parejo.
- **Tinta china** (T): pincel de tinta, con autotrazado automático.
- **Óleo** (O): pintura espesa con cerdas; «Mezcla» arrastra y mezcla la pintura que ya hay en la capa.
- **Acuarela** (A): transparente, con borde más oscuro y granulado; las pinceladas se superponen. «Agua» la hace más difusa.
- **Goma** (E): borde duro o suave.
- **Selección rectangular** (M): mover, copiar, cortar, pegar y borrar. Mientras haya selección, solo se dibuja adentro.
- **Máscara** (Q): lo que pintes en rojo queda protegido.
- **Cuentagotas** (I) y **Mano** (H).

## Lienzo
- Zoom con la rueda o pellizcando; **giro con dos dedos**, como en Sketchbook (se endereza solo cerca de 0°, 90°, 180°…).
- Botones ⟲ ⟳ y teclas `,` `.` para girar; `0°` o `/` para enderezar.

## Autotrazado
Cambia el grosor a lo largo del trazo: automático (según la velocidad), de fino a grueso, de grueso a fino, fino-grueso-fino, o solo el medio grueso.

## Archivos
- Formato propio `.faderarte` (capas, máscara y papel).
- **Guardar** escribe sobre el mismo archivo que abriste (Chrome o Edge en la computadora). **Guardar como** crea otro.
- **Exportar PNG** guarda una imagen. Autoguardado interno cada 30 s.

# Faderarte escultor

Programa para esculpir en 3D, en la carpeta `escultor/`. Es una app aparte y también se instala en el móvil.

Abrilo en https://luisfader.github.io/faderarte/escultor/

## Pinceles
- **Dibujar** (D): levanta el barro.
- **Arcilla** (C): agrega capas planas, como poner barro con la espátula.
- **Inflar** (I): hincha la zona.
- **Alisar** (S, o mantener Mayús con cualquier pincel).
- **Aplanar** (F).
- **Pellizcar** (P): junta el barro, para filos y aristas.
- **Surco** (K): marca una línea hundida (arrugas, labios, pliegues).
- **Mover** (G): arrastra una zona entera.
- Botón **+ / −** (o Alt): hunde en vez de levantar.

## Cómo se usa
- Un dedo sobre la figura: esculpir. Fuera de la figura: girar. Dos dedos: mover y acercar.
- Con lápiz óptico, el lápiz esculpe (con presión) y el dedo solo gira.
- Con mouse: botón derecho gira, botón del medio mueve, rueda acerca.
- **Simetría** (X): lo que hacés de un lado se repite del otro.
- **Subdividir**: cuadruplica los triángulos para tener más detalle.
- **Nuevo**: esfera, cubo o toro, con detalle bajo, medio o alto.
- Materiales: arcilla, yeso, piedra, bronce y jade. **Malla** y **Facetas** cambian cómo se ve.

## Archivos
- Formato propio `.faderescultor`. También abre `.obj` y `.stl`.
- **Exportar**: OBJ, STL (para imprimir en 3D) o PNG. Autoguardado interno cada 15 s.
- Usa [three.js](https://threejs.org) (licencia MIT), incluido en `escultor/three.min.js`.

# Faderarte urbano

Juego para construir ciudades, en la carpeta `urbano/`. App aparte, también se instala en el móvil.

Abrilo en https://luisfader.github.io/faderarte/urbano/

## Cómo se usa
- Elegí algo en la barra de abajo y tocá el pasto. Arrastrá el dedo para hacer calles largas o plantar muchos árboles.
- **Calle**, **Casa**, **Edificio**, **Rascacielos**, **Tienda**, **Árboles**, **Plaza** y **Agua**. Las calles se unen solas (esquinas, cruces con senda peatonal) y las casas miran a la calle.
- Tocá un edificio otra vez con la misma herramienta para cambiarle el color y la altura.
- **Borrar** quita lo que toques. **Mover** desplaza la ciudad con un dedo.
- Dos dedos: mover, girar y acercar. Botones ⟲ ⟳ + − a la derecha. Con mouse: botón derecho gira, rueda acerca.
- Por las calles andan autos. **Día / Noche**: de noche se prenden las ventanas.
- Contador de habitantes arriba a la izquierda.

## Archivos
- Se guarda solo en el navegador. **Guardar** / **Abrir** usan archivos `.faderurbano`. **Foto** guarda una imagen PNG.
- Usa [three.js](https://threejs.org) (licencia MIT), incluido en `urbano/three.min.js`.

# Faderarte dibujo

Página de dibujo sencilla, en la carpeta `dibujo/`. App aparte, también se instala en el móvil, con su propio ícono: el Zorrito sobre la loma de Verdegrado, bajo el cielo noche.

Abrilo en https://luisfader.github.io/faderarte/dibujo/

## Herramientas
- **Lápiz** (P), **Pincel** (B, con presión si usás lápiz óptico), **Rotulador** (M, translúcido), **Aerógrafo** (A) y **Borrador** (E).
- **Línea** (L), **Rectángulo** (R) y **Elipse** (O), con borde o rellenas. Con Mayús salen cuadrados y círculos perfectos.
- **Cubo de relleno** (F), **Cuentagotas** (I) y **Mano** (H) para mover el lienzo.
- Grosor (teclas `[` `]`) y opacidad.
- **Ocultar** (o la tecla Tab) esconde las herramientas y la paleta para dibujar con todo el lienzo; el botón «Herramientas» las vuelve a mostrar.

## Zoom
- Dos dedos: acercar, alejar y mover. Con mouse: la rueda acerca y aleja; barra espaciadora o botón del medio para mover.
- Botones − / + abajo a la derecha; tocá el porcentaje (o la tecla `0`) para ajustar el lienzo a la pantalla.

## Colores
- **Mis novelas**: Verdegrado (claro y hondo), Natalia Verdegrado, Cielo noche, Cielo noche estrellado, Luna de cielo noche, Zorrito (pecho y hocico) y Sinea de noche (y su brillo).
- Además: Esenciales, Pastel, Tierras, Vivos, Piel y Mar y cielo, en tarjetas como una guía de color de imprenta. Nombres y códigos propios (FA 001…), no oficiales.
- Selector para cualquier color y fila de colores recientes.

## Archivos
- Deshacer / Rehacer (Ctrl+Z / Ctrl+Y), 30 pasos. Se guarda solo en el navegador.
- **Guardar** muestra la imagen y permite descargarla como PNG.
