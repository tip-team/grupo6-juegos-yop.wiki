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

## Entrega 2

En esta entrega se suman las funcionalidades de Frontend para la administración de productos y ventas.

### Arquitectura

La arquitectura utilizada es frontend-backend.

### Tecnologías utilizadas

__Frontend__: Se desarrollo una aplicación utilizando Angular 7, Angular Material y Express para el servidor web.

__Backend__: Se desarrollo una aplicación utilizando Java 8, Spring Boot y Jersey. La misma otorga servicios via API en http://localhost:8080/api.

__Servicios API__:

DATA:  
```js
producto = { 
  "id": i,
  "nombre": n, 
  "precio": p,
  "imagen": i, 
  "habilitado": h;
}

pago = { 
  "idCompra": i, 
  "nombreProducto": n, 
  "monto": m, 
  "montoRecibido": r, 
  "estadoDePago": e,
  "fecha": f, 
  "email": e 
}
```


| Method |             URL            |                                Response / Request                      |
|:------:|:--------------------------:|:----------------------------------------------------------------------:|
| GET    | api/productos              | { "producto": producto }                                               |
| GET    | api/productos/{id}         | { "producto": producto }                                               |
| PUT    | api/productos/{id}         | { "producto": producto }                                               |
| POST   | api/productos              | { "producto": producto }                                               |
| DELETE | api/productos/{id}         |                                                                        |
| GET    | api/mp/obtenerUrlPago      | { "id": i, "email": e}                                                 |
| POST   | auth/token                 | { "username": username, "password ": password }                        |
| POST   | api/mp/notifications       | { "id": i, "type": t}                                                  |
| GET    | api/pagos                  | { "pago": pago }                                                       |

**Persistencia**: Se decide utilizar bases de datos relacionales y para el proyecto se utiliza postgres.

### Diagrama de casos de uso
![](https://i.ibb.co/gMvs426/Casos-De-Uso-2-1-1.png)