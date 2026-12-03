# 1. Preparar la PC (unos 20 min)

## 1.1 Revisar el espacio en disco
1. Abre **Este equipo**.
2. Busca el disco **SSD** con más espacio libre.
   - Mínimo: **100 GB libres**
   - Recomendado: **200 a 250 GB libres**
3. Anota la letra del disco (por ejemplo `D:`). Ahí va a ir todo.

> ⚠️ No uses un disco duro mecánico (HDD): cargar los modelos sería lentísimo.
> Si no sabes cuál es SSD: Administrador de tareas → Rendimiento → Disco → dice "SSD" o "HDD".

## 1.2 Actualizar el driver de NVIDIA
1. Abre **NVIDIA App** (o GeForce Experience). Si no la tienes, descárgala desde nvidia.com.
2. Ve a **Controladores** → instala el más reciente (**Game Ready** o **Studio**, cualquiera sirve).
3. Reinicia la PC.

## 1.3 Subir la memoria virtual (muy importante con 8 GB de VRAM)
Los modelos de video se apoyan en la RAM y en el disco cuando la GPU no alcanza. Esto evita cierres inesperados.

1. Tecla Windows → escribe **"Ver la configuración avanzada del sistema"** → Enter.
2. En **Rendimiento** → **Configuración...**
3. Pestaña **Opciones avanzadas** → **Memoria virtual** → **Cambiar...**
4. Desmarca **"Administrar automáticamente..."**
5. Selecciona tu **SSD** → **Tamaño personalizado**:
   - Tamaño inicial: `32768` (32 GB)
   - Tamaño máximo: `65536` (64 GB)
6. **Establecer** → **Aceptar** → **reinicia la PC**.

## 1.4 Antes de generar cada vez
- Cierra juegos, Chrome con muchas pestañas, Discord con video, etc.
- Ten la PC enchufada y con buena ventilación (la GPU va a trabajar al 100 %).

✅ Listo → sigue con [`02-instalar-pinokio.md`](02-instalar-pinokio.md)
