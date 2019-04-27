## Que es Juegos Yop

Juegos Yop es una empresa que realizan juguetes por medio de roto moldeado plastico.

## Presentación  
Link a la [presentación.](https://www.powtoon.com/online-presentation/fuX3XpXbtLi/juegos-yop/?mode=movie)  

---

## Necesidad

La empresa necesita una web en la cual los futuros clientes puedan adquirir sus productos. 

---

## Objetivo

El objetivo es crear una web para que los clientes puedan adquirir los productos de manera online. 

## POC

Para la prueba de concepto se presentara una web en heroku desde la cual un cliente encontrará un producto y un botón comprar. Al hacer click en dicho botón sera enviado a procesar el pago en Mercado Pago.

### Arquitectura

La arquitectura utilizada es frontend-backend.

### Tecnologías utilizadas

__Frontend__: Se desarrollo una aplicación utilizando Angular 7, Angular Material y Express para el servidor web.

__Backend__: Se desarrollo una aplicación utilizando Java 8, Spring Boot y Jersey. La misma otorga servicios via API en http://localhost:8080/api.

__Servicios API__:

| Method |             URL            |                                Response                                |
|:------:|:--------------------------:|:----------------------------------------------------------------------:|
|   GET  |        api/productos       | { "id": Integer, "nombre": String, "precio": Float, "imagen": String } |
|   GET  | api/mp/obtenerUrlPago/{id} |                         { "urlPago": string  }                         |

**Persistencia**: Por el momento no se cuenta con persistencia.

### Diagrama de casos de uso
![](https://i.ibb.co/QYrX3gz/Casos-De-Uso-3.png)
