# 🆘 Solución de problemas

| Problema | Solución |
|---|---|
| **"CUDA out of memory"** o error de memoria | Baja la resolución y la duración. En Wan2GP usa un perfil de menos VRAM (4 o 5). En FramePack sube *GPU Preserved Memory*. Cierra otras apps. |
| **La app se cierra sola** sin error | Revisa la memoria virtual (paso 1.3). Usa un modelo cuantizado o más pequeño. |
| **La instalación falla en Pinokio** | Revisa que la ruta no tenga espacios ni tildes. Botón **Reset** o **Uninstall** de la app → vuelve a instalar. Revisa el espacio libre. |
| **Se queda "colgado" descargando** | Es normal que tarde (son decenas de GB). Revisa tu internet. Si se corta, vuelve a pulsar Start: retoma la descarga. |
| **Va lentísimo** | Comprueba que el disco sea SSD. Activa TeaCache (FramePack). Usa 480p. Comprueba en el Administrador de tareas que use la GPU (NVIDIA) y no solo la CPU. |
| **El video sale deformado o "derretido"** | Prompt más simple, menos movimiento, otra seed. Usa una foto más nítida y con el sujeto centrado. |
| **La cara cambia durante el video** | Prueba FramePack o Wan 14B I2V. Usa clips más cortos. Usa una foto de primer plano. |
| **No encuentro la app en Discover** | Busca con otro nombre (por ejemplo "wan", "framepack") o actualiza Pinokio. |
| **Se llenó el disco** | En Pinokio puedes borrar apps que no uses. Borra los modelos que no te convencieron desde la carpeta de cada app. |

## Dónde quedan las cosas
- Apps y modelos: dentro de la carpeta de Pinokio (por ejemplo `D:\pinokio\api\...`)
- Videos generados: carpeta **outputs** de cada app.

## Si nada funciona
Anota el **mensaje de error exacto** (o haz una captura) y pregúntame.
