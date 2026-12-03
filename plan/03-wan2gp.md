# 3. Wan2GP: varios modelos de video en una sola interfaz

Wan2GP (*"Wan for GPU Poor"*) está optimizado para tarjetas con poca VRAM como la 3070.
Tiene un **menú para elegir el modelo**, y cada modelo se descarga solo la primera vez que lo usas.

## 3.1 Instalar
1. Pinokio → **Discover** → busca **Wan2GP** (o "Wan 2GP").
2. **Install** → espera. La primera vez tarda (de 10 a 30 min o más, según tu internet).
3. Cuando termine → **Start** → se abre la interfaz en el navegador.

## 3.2 Configurar para mi PC (8 GB VRAM + 32 GB RAM)
En la configuración (**Settings** / **Configuration**) busca **Profile** (perfil de memoria):
- Empieza con el **perfil 4 (Low RAM / Low VRAM)**, el más seguro.
- Si va bien y quieres más velocidad, prueba otros perfiles. Si se cierra o da error, vuelve al 4.
- Si hay opción de **cuantización** (int8 / fp8 / GGUF), déjala activada.

## 3.3 Orden recomendado para probar modelos
Empieza por el más ligero y ve subiendo:

| Orden | Modelo | Para qué | Espacio |
|---|---|---|---|
| 1° | **Wan 1.3B (texto a video)** | Comprobar que todo funciona | 8 a 12 GB |
| 2° | **LTX Video** | Pruebas rápidas de imagen a video | 10 a 15 GB |
| 3° | **Wan 14B Image-to-Video** (versión cuantizada) | ⭐ El de mejor calidad con fotos reales | 15 a 25 GB |
| 4° | **Hunyuan Video I2V** | Comparar calidad y movimiento | 15 a 25 GB |

> Los nombres exactos pueden cambiar con las actualizaciones. Busca en el menú los que digan **I2V** o **Image to Video**.

## 3.4 Mi primer video (imagen a video)
1. Elige el modelo **Image to Video** en el menú.
2. Sube una foto:
   - Buena luz, nítida, sujeto centrado.
   - Mejor de medio cuerpo o primer plano que una foto de grupo.
3. **Prompt** (describe el **movimiento**, no la foto). Ejemplos:
   - `the person smiles and slowly turns their head to the camera, hair moving gently in the wind, cinematic lighting`
   - `slow camera push in, the woman blinks and looks to the side, natural movement`
   - `the man walks forward, background slightly blurred, handheld camera`
4. Ajustes iniciales:
   - Resolución: **480p** (por ejemplo 832×480 o 480×832 si la foto es vertical)
   - Frames o duración: **la más corta** (unos 2 a 3 segundos)
   - Pasos (*steps*): el valor por defecto
5. **Generate** y espera. Anota el tiempo que tardó.
6. Los videos quedan en la carpeta de salida (*outputs*) dentro de la app en Pinokio.

## 3.5 Consejos de prompts
- Escribe en **inglés**: funciona mejor.
- Describe **una sola acción** clara por clip.
- Añade movimiento de cámara si quieres: `slow zoom in`, `pan left`, `static camera`.
- Si el resultado se deforma: menos movimiento, prompt más simple y otra semilla (*seed*).

## 3.6 Cuando un modelo te convenza
- Sube a **720p** o alarga un poco el clip.
- Guarda la **seed** y el **prompt** que te gustaron (anótalos en la tabla de comparación).

✅ Siguiente → [`04-framepack.md`](04-framepack.md)
