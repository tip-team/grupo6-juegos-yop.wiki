## Que es Juegos Yop

Juegos Yop es una empresa que realizan juguetes por medio de roto moldeado plástico.

## Presentación  
Link a la [presentación.](https://www.powtoon.com/online-presentation/fuX3XpXbtLi/juegos-yop/?mode=movie)  

---

## Necesidad

La empresa necesita una web en la cual los futuros clientes puedan adquirir sus productos. 

---

## Objetivo

El objetivo es crear una web para que los clientes puedan adquirir los productos de manera online. 

## Entrega 1

blavvlabla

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
falta agregar los nuevos

**Persistencia**: Se decide utilizar bases de datos relacionales y para el proyecto se utiliza postgres.

### Diagrama de casos de uso
![](https://i.ibb.co/vvTRQkN/Casos-De-Uso-2.png)