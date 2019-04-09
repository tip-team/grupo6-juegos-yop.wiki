## Que es Juegos Yop

Juegos Yop es una empresa que realizan juguetes por medio de roto moldeado plastico.

---

## Necesidad

La empresa necesita una web en la cual los futuros clientes puedan adquirir sus productos. 

---

## Objetivo

El objetivo es crear una web para que los clientes puedan adquirir los productos de manera online. 

## POC

Para la prueba de concepto se presentara una web en heroku desde la cual un cliente encontrara un producto y un botón comprar. Al hacer click en dicho botón sera enviado a procesar el pago en Mercado Pago

### Arquitectura

La arquitectura utilizada es frontend-backend

### Tecnologías utilizadas

Frontend: Se desarrollo un aplicación utilizando Angular 7, Angular Material y Express para el servidor web.

Backend: Se desarrollo un aplicación utilizando Java Spring Boot, la misma otorga servicios via API en http://localhost:8080/api

Servicios API:

| Method | URL | Funcion |
|---|---|---|
| GET | api/mp/obtenerUrlPago?id={number}&titulo={string}&precio={number} | Devuelve un link para realizar un pago |

Persistencia: Por el momento no se cuenta con persistencia.
