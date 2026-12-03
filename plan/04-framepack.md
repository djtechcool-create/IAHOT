# 4. FramePack: animar imágenes con clips más largos

FramePack convierte **una imagen en video** y está diseñado para funcionar con unos **6 GB de VRAM**.
Su punto fuerte: clips **más largos** (hasta unos 60 s) manteniendo la cara y la persona consistentes.

## 4.1 Instalar
1. Pinokio → **Discover** → busca **FramePack**.
   - Puede haber versiones de la comunidad (por ejemplo *FramePack Studio* o *F1*). Empieza con la **oficial** o la más descargada.
2. **Install** → espera. Descarga unos **35 a 45 GB** la primera vez.
3. **Start** → se abre la interfaz.

## 4.2 Ajustes para mi 3070
- **GPU Inference Preserved Memory** (memoria reservada): déjalo por defecto (unos 6 GB). Si da error de memoria, **súbelo** un poco.
- **TeaCache**: **activado** para ir más rápido. Si ves manos o detalles raros, desactívalo para el video final.
- **Total video length**: empieza con **5 segundos**.

## 4.3 Prueba justa contra Wan2GP
Usa **la misma foto y el mismo prompt** que en Wan2GP para comparar de verdad.

1. Sube la foto.
2. Prompt (en inglés, describiendo el movimiento):
   - `the person smiles and slowly turns their head to the camera, natural movement`
3. **Start Generation**.
4. FramePack genera el video **por partes** y lo vas viendo crecer: es normal.

> 💡 FramePack genera "hacia atrás" (el final primero). No te asustes si al principio ves la parte final del clip.

## 4.4 Qué esperar
- La primera sección tarda más (está cargando los modelos).
- Con la 3070 cuenta con **varios minutos por cada segundo de video**.
- Más largo no siempre es mejor: los clips de 5 a 10 s suelen verse más naturales.

✅ Siguiente → [`05-comparar-modelos.md`](05-comparar-modelos.md)
