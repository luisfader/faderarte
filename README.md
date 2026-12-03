# Faderarte

Taller de dibujo en el navegador. Interfaz en **español** y **ruso** (botones ES / RU). Sin nada que instalar.

- `index.html`: página principal, con dos entradas.
- `lienzo.html`: el **Lienzo**, programa para dibujar al estilo sketchbook.
- `modelos.html`: **Modelos 3D** (tetera, manzana, cabeza y matrioshka) para girar, iluminar y copiar en el papel.

## Modelos 3D
- Arrastrá para girar el modelo; rueda o pellizco para el zoom.
- «Mover luz»: arrastrá para cambiar la dirección de la luz. También hay controles de dirección, altura, intensidad y luz de relleno, y luces predefinidas (clásica 3/4, lateral, frontal, cenital, contraluz, desde abajo).
- Vista realista o **Valores (3 tonos)**: luz, media tinta y sombra, para estudiar el claroscuro.
- Material en color o yeso blanco, sombra proyectada, suelo y giro automático.
- Se puede abrir un modelo directo: `modelos.html#teapot`, `#apple`, `#head` o `#matrioshka`.
- **Matrioshka** pintada en estilo Jojloma (Хохлома): fondo negro laqueado, ramas doradas, bayas y frutillas rojas, y la cara en un marco rojo con puntos dorados.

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
