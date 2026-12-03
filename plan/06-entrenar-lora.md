# 6. (Fase 2) Entrenar mi primer LoRA

Un **LoRA** es un archivo pequeño que le enseña algo nuevo a un modelo existente: tu cara, un estilo o un personaje.
Con él generas imágenes tuyas (o de tu estilo) en cualquier escenario → luego las animas con Wan2GP o FramePack.

> Hazlo **después** de dominar el video. No hace falta para empezar.

## 6.1 Preparar las fotos (lo más importante: el 70 % del resultado)
- **Cantidad:** de 15 a 30 fotos.
- **Variedad:**
  - Ángulos distintos: de frente, de perfil y de 3/4.
  - Distancias: primer plano, medio cuerpo y cuerpo entero.
  - Luces, fondos, ropa y expresiones diferentes.
- **Calidad:** nítidas, sin filtros, sin otras personas, sin gafas de sol (salvo que las quieras siempre).
- **Recorte:** cuadradas o de 1024 px aprox. (OneTrainer puede adaptar el tamaño).
- Solo fotos **tuyas** o de personas que **den permiso**.
- Guárdalas en una carpeta sin espacios: `D:\lora\mi_cara\`

## 6.2 Instalar OneTrainer
1. Pinokio → **Discover** → busca **OneTrainer** → **Install** → **Start**.
   - Alternativa: **Kohya_ss** (también en Pinokio), con más opciones pero más complejo.

## 6.3 Descripciones (captions)
Cada foto lleva un texto que la describe. Usa una **palabra clave única** que el modelo asociará contigo:
- Palabra clave de ejemplo: `djtcperson` (una palabra inventada que no exista).
- Ejemplo: `photo of djtcperson, smiling, wearing a black hoodie, outdoors`
- OneTrainer tiene **subtitulado automático** (BLIP / WD14). Úsalo y luego añade tu palabra clave al inicio de cada texto.

## 6.4 Ajustes para una RTX 3070 (8 GB), LoRA SDXL
| Ajuste | Valor |
|---|---|
| Modelo base | SDXL realista (por ejemplo **Juggernaut XL** o **RealVis XL**, de Civitai o Hugging Face) |
| Preset | Uno de **SDXL LoRA** (si hay uno de "8GB" / "low VRAM", úsalo) |
| Resolución | **768** (si va bien, prueba 1024) |
| Batch size | **1** |
| Rank / Alpha | **16 / 8** (o 32 / 16) |
| Learning rate | **0.0001** (1e-4) |
| Optimizador | **AdamW 8bit** o **Adafactor** |
| Épocas | **10 a 15** (unos 1500 a 3000 pasos en total) |
| Precisión | **bf16** (la 3070 la soporta) |
| Gradient checkpointing | ✅ Activado |
| Cache latents | ✅ Activado |
| Guardar cada | 2 o 3 épocas (para elegir la mejor) |

**Tiempo estimado:** de 1 a 3 horas.

## 6.5 Probar el LoRA
1. Instala **Forge** o **ComfyUI** desde Pinokio.
2. Copia el archivo `.safetensors` del LoRA a la carpeta `models/Lora`.
3. Prompt de ejemplo: `photo of djtcperson as an astronaut on the moon, cinematic <lora:mi_cara:0.8>`
4. Prueba **cada guardado** (épocas 6, 9, 12...):
   - **No se parece** → le falta entrenamiento (usa una época más alta).
   - **Siempre sale la misma pose o ropa, o imagen "quemada"** → sobreentrenado (usa una época más baja o baja el peso a 0.6-0.7).

## 6.6 Unirlo todo
Imagen con el LoRA → **Wan2GP / FramePack** → upscale → edición = **video tuyo en cualquier escenario** 🎬

## Más adelante (opcional)
- **LoRA de video** para Wan 1.3B (más difícil, requiere más tiempo).
- **Clonar tu voz** con **Applio / RVC** (en Pinokio) para narrar tus videos.
- **Chatbot propio** con Ollama + Open WebUI, o afinarlo con Unsloth.
