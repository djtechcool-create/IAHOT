# 5. Comparar modelos

Usa **la misma foto y el mismo prompt** en todos los modelos para que la comparación sea justa.

## Foto y prompt de prueba
- **Foto usada:** ______________________
- **Prompt:** `the person smiles and slowly turns their head to the camera, natural movement, cinematic lighting`

## Tabla de resultados
Puntúa del 1 al 5 (5 es lo mejor).

| Modelo | App | Resolución | Duración | Tiempo que tardó | Calidad | Movimiento natural | Parecido a la persona | ¿Errores? | Notas |
|---|---|---|---|---|---|---|---|---|---|
| Wan 1.3B | Wan2GP | 480p | | | | | | | |
| LTX Video | Wan2GP | 480p | | | | | | | |
| Wan 14B I2V | Wan2GP | 480p | | | | | | | |
| Hunyuan I2V | Wan2GP | 480p | | | | | | | |
| FramePack | FramePack | 480p | | | | | | | |

## Qué fijarse
- **Calidad**: nitidez, sin manchas ni "derretimientos".
- **Movimiento natural**: no parece robot ni gelatina.
- **Parecido**: la cara sigue siendo la misma persona de principio a fin.
- **Errores típicos**: manos raras, ojos que bailan, fondo que se deforma.

## Prompts y seeds que funcionaron
| Modelo | Prompt | Seed | Resultado |
|---|---|---|---|
| | | | |
| | | | |

## 🏆 Mi ganador
- **Para calidad:** ______________
- **Para rapidez / probar ideas:** ______________
- **Para clips largos:** ______________

## Flujo final para mis videos (cuando tenga ganador)
1. Elegir la foto (o generar una con un LoRA, ver el paso 6).
2. Animar con el modelo ganador.
3. *(Opcional)* Mejorar la resolución con **Upscayl** o Real-ESRGAN (también en Pinokio).
4. *(Opcional)* Suavizar el movimiento con interpolación **RIFE** (de 16 a 24/30 fps).
5. Editar, unir clips y añadir música y voz en **CapCut** o **DaVinci Resolve**.
