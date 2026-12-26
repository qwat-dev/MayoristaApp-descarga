# Política de privacidad — Mayorista al Día

**Aplicación:** Mayorista al Día (`cl.preciosmayoristas.app`)  
**Responsable:** Tehilim SpA (marca **QWAT™**) — hola@qwat.cl  
**Última actualización:** 26 de diciembre de 2026 (versión 0.10.0, «Lo que pagué»)  

## Resumen
Mayorista al Día **no recopila datos personales**: no pide tu nombre, tu número de teléfono, tu correo ni tu ubicación, y no tiene cuentas, publicidad ni analítica. Si anotas lo que pagaste, ese precio se comparte de forma anónima con los demás usuarios.

## Conexión a internet
La app se conecta a dos lugares:
- **datos.odepa.gob.cl**, el portal de datos abiertos de ODEPA, para descargar los precios mayoristas. Esas consultas no llevan datos tuyos; ODEPA, como cualquier sitio web, puede registrar la dirección IP de quien consulta.
- **El servidor de «Lo que pagué»** (Cloudflare Workers, cuenta de Mayorista al Día), para enviar los precios que anotas y ver lo que pagan otros.

## «Lo que pagué»: qué se comparte
Solo si tú anotas un precio, la app envía: **especie, variedad, mercado, fecha de la compra, unidad y precio**. Nada más.
- **Identificador aleatorio:** la primera vez que usas la app, esta crea sola un código al azar. No es tu número de teléfono, ni el IMEI, ni tu cuenta de Google, y no se saca de ningún dato del equipo. El servidor no guarda ese código: guarda una huella cifrada (HMAC) que no se puede revertir. Sirve solo para limitar la cantidad de reportes por día y permitirte borrar lo que enviaste.
- **Sin dirección IP:** el servidor no guarda tu dirección IP. Cloudflare, el proveedor del servidor, la procesa para entregar la conexión, según su propia política.
- **Lo que ven los demás:** el valor de cada día, mercado y unidad (con varios precios, la mediana, el mínimo y el máximo), **sin decir quién lo anotó ni cuántas personas reportaron**. Si solo una persona anotó un precio ese día, los demás ven ese valor, sin ningún dato de esa persona.
- **Cuánto tiempo se guarda:** los precios se borran solos a los 400 días, o antes si el servicio llega a su capacidad máxima (se borran primero los más antiguos).
- **Borrar lo que compartiste:** en la ficha de un producto, «Borrar lo que he compartido» elimina del servidor todos los precios enviados desde tu teléfono. Si desinstalas la app sin borrarlos, quedan anónimos y se eliminan a los 400 días; también puedes escribir a hola@qwat.cl.

## Qué guarda la app y dónde
- **Preferencias:** la especie, los mercados y los filtros que elegiste.
- **Alertas de precio:** los productos y precios que definiste.
- **Lo que pagaste:** tus últimos 100 precios anotados, para compararlos con ODEPA.

Quedan en la memoria privada de la app, en tu teléfono. Si tienes activado el respaldo de Android, el sistema puede incluirlos en tu copia de seguridad de Google, como con cualquier app.

## Permisos
- **Internet:** para consultar los precios de ODEPA y compartir lo que pagaste.
- **Notificaciones:** para las alertas de precio y el aviso de precios nuevos. Puedes negarlo; la app sigue funcionando.

## Compartir por WhatsApp
Al pulsar «WhatsApp», la app abre WhatsApp con el texto del precio. Solo se envía si tú lo mandas desde WhatsApp.

## Terceros
La app no integra servicios de terceros (ni Google Analytics, ni Firebase, ni redes publicitarias). El servidor de «Lo que pagué» funciona en Cloudflare.

## Menores de edad
La app no recopila datos de nadie, incluidos menores de edad.

## Cambios
Si esta política cambia, se actualizará la fecha de arriba en este documento.

## Contacto
hola@qwat.cl
