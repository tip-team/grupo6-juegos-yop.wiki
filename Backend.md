## Tecnologías utilizadas

* **Gestión y construcción del proyecto**: _MAVEN_
* **Lenguaje de programación**: _JAVA 8_
* **Inversión de control e inyección de dependencias**: _SPRING BOOT_
* **Persistencia de datos**: _PostgreSQL_
* **Servicios REST**: _JERSEY_
* **Servicio de envío de email**: _Sendgrid_
* **Gateway de pago**: _Mercado Pago_

## Instalación del entorno
Realizar un git clone del proyecto [https://github.com/tip-team/grupo6-juegos-yop-backend](https://github.com/tip-team/grupo6-juegos-yop-backend).

Luego debe agregar las siguientes variables de entorno:
* **JUEGOS_YOP_DATASOURCE_PASSWORD**: _(contraseña de la base de datos)_
* **JUEGOS_YOP_DATASOURCE_URL**: _(dirección de la base de datos. Ej: jdbc:postgres://... )_
* **JUEGOS_YOP_DATASOURCE_USERNAME**: _(nombre de usuario de la base de datos)_
* **JUEGOS_YOP_EMAIL**: _(dirección de correo electrónico del administrador)_
* **JUEGOS_YOP_EMAIL_API_KEY**: _(api key de la cuenta de sendgrid)_
* **JUEGOS_YOP_FRONTEND_HOME**: _(dirección de la página inicial)_
* **JUEGOS_YOP_MERCADOPAGO_ACCESS_TOKEN**: _(api key de mercado pago)_
* **JUEGOS_YOP_NOTIFICATION_ENDPOINT**: _(endpoint en el cual la aplicación recibe las notificaciones de mercado pago)_
* **JUEGOS_YOP_SECRET_TOKEN**: _(secret key de jwt)_

Para finalizar se debe realizar el build del proyecto y luego correr el archivo Application que se encuentra en _**src/main/java**_ en el paquete _**ar.edu.unq.tip.grupo6.app**_.
