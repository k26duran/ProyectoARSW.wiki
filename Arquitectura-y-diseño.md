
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



