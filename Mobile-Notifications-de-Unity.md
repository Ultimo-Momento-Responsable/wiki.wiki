# Cómo mandar notificaciones en Unity.

Se usa un plugin llamado "Mobile Notifications" para enviar notificationes de Android. Se puede instalar desde el Plugin Manager.

[Documentación del plugin.](https://docs.unity3d.com/Packages/com.unity.mobile.notifications@1.4/manual/Android.html)

# Qué se puede mandar y qué no.

* Se puede enviar notificationes con un título, descripción y un ícono personalizable.
* Se pueden actualizar, cancelar y realizar diferentes acciones en notificaciones pendientes.
* Se puede establecer un delay para enviar las notificaciones.
* Se pueden realizar acciones in-app cuando se recibe una notificación (local notifications).
* Se puede guardar info en la notificación para hacer cosas cuando el usuario la tapee (ej: enviarlo directamente a la planning).

# Cómo hacemos para que el back le avise a Unity cuando se cumple una fecha. Ver qué solución se puede dar.

``Aparentemente el problema podría ser resuelto usando el mismo plugin porque permite schedulear notificaciones.``

``Cuando el usuario abre la app y se encuentra una nueva planning, se puede setear para que el plugin guarde una notificación en `fecha - now` (segundos). Hay que tener cuidado de que esté bien configurado para que al reiniciar el dispositivo no se pierdan las notificaciones: [https://docs.unity3d.com/Packages/com.unity.mobile.notifications@1.4/manual/Settings.html#Reschedule-Notifications-on-Device-Restart](https://docs.unity3d.com/Packages/com.unity.mobile.notifications@1.4/manual/Settings.html#Reschedule-Notifications-on-Device-Restart)``

Definimos que lo anterior no funciona porque necesitamos que las notificaciones lleguen incluso si la persona no abre la app en una semana. Si yo abro la app, y Jorgelina carga una planning al día siguiente, me tiene que llegar la notificación igual.

# Configuración de permisos

Es necesario configurar los permisos de Android para que funcionen las push. Esto se explica en el siguiente link.

# (Si hay tiempo) Prueba de concepto.

Las notificaciones de Unity se pueden ver en este repositorio:

