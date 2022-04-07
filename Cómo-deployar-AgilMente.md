# Cómo deployar AgilMente

## Pasos

1. [Revisar cambios](#revisar-cambios-que-entran-al-deploy).
    1. [Actualizar proyectos](#actualizar-proyecto).
    2. [Crear rama](#crear-rama-para-cambios).
    3. [Revisar reverts](#duplicar-commits-revertidos).
    4. [Revisar cambios de este sprint](#revertir-cambios-que-no-entran-de-este-sprint).
    5. [Actualizar IPs para producción](#actualizar-ips-para-producción)
    6. [Actualizar versionado](#actualizar-versionado-de-proyectos).
    7. [Armar PR](#armar-pr).
2. [Deployar](#deployar).
    1. [Mergear ramas y actualizar `main`](#mergear-ramas-y-actualizar-rama-principal).
    2. [Compilar proyectos](#compilar-proyectos).
    3. [Crear nueva release](#crear-nueva-release).
    4. [Subir al servidor](#subir-compilados-al-servidor).
    5. [Verificar que los servicios funcionan](#verificar-que-los-servicios-funcionan).
3. [Diferencias de deploy entre producción y test](#Diferencias-de-deploy-entre-producción-y-test).

## Revisar cambios que entran al deploy

> 💡Se recomienda hacer todos los pasos de esta primera mitad para un proyecto, antes de pasar al siguiente.
> 

### Intro

Lo primero que tenemos que hacer es revisar qué cambios tienen que entrar al deploy. Para cada proyecto, lo que vamos a hacer es:

1. Actualizar proyectos.
2. Armar una rama para los cambios de `main`.
3. Revisar los cambios que quedaron del deploy anterior y duplicar el commit.
4. Ir proyecto por proyecto revisando qué users/issues/bugs están en la columna de terminado del Jira y revertirlos.
5. Cambiar las IPs y versión del proyecto.
6. Armar la PR.

### Actualizar proyecto

Empezamos pulleando los últimos cambios de la rama `develop` a nuestro entorno local en uno de los proyectos, por ejemplo, front (`agilmente-cp`).

### Crear rama para cambios

Creamos una rama local en git a partir de `develop` para los cambios del deploy con nombre `deploy/cherrypick-for-x.y.z`.  Esto es mejor hacerlo desde GitHub Desktop, porque tanto `git revert` como `git copy` son más fáciles de hacer desde la GUI. Aparte vamos a cambiar mucho entre ramas.

> 💡`x.y.z` es la versión del proyecto. Venimos usando `x` igual a `0` porque todavía no es la release oficial, `y` igual al número del sprint y `z` se usa para cambios chicos entre versiones.
> 

### Duplicar commits revertidos

El próximo paso es entrar a la rama `main` y buscar los commits de revert de las funcionalidades que no entraron en el deploy pasado. Para cada commit verificamos si la funcionalidad se terminó en este sprint en el Jira.

De ser así, seleccionamos el commit en GitHub Desktop y hacemos `click derecho ➡️ Revert changes in commit`. Una vez terminado esto, pusheamos los cambios a `main`.

Esto va a volver a publicar los cambios que fueron revertidos el deploy anterior.

Por ejemplo, si tenemos un commit `Revert "Merge pull request #80 from Ultimo-Momento-Responsable/feature/AM-239_param_contextual_help"` y sabemos que la feature `AM-239` está terminada, deberíamos revertirlo, lo que creará un commit `Revert "Revert "Merge pull request #80 from Ultimo-Momento-Responsable/feature/AM-239_param_contextual_help""` en `main`.

![Commits revertidos y originales](https://github.com/Ultimo-Momento-Responsable/wiki/blob/main/Untitled%201.png)

Se repite lo mismo por cada revert que haya en el proyecto.

### Revertir cambios que no entran de este sprint

Pasamos a revisar los cambios de este sprint. Tenemos que volver a la rama que creamos `deploy/cherrypick-for-x.y.z`. Lo que yo hago es ver en el Jira:

- Qué issues de front **no** están terminadas.
- Qué historias de front **no** están terminadas.
- Qué bugs de front **no** están terminadas.

Cuando alguna no está terminada, entonces en GitHub Desktop busco en el historial de la rama el commit del merge correspondiente a ese cambio (generalmente tiene el id de la issue, por lo que es fácil de encontrar), por ejemplo, `Merge pull request #80 from Ultimo-Momento-Responsable/feature/AM-239_param_contextual_help`. Lo selecciono, y le hago click derecho, `Revert changes in commit`. Esto genera un nuevo commit `Revert "Merge pull request #80 from Ultimo-Momento-Responsable/feature/AM-239_param_contextual_help"` que elimina los cambios del anterior.

> ❗ Es importante tener cuidado con los merge correspondientes a fixes que se realizaron después de la PR original. Es decir, no sólo tenemos que revertir la funcionalidad, si no cualquier fix que se haya introducido después a la misma.
> 

> ℹ️ No hace falta revertir los commits "internos" de cada PR. Con revertir el commit de la PR alcanza para que los cambios no entren.
> 

Se hace lo mismo con todas las issues/users/bugs del proyecto.

### Actualizar IPs para producción

En este paso se debe asegurar que las diferentes partes de la aplicación responderán al dominio utilizado en producción `www.agilmente.tk`

**Ionic (`agilmente-cp`)** 

En el componente `app\src\environments\environment.prod.ts` el campo ip debe ser:
 
```typescript
ip: "agilmente.tk"
```

**Spring (`agilmente-core`)**

No es necesario cambiar la IP de Spring ya que el mismo se conecta localmente sobre el servidor a la base de datos.

**Unity (`agilmente`)**

En el archivo `Assets/Resources/Scripts/SendData.cs` tienen que estar las líneas:

```csharp
public static string IP_PROD = "http://agilmente.tk:8080/";
public static string IP = IP_PROD;
```

> 💡Esto es más rápido si lo hacemos con un editor de texto en vez de VisualStudio.
> 

### Actualizar versionado de proyectos

En este momento, aprovechamos para actualizar la versión del proyecto. Cada proyecto se hace de forma distinta, pero la idea es actualizarla para que quede en `x.y.z` antes de la PR.

- **Unity**: desde Unity, `Edit ➡️ Project Settings... ➡️ Player ➡️ Version`. Este cambio se replica tanto en el `.apk` como el `.exe`.

También se puede editar sin abrir Unity, cambiando el archivo `ProjectSettings/ProjectSettings.asset` en la línea `bundleVersion: x.y.z`.
- **Spring**: en el `pom.xml`.
- **Ionic**: en el `package.json`.

### Armar PR

Una vez hecho esto, se arma una PR de nuestra rama `deploy/cherrypick-for-x.y.z` a `main`. Los revisores de la PR son todos los integrantes del equipo. En la descripción de la PR suelo poner las features y bugfixes que entran en este deploy, para que el equipo no tenga que revisar absolutamente todo el código. Puntos extra si se agrega un link a la issue para mayor trazabilidad.

Los revisores deberían comprobar que no hay errores, y que todas las funcionalidades implementadas están en el código. Además deberán revisar que la versión del proyecto sea la correcta.

Repetimos el proceso para el resto de proyectos (back y unity).

## Deployar

> 💡Se recomienda en esta segunda mitad hacer cada paso para todos los proyectos, antes de pasar al siguiente paso.
> 

### Mergear ramas y actualizar rama principal

Una vez revisados los PR, el siguiente paso es mergear las ramas en GitHub. Hecho esto, debemos actualizar nuestra rama `main` local para que tenga los últimos cambios.

### Compilar proyectos

**Ionic (`agilmente-cp`)**

Para compilar Ionic, tenemos que correr el siguiente comando en la consola:

```bash
npm run build
```

Que es equivalente a:

```bash
ionic build --prod
```

> 💡Si usás múltiples versiones de NodeJS, verificá que estés en la `14.18.0`.
> 

Esto borra el compilado anterior, y crea una carpeta en el proyecto `www` donde estarán todos los archivos.

Finalmente, vamos a entrar a la carpeta `www` y crear un archivo `.zip` con todo su contenido.

> 💡Es más cómodo comprimir el contenido de la carpeta que la carpeta en sí. No es absolutamente necesario, pero hace que el deploy en cuestión sea más fácil.
> 

**Spring (`agilmente-core`)**

Antes de compilar Spring, tenemos que asegurarnos que el `application.properties` tiene la configuración correcta. El código está pineado en el canal de programación. Lo más importante es:

- Que esté puesto PostgreSQL como motor de base de datos.
- Que la contraseña de la base de datos sea la de producción.

Para compilar Spring, lo que tenemos que hacer es abrir el STS y en el explorador hacer click derecho sobre el proyecto, `Run As ➡️ 9 Maven install`.

![Compilar proyecto en STS](https://github.com/Ultimo-Momento-Responsable/wiki/blob/main/Untitled%202.png)

El archivo resultante, va a estar en `target/agilmente-core-x.y.z.jar`.

**Unity .apk (`agilmente`)**

En el editor abrimos el menú `File ➡️ Build Settings...` y en la ventana que se abre verificamos lo siguiente:

- Todas las escenas del proyecto tienen que estar tildadas.
- `loginScene` debe estar primera en la lista de escenas.
- Tiene que estar seleccionada la plataforma Android. Si no, seleccionamos la plataforma y hacemos click en `Switch Platform`.

Si todo está en orden, hacemos click en `Build`. Unity nos va a pedir que seleccionemos el archivo de destino. Yo lo renombro a `agilmente-x.y.z.apk`. Cuando termine, tendremos el compilado.

**Unity .exe(`agilmente`)**

> ℹ️Este compilado es para que lo pueda probar Jorgelina.
> 

Es igual al anterior, pero tenemos que cambiar la plataforma a Windows y el tamaño de la pantalla en `Player Settings` (esta opción está en las `Build Settings`) a 360x640.

![Compilar proyecto en Unity](https://github.com/Ultimo-Momento-Responsable/wiki/blob/main/Untitled%203.png)

> ℹ️También es importante asegurarnos que no es posible resizear la ventana, dado que actualmente hay problemas con los cambios de aspect ratio.
> 

Unity va a hacernos elegir una carpeta y en esa carpeta va a poner todos los archivos necesarios para que funcione el proyecto. De la misma forma que con el apk, yo armo una carpeta `agilmente-x.y.z`.

### Crear nueva release

Una vez que tenemos los archivos compilados, lo único que nos queda es subir todo a GitHub para poder bajarlo en el servidor. Abrimos el repositorio y nos vamos a la sección de releases:

![Pantalla del repositorio](https://github.com/Ultimo-Momento-Responsable/wiki/blob/main/Untitled%204.png)

Nos va a redirigir a la última release. Nosotros vamos a ir a ver todas las releases usando el botón correspondiente:

![Pantalla de última release](https://github.com/Ultimo-Momento-Responsable/wiki/blob/main/Untitled%205.png)

y vamos a seleccionar la opción `Draft a new release`. Se nos va a aparecer un formulario que tenemos que llenar con lo siguiente:

- En el menú desplegable `Choose a tag`, vamos a buscar `x.y.z` y hacer click en `+ Create new tag x.y.z on publish`.
- En el menú desplegable `Target: develop` vamos a seleccionar la rama `main`.
- En `Release title` colocamos `Sprint y:` seguido de una breve descripción de los objetivos del sprint.
- En la descripción, ponemos una breve descripción (Ej: Deploy de Sprint 11) y hacemos click en `+ Auto-generate release notes`. Esto dejará sentado todos los cambios que se hicieron en la release.
- Y por último, en el campo para adjuntar archivos binarios, agregamos el compilado del proyecto (archivo .zip, .jar, .apk, etc.).

Una vez hecho esto, publicamos la release.

> 💡Dejar la página de la release abierta. La vamos a necesitar cuando trabajemos sobre el server.
> 

### Subir compilados al servidor

Para conectarnos al servidor, tenemos que entrar a la IP `https://24.232.158.21:8006/`, con las credenciales que están en el Discord. Ingresamos al nodo agilmente en el CT `200 (agilmente-prod)`, y hacemos click en la consola.

![Proxmox VE](https://github.com/Ultimo-Momento-Responsable/wiki/blob/main/Untitled%206.png)

**Apache**

En el caso del compilado de Ionic, tenemos que copiar el link del archivo `www.zip` de la release y descargarlo en el servidor con el siguiente comando:

```bash
wget https://github.com/Ultimo-Momento-Responsable/agilmente-cp/releases/download/x.y.z/www.zip
```

> 💡Click derecho en la consola del CT de Proxmox, `Pegar` pega lo que tenemos en el portapapeles.
> 

Luego, tenemos que ejecutar los siguientes comandos:

```bash
rm -R /var/www/html/*
unzip ./www.zip -d /var/www/html
```

> ❗Es posible que esto no funcione si el compilado viejo estaba en la carpeta del usuario root. Si existía el archivo, wget lo guarda como ´www.zip.1´.
> 

> ❗Si comprimiste la carpeta `www` en lugar del contenido, entonces tenés que hacer el paso extra de mover las cosas de `/var/www/html/www` a `/var/www/html`.
> 

Lo que estamos haciendo es borrar el compilado de la versión anterior y copiar el nuevo en la carpeta root de Apache. Una vez hecho esto, verificar el servicio de `agilmente-cp` que debería estar funcionando en `http://24.232.158.21/`.

Finalmente, debemos borrar el archivo `www.zip` para evitar problemas en el próximo deploy.

```bash
rm ./www.zip
```

**Spring**

Deployar Spring es similar al anterior. Vamos a copiar el link del archivo `agilmente-core-x.y.z.jar` de la release y descargarlo en el servidor con el siguiente comando:

```bash
wget https://github.com/Ultimo-Momento-Responsable/agilmente-core/releases/download/x.y.z/agilmente-core-x.y.z.jar
```

> 💡Una buena idea acá, es probar si el compilado está funcionando, porque cuando el servicio está corriendo, es difícil saber si crasheó o no. El comando para esto es `java -jar ./agilmente-core-x.y.z.jar`.
> 

Hecho esto, vamos a ejecutar los siguientes comandos:

```bash
systemctl stop agilmente-core
cp ./agilmente-core-x.y.z.jar /root/agilmente-core.jar
systemctl start agilmente-core
```

Luego de unos minutos el servicio debería estar corriendo y funcionando en `http://24.232.158.21:8080/`.

**Opciones para deployar cambios en la base de datos**

Si se hicieron cambios en la base de datos, se tiene que revisar caso por caso, y no hay un procedimiento específico para hacerlo. Lo ideal sería que no se pierdan los datos, pero en estas primeras etapas del proyecto no importa demasiado.

Necesitamos una mejor forma de hacer esto.

Algunas opciones son:

- Correr Spring localmente, y hacer que se creen las tablas vacías en postgres. Crear un backup de prod con los datos en sql y correr las consultas en local para que se carguen a las tablas vacías. Corregir los errores que surjan, backupear de nuevo y cargarlo en prod.
- Correr Spring localmente para que se creen las tablas con los datos. Crear un backup y subirlo a prod.
- Hacer la opción 1 en prod. Requiere compilar dos veces Spring, para que uno de los compilados tenga el `drop-create`.

> ℹ️No es necesario deployar Unity.
> 

### Verificar que los servicios funcionan

El último paso del deploy consiste en verificar haciendo un testing exploratorio muy básico que todos los servicios están funcionando correctamente (incluyendo la app de Unity).

## Diferencias de deploy entre producción y test

**Todos los compilados generados deberán subirse y ejecutarse sobre el nodo de test CT 201 (agilmente-test)**

Para deployar una versión de test (usada para probar funcionalidades experimentales en un entorno no local), se deben redireccionar los puertos del dominio a los puertos de test, y diferenciar las versiones con el sufijo `-test`.

**La versión de test corre sobre el mismo dominio, por lo que para acceder solo debemos ingresar a `https://agilmente.tk:8009` en el navegador**

**Ionic (`agilmente-cp`)**

- No es necesario realizar cambios sobre esta rama, sin embargo, debemos cerciorar que los puertos de todos los `.api.service.ts` utilicen el puerto `8009`.
- No se recomienda cambiar el nombre de versión en `package.lock` ya que se generan conflictos respecto a la sintaxis.
- Al subir el compilado al nodo, deberá llevar la nomenclatura `agilmente-test_x.y.z` para poder diferenciarlo.

**Spring (`agilmente-core`)**

- En `application.properties` cerciorar que este la linea `server.port=8009` al principio del documento.
- En `pom.xml` cambiar `<version>` a `x.y.z-test`.
- Al subir el compilado al nodo, deberá llevar la nomenclatura `agilmente-core-test_x.y.z` para poder diferenciarlo.

**Unity (`agilmente`)**

- En el archivo `Assets/Resources/Scripts/SendData.cs` tienen que estar las líneas:
```csharp
public static string IP_PROD = "http://www.agilmente.tk:8009/";
public static string IP_DEV = "http://localhost:8009/";
public static string IP = IP_PROD;
```