# Guía para Mostrar Imágenes en la SSD1306

Sigue estos pasos cada vez que quieras mostrar un bitmap personalizado en la pantalla OLED.

## 1. Elige y copia tu imagen
- Parte de un ícono PNG, JPG o WebP con buen contraste (puede ser a color).
- Copia el archivo dentro de `Assets/`, junto a `img_to_bmp.py`, y renómbralo para que coincida con el valor de `INPUT_IMAGE` (por defecto `img.webp`).
- Opcional: edita `INPUT_IMAGE` dentro de `img_to_bmp.py` si prefieres conservar el nombre original.

## 2. Conviértela a un encabezado bitmap
```bash
cd Assets
python3 img_to_bmp.py
```
El script redimensiona la imagen a 128×64, la convierte a escala de grises de 1 bit y genera `<input>_bitmap.h` (por ejemplo `img_bitmap.h`). Si quieres un bitmap más pequeño para colocarlo en solo una parte de la pantalla, cambia `WIDTH` y `HEIGHT` antes de convertir (recuerda usar los mismos valores al llamar `ssd1306_DrawBitmap`). Si quieres el negativo, cambia `PIXEL_ON_VALUE` a `0` antes de ejecutar el script.

## 3. Expón la carpeta Assets al build (solo una vez)
`Assets/` ya aparece en `target_include_directories` del `CMakeLists.txt` raíz. Si alguna vez mueves los encabezados a otra carpeta, agrega esa ruta en la misma lista para que el compilador encuentre el bitmap generado.

## 4. Incluye el encabezado generado
En cualquier archivo fuente (normalmente `Core/Src/main.c`) agrega:
```c
#include "img_bitmap.h"  // o el nombre que haya generado el script
```

## 5. Dibuja el bitmap en la OLED
Después de `ssd1306_Init()` y antes de `ssd1306_UpdateScreen()` llama:
```c
ssd1306_DrawBitmap(0, 0, logo_bitmap, LOGO_WIDTH, LOGO_HEIGHT, White);
ssd1306_UpdateScreen();
```
Ajusta las coordenadas `(x, y)` o el color según lo necesites. El encabezado generado siempre define `logo_bitmap`, `LOGO_WIDTH` y `LOGO_HEIGHT`.

## 6. Compila, programa y verifica
Compila (`cmake --build build` o tu método preferido), programa el firmware y confirma que la imagen aparece. Si se ve invertida o con ruido, vuelve a ejecutar el script con otro `PIXEL_ON_VALUE` o verifica que `ssd1306_DrawBitmap` se llame después de limpiar/llenar la pantalla.
