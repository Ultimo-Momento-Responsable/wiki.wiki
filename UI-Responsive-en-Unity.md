# UI Responsive en Unity

Para poder crear una UI Responsive en Unity se pueden utilizar los siguientes componentes y/o paquetes:
* Canvas Scaler
* Anchors
* Aspect Ratio Fitter
* Device Simulator

## Canvas Scaler
Componente que se aplica sobre el canvas que permite controlar la escala de todo lo que se encuentre dentro del canvas.
**Propiedades importantes de UI Scale Mode:**
* **Constant Pixel Size:** Mantiene los elementos UI del mismo tamaño en pixeles sin considerar el tamaño de la pantalla.
* **Scale With Screen Size:** Escala los elementos UI dependiendo del tamaño de la pantalla considerando los pixeles de la resolución del dispositivo.
* **Constant Physical Size:** Hace que los elementos UI mantengan el mismo tamaño físico considerando el DPI del dispositivo sin importar el tamaño de la pantalla o resolución.


## Anchors
Existe una propiedad de los RectTransforms llamado **Anchor**, donde al hacer que el padre de los elementos UI sea el Canvas contenedor se lo puede anclar a una posición tal que al cambiar la forma o tamaño del canvas el elemento preserve su posición relativa.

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