# Sistema interactivo para estimulación motriz básica en adultos mayores (ejecutable)

Versión ejecutable para Windows. No necesita instalar Unity.

## Requisitos

- Windows 10 o 11 de 64 bits
- Cámara web conectada

## Cómo ejecutarlo

1. Descarga y descomprime el `.zip` en una carpeta. No lo ejecutes desde dentro del `.zip`.
2. Abre la carpeta y haz doble clic en `MediaPipeUnityPlugin.exe`.
3. Si Windows muestra "Windows protegió su PC", pulsa **Más información** y luego **Ejecutar de todas formas**. El aviso aparece porque el programa no está firmado.
4. Si Windows pide permiso para usar la cámara, acepta.
5. Elige o crea un participante y sigue las instrucciones en pantalla.

## Antes de usarlo

- Párate frente a la cámara, con la cabeza, los hombros y los brazos visibles.
- Usa buena iluminación y evita tener una ventana o lámpara detrás de ti.
- Cierra otras aplicaciones que estén usando la cámara (Zoom, Teams, etc.).

## Importante

- Mantén juntos todos los archivos de la carpeta (`.exe`, `MediaPipeUnityPlugin_Data`, `MonoBleedingEdge`, `UnityPlayer.dll`). Si mueves el `.exe` solo, no abre.
- Los resultados se guardan en el equipo, en un archivo `datos.json` dentro de la carpeta de datos de la aplicación. Desde el panel de operador (tecla **F1**) se pueden exportar a CSV.

## Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| No se ve la imagen de la cámara | Revisa que no la esté usando otro programa y que Windows permita el acceso a la cámara en Configuración > Privacidad > Cámara. |
| El programa no abre o se cierra | Confirma que descomprimiste todo el `.zip` y que tu antivirus no bloqueó archivos. |
| No detecta tus brazos | Aléjate un poco de la cámara y mejora la iluminación. |
