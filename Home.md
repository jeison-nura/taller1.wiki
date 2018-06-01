Welcome to the entrega1 wiki!

diagrama entidad-relacion
![mapa](https://github.com/jeison-nura/taller1/blob/master/mapa.jpg)
Para el desarrollo de la aplicación web:

* Se creó un proyecto Malven
* Se usó un servidor de aplicaciones GlassFish 4.1, con la base de datos que ofrece Netbeans
* Las entidades estan todas en un solo paquete (co.edu.konrad.cadenahotelera.entities),
y en otro paquete adicional (co.edu.konrad.cadenahotelera.persistence) se encuentran las Persistencias,
las cuales tienen una PU (PERSISTENCE UNIT) llamada "reservasPU"


* El modelo aplicado al desarollo de la aplicacion es el MODELO VISTA CONTROLADOR.

**Link para acceder al flujo de navegación ****

https://balsamiq.cloud/s1hxoqq/pxt32g1/r2278


los DTO

convierten una entidad a un dto, esto significa de los DTO consumen
la entidad y estos DTO son usado para hacer un mapeo de la entidad consumida


los Logic 

los logic son la parte logica que funciona para crear actualizar o eliminar
elementos de las entidades, son los encargados de injectar el codigo 
en la persistencia de las entidades

Servicios REST

son los mediadores entre el vista y modelo llamados controladores
estos servicios se consumen en 4 elementos GET PUT DELETE POST 
estos saben que esta pidiendo la vista y se lo comunica a la logica
para que esta envie los datos que el usuario desea

Usamos como Framework Jquery 
nuestro modelo es simple un navbar que nos permite comunicarnos entre
las paginas html, mostrando elementos principales de nuestro modelo
y la pagina principal se muestra los hoteles ya que el proyecto conciste
en una cadena hotelera.