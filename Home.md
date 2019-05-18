# EVREN DRIVER

**Lenguaje manejado.**     ![90+%]( https://img.shields.io/github/languages/top/k26duran/ProyectoARSW.svg?style=for-the-badge&colorB=red)

![GitHub last commit](https://img.shields.io/github/last-commit/k26duran/ProyectoARSW.svg?style=for-the-badge)

###### Integrantes
- [Karen Paola Duran](https://github.com/k26duran)
- [John David Ibañez](https://github.com/CrkJohn)
- [Juan Camilo Velandia](https://github.com/jcamilovelandiab)
------------

*EVREN DRIVER* es una aplicación que presta el servicio de transporte y en la que opera en tiempo real, consiste en que los usuarios eligen un origen y destino, y podrán ofrecer a los conductores el monto de dinero que considera que vale una carrera de transporte, los conductores consideran la oferta y pueden aceptar el viaje o hacer una contraoferta al usuario, la aplicación básicamente consiste en regatear los precios de una carrera de transporte público, esto con el fin de que los usuarios tengan un buen viaje de transporte a un precio justo.

Cada usuario y conductor de transporte tienen una calificación según, el comportamiento que tienen, el usuario califica al conductor después de haber realizado el viaje, y puede realizar comentarios sobre la calidad del servicio que prestó el conductor; lo mismo puede hacer el conductor con el usuario, califica el comportamiento que tuvo el usuario durante el viaje.

Cuándo el usuario y el conductor lleguen a un acuerdo con el valor de la carrera, el usuario y el conductor podrán interactuar a través de chat o llamada para facilitar la comunicación entre ambos, también el usuario podrá ver en tiempo real la ubicación de su conductor, y el tiempo estimado de llegada del conductor.

# Arquitectura y diseño detallado. 


## Modelo de clases.

![](https://github.com/k26duran/ProyectoARSW/blob/master/img/modeloClases.png)

## Modelo de bases de datos

![](https://github.com/k26duran/ProyectoARSW/blob/master/img/diagram.png)

## Modelo de componentes

![](https://github.com/k26duran/ProyectoARSW/blob/master/img/DiagramaComponentes.PNG)

## Modelo de despliegue
![](https://github.com/k26duran/ProyectoARSW/blob/master/img/diagramaDespliegue.PNG)

## 

## Deploy backend Heroku 
[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.png)](https://backarsw.herokuapp.com/)

[backarsw.herokuapp.com](https://backarsw.herokuapp.com/)

### Servicios soportados para consumir

[Controller Pasajeros](https://github.com/k26duran/ProyectoARSW/blob/master/src/main/java/edu/eci/arsw/evern/controller/PasajeroController.java)

[Controller Conductor](https://github.com/k26duran/ProyectoARSW/blob/master/src/main/java/edu/eci/arsw/evern/controller/ConductorController.java)

#### Metodos soportados para un viaje

RequestMapping :  "v1/viajes"

```java
        @RequestMapping(method = RequestMethod.GET)
	public ResponseEntity<?> list() {
		try {
			return new ResponseEntity<>(viajeServices.list(),HttpStatus.OK);
		} catch (Exception e) {
			return new ResponseEntity<>(e.getStackTrace(), HttpStatus.INTERNAL_SERVER_ERROR);
		}
	}

	@PostMapping("/saveViaje")
	public ResponseEntity<?>  create(@RequestBody Viaje viaje) {
		try {
			return new ResponseEntity<>(viajeServices.create(viaje), HttpStatus.CREATED);
		} catch (Exception e) {
			return new ResponseEntity<>(e.getStackTrace(), HttpStatus.INTERNAL_SERVER_ERROR);
		}
	}
```

### Support browsers
#### Mobile 

![](https://github.com/k26duran/ProyectoARSW/blob/master/img/bootstrap4SupportMobile.PNG)

#### Explorer

![](https://github.com/k26duran/ProyectoARSW/blob/master/img/bootstrap4SupportExplorer.PNG)



