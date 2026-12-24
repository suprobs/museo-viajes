# Museo de los Viajes

Museo 3D que se recorre desde el navegador. Cada viaje es una sala y cada foto, un cuadro.
Un solo archivo HTML con Three.js, sin compilación.

## Contenido cifrado

La carpeta `contenido/` está cifrada (AES-256-GCM, con la clave derivada mediante PBKDF2).
Sin la clave no se ven ni las fotos, ni los textos, ni los nombres de los viajes.

## Actualizar las fotos

1. Abrir `publicar.html` en el ordenador, elegir la carpeta de viajes y la clave.
2. Borrar `contenido/` y descomprimir `contenido.zip` en su lugar.
3. Subir los cambios.

## Uso local

Al abrir `index.html` con doble clic se puede elegir cualquier carpeta del ordenador, sin cifrar nada.
