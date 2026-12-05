# Cáceres Digital: Palacio de los Golfines de Abajo

Maqueta aproximada en Blender 5.2 del palacio, en la parte antigua de Cáceres.

**No es un levantamiento.** Las medidas están estimadas a ojo sobre fotografías, sin LiDAR ni georreferencia.

- Basado en fotos: fachada principal, torre y ala hacia la plaza de San Jorge.
- **Inventado:** la trasera y el lateral izquierdo (no había fotos de esas caras).
- La talla (crestería, escudo, medallones) está muy simplificada.

## Contenido
- `blender/golfines_abajo_v4.blend`: modelo actual.
- `herramientas/`: scripts que lo generan. Orden: `ga01`, `ga02` (se ejecutan sin archivo); `ga05` sobre el `.blend` que crea `ga02` (reutiliza `ga04`); `ga06` genera los fotogramas del vídeo de 360°.
- `renders/`: imágenes y vídeo de 360° (`golfines_360.mp4`).
- `texturas/`: generadas por código.
- `referencias/fuentes.md`: autor y licencia de las fotos consultadas en Wikimedia Commons. Las fotos no se incluyen.
