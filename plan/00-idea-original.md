# Idea: Video con IA en local (a partir de imágenes reales)

## Mi equipo
- GPU: RTX 3070 (8 GB VRAM)
- RAM: 32 GB

## Objetivo
Animar fotos reales (imagen → video) y probar varios modelos desde una sola interfaz,
con instalación de un clic.

## Solución elegida
- **Pinokio**: instalador de un clic para apps de IA (descargar solo de la web oficial / GitHub `pinokiocomputer`).
- **Wan2GP** (desde Pinokio): interfaz con menú para elegir modelo, optimizada para poca VRAM.
  - Modelos: Wan 1.3B / 14B, Hunyuan Video, LTX Video, etc.
  - Usar el perfil de bajo consumo de VRAM.
- **FramePack** (desde Pinokio): imagen → video, funciona con ~6 GB de VRAM, clips más largos.

## Espacio en disco (SSD)
| Componente | Aprox. |
|---|---|
| Pinokio + entorno por app | 5–10 GB por app |
| FramePack | 35–45 GB |
| Wan 1.3B | 8–12 GB |
| Wan 14B I2V (comprimido) | 15–25 GB |
| Hunyuan Video | 15–25 GB |
| LTX Video | 10–15 GB |
| Salidas y temporales | 10–20 GB |

- Mínimo: ~100 GB
- Recomendado: 200–250 GB libres

## Pasos
1. Instalar Pinokio y elegir el SSD con más espacio.
2. En Discover: instalar **Wan2GP** → Start → elegir modelo → subir foto → describir el movimiento.
3. Instalar **FramePack** y comparar resultados.

## Consejos
- Memoria virtual de Windows: 32–64 GB en el SSD.
- Driver de NVIDIA actualizado.
- Empezar en 480p y clips cortos; subir calidad después.
- Flujo recomendado: imagen → video → upscale (Real-ESRGAN) → interpolación (RIFE) → edición (CapCut / DaVinci).
- Usar fotos propias o con permiso de las personas que aparecen.

## Pendiente
- [ ] Guía paso a paso con capturas
- [ ] Tabla para comparar modelos (velocidad, calidad, movimiento)
