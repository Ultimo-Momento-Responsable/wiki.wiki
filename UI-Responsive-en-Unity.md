# UI Responsive en Unity

Para poder crear una UI Responsive en Unity se pueden utilizar los siguientes componentes y/o paquetes:
* CanvasScaler
* Anchors
* Aspect Ratio Fitter
* Device Simulator

## CanvasScaler
Componente que se aplica sobre el canvas que permite controlar la escala de todo lo que se encuentre dentro del canvas.
* **Constant Pixel Size:** Mantiene los elementos UI del mismo tamaño en pixeles sin considerar el tamaño de la pantalla.
* **Scale With Screen Size:** Escala los elementos UI dependiendo del tamaño de la pantalla.
* **Constant Physical Size:** Hace que los elementos UI mantengan el mismo tamaño físico sin importar el tamaño de la pantalla o resolución.

## Anchors
Existe una propiedad de los RectTransforms llamado **Anchor**, donde al hacer que el padre de los elementos UI sea el Canvas contenedor se lo puede anclar a una posición tal que al cambiar la forma o tamaño del canvas el elemento preserve su posición relativa.
## Aspect Ratio Fitter
## Device Simulator