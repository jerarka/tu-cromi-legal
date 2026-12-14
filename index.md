---
layout: default
title: Política de Privacidad — Tu Cromi
---

# Política de Privacidad — Tu Cromi

**Última actualización:** 5 de diciembre de 2026
**Vigente desde:** 5 de diciembre de 2026

Tu Cromi es una aplicación de transporte público para Santa Cruz de la Sierra,
Bolivia, desarrollada por Gerald Avalos. Esta política explica qué información
trata la aplicación y cómo lo hace.

En resumen: **Tu Cromi no tiene cuentas de usuario y no almacena información tuya
en ningún servidor propio.** La aplicación funciona sin conexión: el paquete de
datos de transporte y un plano de la ciudad viajan dentro de la aplicación. Todo
lo que guarda permanece en tu dispositivo: ese paquete, hasta cinco viajes
recientes y, si los creas, hasta diez lugares que nombres tú mismo (como «Casa»
o «Trabajo»). Todos se pueden borrar desde la propia aplicación.

Hay dos excepciones, y las dos están a la vista. La primera: cuando escribes el
nombre de un lugar, eliges un punto en el mapa, o abres una ubicación que otra
aplicación comparte con Tu Cromi, ese texto o esa coordenada se envían a un
servicio público de mapas (OpenStreetMap) para traducirlo en una dirección. La
segunda: cuando hay conexión, el mapa se dibuja con teselas de ese mismo servicio
público, de modo que las peticiones describen qué zona de la ciudad estás mirando
mientras te desplazas por el plano. Ninguna de las dos está vinculada a tu
identidad y la aplicación no guarda las respuestas. El detalle completo está en
la sección «Servicios de mapas».

---

## 1. Información que NO recopilamos

Tu Cromi no recopila ni almacena, en ningún servidor propio, los siguientes datos:

- Nombre, correo electrónico, teléfono ni documento de identidad.
- Cuentas de usuario, perfiles ni credenciales de acceso.
- Contactos, archivos, calendario, mensajes ni fotografías.
- Identificadores de publicidad ni identificadores de seguimiento.
- Datos de uso, estadísticas ni telemetría.
- Datos de diagnóstico, reportes de fallos ni registros de errores.

Tampoco guardamos un registro ni un historial de tus búsquedas: no almacenamos
qué consultaste, ni cuándo, ni con qué frecuencia. Para ahorrarte escribir el
mismo viaje otra vez, la aplicación guarda en tu dispositivo hasta cinco viajes
recientes como atajos, que puedes borrar cuando quieras desde la propia pantalla
de búsqueda (ver la sección «Información almacenada en tu dispositivo»).

Aparte de esos atajos, tú puedes crear hasta diez **lugares guardados**: le
pones un nombre y un ícono a un punto del mapa (por ejemplo «Casa» o «Trabajo»)
para encontrarlo de un toque la próxima vez. A diferencia de los viajes
recientes, que la aplicación anota sola, un lugar guardado existe únicamente
porque tú lo creaste, y lo borras cuando quieras desde la misma lista. Como el
nombre lo eliges tú, puede identificar una dirección que te importa más de lo que
identificaría una búsqueda; se guarda solo en tu dispositivo y nunca se envía a
nosotros ni a terceros.

El texto que escribes en el buscador de lugares se envía en el momento al servicio
de mapas y no se almacena (ver la sección «Servicios de mapas»); la búsqueda de
rutas se resuelve enteramente en tu dispositivo y no transmite nada.

No utilizamos herramientas de análisis, publicidad, perfilado ni seguimiento de
terceros. La aplicación no contiene anuncios.

La información que sale de tu dispositivo es la descrita en las secciones
«Conexiones a internet» y «Servicios de mapas»: la descarga del paquete de datos,
las peticiones de teselas del mapa y las consultas de direcciones. Ninguna está
vinculada a tu identidad.

## 2. No se requiere cuenta

Tu Cromi no tiene registro, inicio de sesión ni cuentas de usuario. Todas sus
funciones están disponibles sin identificarte de ninguna manera.

## 3. Ubicación

Con tu permiso, la aplicación accede a tu ubicación aproximada o precisa para tres
funciones concretas:

- Mostrar tu posición actual sobre el mapa.
- Calcular la distancia a pie entre tu ubicación y los puntos de subida o bajada
  de las líneas.
- Proponer tu posición actual como punto de origen del viaje.

En las dos primeras, **la ubicación se procesa exclusivamente en tu dispositivo**:
no se guarda en ningún registro de la aplicación.

La tercera es la excepción, y solo ocurre con tu acción explícita. Al pulsar el
botón de ubicación, la aplicación obtiene tu posición y la muestra en el mapa,
pero **todavía no la envía a ningún sitio**. Solo si confirmas ese punto como
origen o destino del viaje, la coordenada se envía al servicio de mapas para
obtener la dirección que aparece escrita en el campo (ver la sección «Servicio de
mapas»). Si no confirmas el punto, tu coordenada no sale del dispositivo.

Puedes usar Tu Cromi sin conceder el permiso de ubicación. En ese caso las
funciones anteriores no estarán disponibles, pero la búsqueda de rutas, los
planos y las líneas funcionan con normalidad.

Puedes revocar el permiso en cualquier momento desde **Ajustes → Aplicaciones →
Tu Cromi → Permisos** en tu dispositivo Android.

## 4. Conexiones a internet

La aplicación está diseñada para funcionar sin conexión: los datos de líneas y un
plano de la ciudad viajan dentro de la propia aplicación. La búsqueda de rutas, el
plano sin conexión y el detalle de cada línea funcionan sin internet.

Con conexión, el mapa puede dibujarse con teselas en línea, que muestran más
detalle y una zona más amplia que el plano incluido. Esa decisión se toma sola al
abrir la aplicación (y al volver a ella tras un rato en segundo plano) y no cambia
mientras el mapa está en pantalla.

Existen tres tipos de conexión de salida. Ninguna ocurre mientras la aplicación
está cerrada: todas se hacen con la aplicación abierta, al abrirla o mientras la
usas.

1. **Paquete de datos.** Al abrir la aplicación y al volver a ella después de un
   rato en segundo plano se consulta un archivo público de metadatos de pocos
   kilobytes en Cloudflare R2, nuestro proveedor de alojamiento, para saber si
   hay una versión más reciente de los datos de transporte. La descarga del
   paquete completo (alrededor de 30 MB) ocurre únicamente cuando aceptas el
   aviso que te ofrece actualizarlos o pulsas **Ajustes → Datos sin conexión →
   Actualizar datos**. Son solicitudes HTTPS para obtener archivos públicos.

2. **Teselas del mapa en línea.** Ocurren mientras mueves o acercas el mapa, y
   una sola petición al abrir la aplicación para comprobar si el servidor de
   mapas responde. Se detallan en la sección «Servicios de mapas».

3. **Consultas de direcciones.** Ocurren mientras usas el buscador de lugares o
   eliges puntos en el mapa. Se detallan en la sección «Servicios de mapas».

Como en cualquier solicitud web, Cloudflare y los servicios de mapas reciben la
dirección IP desde la que se hace la petición, junto con las cabeceras estándar
del protocolo HTTP, y pueden conservarlas en sus registros de servidor según su
propia política de privacidad. No se envía ningún otro dato, y ninguna de estas
conexiones está vinculada a tu identidad.

Ninguna otra función de la aplicación abre conexiones a internet.

## 5. Servicios de mapas (OpenStreetMap)

Tu Cromi usa dos servicios públicos de la **OpenStreetMap Foundation**: las
teselas del mapa y la geocodificación de direcciones.

### Teselas del mapa

Cuando hay conexión, el mapa se dibuja con teselas servidas por
`tile.openstreetmap.org`. Cada tesela corresponde al área que estás mirando en ese
momento, de modo que la secuencia de peticiones describe qué partes de la ciudad
miraste y con qué acercamiento: es una divulgación continua, no una consulta
aislada. Solo se piden las teselas visibles, nunca una descarga completa de la
zona. Con cada petición viajan la dirección IP y las cabeceras estándar del
protocolo HTTP, incluido un identificador de la aplicación (`com.tucromi.app`).
**No se envía tu nombre, tu correo, un identificador de dispositivo ni uno de
seguimiento, y ninguna petición está vinculada a una cuenta, porque no hay
cuentas.**

Las teselas descargadas se guardan en la carpeta de caché del sistema para no
volver a pedirlas (ver la sección «Información almacenada en tu dispositivo»).

### Consultas de direcciones

Para traducir el nombre de un lugar a un punto del mapa, y un punto del mapa a una
dirección legible, Tu Cromi consulta **Nominatim**, un servicio público de
geocodificación de la **OpenStreetMap Foundation**.

La consulta ocurre cuando escribes en el campo de origen o destino o abres una
ubicación que otra aplicación comparte con Tu Cromi (se envía el texto, con
«Santa Cruz de la Sierra, Bolivia» añadido) y cuando eliges un punto en el mapa o
confirmas tu ubicación como origen o destino (se envían la latitud y la
longitud). Se envían además los parámetros técnicos de cualquier petición: formato
de respuesta, límite de resultados, un cuadro delimitador fijo del área de la
ciudad y el identificador `TuCromiApp/1.0`, todo por HTTPS. **No se envía tu
nombre, tu correo, un identificador de dispositivo ni uno de seguimiento, y la
consulta no está vinculada a ninguna cuenta, porque no hay cuentas.**

La respuesta se usa para rellenar un rótulo en pantalla: no se guarda en el
dispositivo ni en ningún servidor propio. La OpenStreetMap Foundation puede
conservar registros de las peticiones según su propia
[política de privacidad](https://osmfoundation.org/wiki/Privacy_Policy).

El plano de la ciudad se genera a partir de datos de OpenStreetMap, se distribuye
dentro de la aplicación y se usa bajo la licencia ODbL
(<https://www.openstreetmap.org/copyright>). Los datos de líneas, recorridos y
puntos de transbordo provienen del operador de transporte y también viajan dentro
de la aplicación.

## 6. Información almacenada en tu dispositivo

La aplicación guarda lo siguiente, únicamente en el almacenamiento interno de tu
dispositivo:

- El paquete de datos de transporte (líneas, recorridos y puntos de transbordo).
- El plano de la ciudad en formato de mapas sin conexión.
- Preferencias locales mínimas, como si ocultaste el aviso de actualización de
  datos o de qué versión del paquete ya se te avisó.
- Una caché de las teselas del mapa en línea, en la carpeta de caché del sistema,
  para no volver a descargarlas. Android puede vaciarla en cualquier momento y se
  elimina al desinstalar la aplicación. No contiene datos personales, aunque las
  teselas guardadas indican qué zonas del mapa se miraron desde este dispositivo.
- Hasta cinco viajes recientes (origen y destino), para repetir una búsqueda sin
  volver a escribirla. No se guardan fechas, ni cuántas veces los usaste, ni
  ningún otro dato de tus búsquedas.
- Hasta diez lugares guardados: el nombre que tú escribiste, un ícono, la
  dirección y la coordenada del punto. No se guardan fechas ni cuántas veces los
  usaste.

Los datos de transporte y las preferencias no contienen datos personales. Los
viajes recientes y los lugares guardados sí pueden señalar lugares que te
importan, como tu casa o tu trabajo: se guardan solo en tu dispositivo, nunca se
envían a nosotros ni a terceros, y puedes borrarlos en cualquier momento desde la
pantalla de búsqueda.

Los lugares guardados se dibujan además como íconos sobre el mapa mientras usas
la aplicación. Eso significa que quien mire la pantalla contigo puede ver que
tienes un lugar marcado con un ícono de casa en ese punto, aunque no abra la
lista. Si eso te incomoda, puedes borrar el lugar.

Todo se elimina por completo al desinstalar la aplicación.

## 7. Menores de edad

Tu Cromi no está dirigida a menores de 13 años y no recopila conscientemente
información de menores, por la sencilla razón de que no guarda información
personal de ningún usuario y no tiene cuentas.

## 8. Permisos que solicita la aplicación

| Permiso | Para qué se usa |
|---------|-----------------|
| Ubicación (aproximada y precisa) | Mostrar tu posición en el mapa, calcular distancias a pie y proponer tu origen. Opcional. Se procesa en el dispositivo, salvo la coordenada que confirmes como origen o destino, que se envía a los servicios de mapas para obtener la dirección. |
| Acceso a internet | Comprobar al abrir la aplicación si hay una versión más reciente del paquete de datos, descargarla cuando tú la aceptas, dibujar el mapa con teselas en línea cuando hay conexión y consultar direcciones en el buscador de lugares. Opcional: sin conexión, el resto de la aplicación sigue funcionando. |
| Estado de la red | Decidir al abrir la aplicación si el mapa se dibuja con teselas en línea o con el plano incluido, y adaptar el comportamiento de la actualización y de las consultas según si hay conexión. |

## 9. Tus derechos y control

Como no guardamos datos personales tuyos en ningún servidor, no existe
información que podamos consultar, corregir, exportar ni eliminar. Puedes ejercer
control total de la siguiente manera:

- **Revocar el permiso de ubicación** desde los ajustes de Android. Las funciones
  de ubicación dejan de estar disponibles y no se envía ninguna coordenada tuya.
  El buscador de lugares seguirá enviando el texto que escribas, como se explica
  en la sección «Servicios de mapas».
- **Borrar los viajes recientes** desde el botón «Recientes» de la pantalla de
  búsqueda, sin desinstalar nada.
- **Borrar un lugar guardado** desde el botón «Mis lugares» de la pantalla de
  búsqueda, sin desinstalar nada, junto con el ícono que lo representa en el mapa.
- **Borrar todos los datos locales** desinstalando la aplicación.
- **Escribirnos** a la dirección de la sección de contacto para cualquier consulta
  sobre el tratamiento de datos.

## 10. Cambios en esta política

Si en el futuro la aplicación incorpora funciones que traten datos personales,
esta política se actualizará antes de que dichas funciones se publiquen, y la
fecha de «última actualización» reflejará el cambio.

## 11. Contacto

Para cualquier consulta sobre esta política o sobre el tratamiento de datos en
Tu Cromi:

**Correo:** avaloss.gerald@gmail.com

**Responsable:** Gerald Avalos — Santa Cruz de la Sierra, Bolivia

---

*Tu Cromi · `com.tucromi.app`*
