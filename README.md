# IAHOT: IA local en mi PC

Plan para hacer **videos con IA a partir de imágenes reales** en mi propia PC,
sin la nube, sin pagar y con instalación de un clic.

**Mi PC:** RTX 3070 (8 GB VRAM) · 32 GB RAM · Windows

---

## Orden para seguir en casa

| # | Archivo | Qué haces | Tiempo aprox. |
|---|---|---|---|
| 1 | [`plan/01-preparar-pc.md`](plan/01-preparar-pc.md) | Dejar la PC lista (disco, drivers, memoria virtual) | 20 min |
| 2 | [`plan/02-instalar-pinokio.md`](plan/02-instalar-pinokio.md) | Instalar Pinokio, el instalador de un clic | 10 min |
| 3 | [`plan/03-wan2gp.md`](plan/03-wan2gp.md) | Instalar Wan2GP y generar el primer video | 1 a 2 h (descargas) |
| 4 | [`plan/04-framepack.md`](plan/04-framepack.md) | Instalar FramePack y comparar | 1 h (descargas) |
| 5 | [`plan/05-comparar-modelos.md`](plan/05-comparar-modelos.md) | Tabla para anotar cuál modelo funciona mejor | Lo que quieras |
| 6 | [`plan/06-entrenar-lora.md`](plan/06-entrenar-lora.md) | Fase 2: entrenar un LoRA con mis fotos | Otro día |
| 🆘 | [`plan/99-problemas.md`](plan/99-problemas.md) | Si algo falla | — |

Idea original guardada en [`plan/00-idea-original.md`](plan/00-idea-original.md).

---

## Checklist rápida

**Día 1: Video**
- [ ] SSD con **mínimo 100 GB libres** (ideal 200 a 250 GB)
- [ ] Driver de NVIDIA actualizado
- [ ] Memoria virtual de Windows configurada (32 a 64 GB)
- [ ] Pinokio instalado
- [ ] Wan2GP instalado → primer video generado
- [ ] FramePack instalado → mismo video para comparar
- [ ] Anotar resultados en la tabla de comparación

**Día 2 o más adelante: Entrenamiento**
- [ ] Juntar de 15 a 30 fotos (mías o con permiso)
- [ ] Instalar OneTrainer desde Pinokio
- [ ] Entrenar el primer LoRA SDXL
- [ ] Generar imágenes con el LoRA → animarlas en Wan2GP o FramePack

---

## Recordatorios importantes
- Descargar Pinokio **solo de su web oficial o de su GitHub** (`pinokiocomputer`).
- Usar **fotos propias o de personas que den permiso**.
- La primera vez todo tarda porque descarga gigas de modelos. Después ya va más rápido.
- Empezar siempre en **baja resolución y clips cortos**, y subir la calidad después.
