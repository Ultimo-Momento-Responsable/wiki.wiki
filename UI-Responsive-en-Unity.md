# UI Responsive en Unity

Para poder crear una UI Responsive en Unity se pueden utilizar los siguientes componentes y/o paquetes:
* Canvas Scaler
* Anchors
* Aspect Ratio Fitter
* Device Simulator

Estos componentes y paquetes se utilizan en conjunto para lograr un resultado deseado en los distintos dispositivos donde pueda correr la aplicación. Lograr que la aplicación sea adaptable a cualquier combinación de pantalla y dispositivo requiere muchas pruebas y ajustes que logren una buena solución.

## Canvas Scaler
Componente que se aplica sobre el canvas que permite controlar la escala de todo lo que se encuentre dentro del canvas.
**Propiedades importantes de UI Scale Mode:**
* **Constant Pixel Size:** Mantiene los elementos UI del mismo tamaño en pixeles sin considerar el tamaño de la pantalla.
* **Scale With Screen Size:** Escala los elementos UI dependiendo del tamaño de la pantalla considerando los pixeles de la resolución del dispositivo.
* **Constant Physical Size:** Hace que los elementos UI mantengan el mismo tamaño físico considerando el DPI del dispositivo sin importar el tamaño de la pantalla o resolución.


## Anchors
Existe una propiedad de los RectTransforms llamado **Anchor**, donde al hacer que el padre de los elementos UI sea el Canvas contenedor se lo puede anclar a una posición tal que al cambiar la forma o tamaño del canvas el elemento preserve su posición relativa.

De ser necesario, los anclajes permiten que el hijo se estire junto con el alto o ancho del padre. Cada esquina del rectangulo tiene un offset fijo a su ancla correspondiente, de esta forma las diferentes esquinas pueden anclarse a diferentes puntos del padre.

The positions of the anchors are defined in fractions (or percentages) of the parent rectangle width and height. 0.0 (0%) corresponds to the left or bottom side, 0.5 (50%) to the middle, and 1.0 (100%) to the right or top side. But anchors are not limited to the sides and middle; they can be anchored to any point within the parent rectangle.

Las posiciones de las anclas se definen en porcentajes del padre e inician desde la izquierda y abajo del padre siendo:
* 0%: Borde izquierdo o inferior del padre.
* 100%: Borde derecho o superior del padre.

## Aspect Ratio Fitter
Un componente que permite controlar el tamaño de su propio elemento. Puede ajustarse a lo alto o a lo ancho. No toma en cuenta la información del layout tal como el tamaño mínimo y tamaño preferido.
Cuando un Rect Transform se modifica su tamaño el cambio de tamaño se realiza alrededor del pivot. Esto significa que el pivot puede ser utilizado para controlar la alineación del rectángulo.
* **Aspect Mode:** Como se redimensiona el rectángulo para ajustar el aspect ratio.
* **Width Controls Height:** La altura se modifica relacionado al ancho.
* **Height Controls Width:** El ancho se modifica relacionado a la altura.
* **Fit In Parent:** El ancho, altura, posicion y anchors se ajustan automaticamente para que se ajuste a su parent manteniendo el aspect ratio
* **Envelope Parent:** El ancho, altura, posicion y anchors se ajustan automaticamente para cubrir el área entera del parent mientras mantiene el aspect ratio, pudiendo extenderse mas alla del parent.

## Device Simulator
Un paquete para el editor de Unity que incluye funcionalidades tales como:
* Ajustar el tamaño del layout segun dispositivos precargados.
* Observar un overlay del dispositivo para detectar cuestiones tales como: notches de celular que bloqueen parte de la pantalla.
* Rotación de la pantalla.
* Agregar resoluciones personalizadas para soportar dispositivos no incluidos en el paquete.
Esto permite de forma más fácil probar resoluciones y diferentes configuraciones de dispositivos para detectar problemas.

[Enlace al paquete Device Simulator.](https://docs.unity3d.com/Packages/com.unity.device-simulator@3.0/manual/index.html)