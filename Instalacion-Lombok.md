Si el proyecto presenta errores durante las pruebas unitarias, y no permite referenciar los métodos declarados en los controladores y servicios. Es probable que el problema resida en Lombok.

1) Descargar Lombok 1.18.4.jar desde https://search.maven.org/remotecontent?filepath=org/projectlombok/lombok/1.18.4/lombok-1.18.4.jar.
2) Ubicar el archivo Lombok.jar en la carpeta del Spring Tool Suite (en nuestro caso, ../sts-4.10.0.RELEASE).
3) Correr Lombok.jar, una interfaz va a buscar las IDEs disponibles, en donde deberia figurar Spring Tool Suite.
4) Install/Update (Para verificar que el lombok ya esta relacionado a STS, debería aparecer el dibujo de un pimiento sobre el IDE detectado al abrirlo nuevamente).
5) Reiniciar STS, Refresh project.
6) Correr el proyecto como SpringBoot/JUnit segun sea necesario.
