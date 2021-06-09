# Ocultar bases de datos que no usamos en el pgAdmin

El servidor tiene varias bases de datos que no nos interesan. Esta página explica cómo ocultarlas una vez establecida la conexión con el servidor, pero la misma configuración se puede usar para cuando se está creando la misma.

1. Abrimos pgAdmin 4 e ingresamos la clave maestra.
2. Buscamos en la lista el servidor correspondiente, en el caso de ejemplo `Servidor Remoto (Netbook)`:
![Captura](/img/Captura1.png)
3. Hacemos clic derecho sobre el servidor y seleccionamos la opción `Disconnect Server`. Nos saldrá un cuadro de confirmación, y seleccionamos la opción `Ok`.
![Captura](/img/Captura2.png)
4. Una vez desconectados, hacemos clic derecho nuevamente sobre el servidor y seleccionamos la opción `Properties...`:
![Captura](/img/Captura3.png)
5. Se nos abrirá la ventana de propiedades. Allí seleccionamos la tab de `Advanced`:
![Captura](/img/Captura4.png)
6. En el campo `DB restriction` debemos ingresar `agilmente` y presionar Enter. El resultado final debería verse así:
![Captura](/img/Captura5.png)
7. Una vez hecho esto hacemos clic en `Save`, y cuando nos conectemos nuevamente al servidor, sólo aparecerá la base de datos con nombre `agilmente`:
![Captura](/img/Captura6.png)




