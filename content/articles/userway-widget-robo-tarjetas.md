---
title: UserWay: un widget usado para robar tarjetas
date: 2026-12-21
summary: Un ataque modificó el widget de accesibilidad UserWay para cargar código malicioso. Comprueba si tu web lo utiliza y qué revisar.
---

Un ataque detectado el 17 de diciembre modificó el archivo principal del widget de accesibilidad **UserWay** para cargar un segundo programa controlado por atacantes. Ese código podía desplegar un sistema de robo de tarjetas en comercios seleccionados. La investigación se actualizó el 20 de diciembre Ars Technica también recogió el caso en su análisis de ataques a comercios; el widget sigue fuera de línea según el [estado oficial](https://status.userway.org/).

- **A quién afecta:** webs que cargaban el widget de UserWay, especialmente tiendas y páginas con formularios de pago.
- **Qué conviene saber:** utilizar UserWay no demuestra que se robaran datos, pero obliga a comprobar qué versión se sirvió y durante cuánto tiempo.
- **Qué hacer:** revisar el widget, sus archivos externos, los registros históricos y las operaciones de pago durante el periodo de exposición.

## Qué ocurrió con el widget de UserWay

UserWay ofrece controles de accesibilidad —como ajustes de contraste, tamaño de texto y navegación— mediante un archivo JavaScript.

[Scott Helme, investigador de Report URI](https://report-uri.ghost.io/magecart-supply-chain-attack-userway-accessibility-widget/), detectó que el archivo principal servido desde `cdn.userway.org/widget.js` había sido modificado. La nueva versión añadía una llamada a otro archivo alojado en Amazon S3, bajo el nombre `userway-static.s3.amazonaws.com`. Ese segundo archivo podía cargar código malicioso y comunicarse con un servidor controlado por los atacantes.

La modificación se observó el **17 de diciembre a las 03:37 UTC** y los primeros rastreos recibieron la versión alterada a las 03:46. Report URI recuperó diez programas preparados para páginas de pago concretas. [Reflectiz](https://www.reflectiz.com/blog/userway-widget-compromised-webrtc-skimmer/), en un análisis independiente actualizado el 20 de diciembre, observó que la lista de dominios objetivo creció de nueve a dieciséis durante el día.

## Qué datos podían quedar expuestos

El código estaba diseñado para ejecutarse dentro del navegador del comprador. En comercios seleccionados podía leer los datos introducidos en el formulario de pago: número de tarjeta, caducidad y código de seguridad, además de datos de contacto o facturación según el formulario.

Para enviar la información utilizaba **WebRTC**, una tecnología usada en videollamadas y comunicaciones en tiempo real desde el navegador. En este caso abría un canal de datos que no aparece como una petición web convencional. Por eso, revisar únicamente las solicitudes HTTP habituales o confiar en que el candado HTTPS está activo no basta para descartar este tipo de ataque.

Exposición no significa robo confirmado. Report URI demostró en pruebas que el código podía transmitir datos de prueba, pero no publicó una cifra de tarjetas reales sustraídas. Reflectiz tampoco confirmó robos ni el número de webs afectadas. Las estimaciones de instalaciones describen el uso de UserWay, no cuántas recibieron el archivo alterado.

## Qué ha hecho UserWay y cuál es la situación

La [página oficial de estado de UserWay](https://status.userway.org/) publicó el 17 de diciembre un aviso indicando que el widget quedaba temporalmente fuera de servicio en todos los sitios. En la consulta del 21 de diciembre a las 07:13 UTC seguía figurando como no disponible. El aviso no explica la causa.

Report URI observó que el archivo volvió a una copia limpia el 17 de diciembre a las 14:34 UTC. Reflectiz indicó que el archivo externo malicioso se sirvió de forma intermitente hasta aproximadamente las 14:45 y que la referencia seguía apareciendo en al menos una web monitorizada hasta las 16:36. No es una contradicción: son archivos distintos y las cachés pueden conservar copias tras restaurar el archivo principal.

## Qué debería hacer una empresa con una web

Si tu web utiliza UserWay, pide a quien la mantiene que confirme si cargó `cdn.userway.org/widget.js` el 17 de diciembre y si solicitó `userway-static.s3.amazonaws.com/widget.js`. No basta con abrir la página hoy: hay que revisar registros, versiones y cachés del CDN.

Si hubo exposición, el proveedor debe conservar evidencias, retirar referencias al recurso malicioso, comprobar que el widget solo vuelve a activarse cuando UserWay confirme su recuperación y revisar las páginas de pago. Si pudieron tratarse datos personales o de tarjetas, debe valorar la respuesta a incidentes, contactar con el proveedor de pagos y analizar las obligaciones de notificación aplicables.

Aunque no utilices UserWay, la lección sirve para cualquier web: herramientas de accesibilidad, analítica, publicidad, chat y consentimiento ejecutan código externo que puede cambiar sin que publiques una nueva versión. Conviene mantener un inventario de scripts, limitar los que se cargan durante la compra y comprobar cambios inesperados. Una política CSP puede bloquear algunos dominios y llamadas HTTPS, pero no controla directamente el canal de datos WebRTC; no es una protección completa.

Los compradores no tienen que instalar nada ni actualizar su navegador por este incidente. Si una tienda les comunica que su formulario pudo estar expuesto, deben vigilar los movimientos de la tarjeta y contactar con su banco ante cualquier operación desconocida.

## La seguridad también depende de los proveedores externos

En JGWEB ya hemos explicado otros riesgos para webs de negocio: la [vulnerabilidad de WP Rocket en WordPress](cve-2026-125812-wp-rocket), la [brecha de datos de Cleverbridge](brecha-cleverbridge-tarjetas) y el [fallo crítico de Drupal](cve-2026-132165-drupal). Mantener una web segura exige revisar tanto la plataforma principal como los servicios que se integran en ella.

Si tu tienda utiliza UserWay o carga herramientas externas en el proceso de compra, [contacta con JGWEB](../../pages/contacto) para revisar los scripts, el checkout y las medidas de seguridad de tu web.

— José Manuel
