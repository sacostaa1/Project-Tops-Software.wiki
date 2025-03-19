# Reglas de programación

## Controladores
Cada controlador deberá manejar únicamente la lógica de su entidad y no de otra.
* Uso de DTOs: No exponer las entidades directamente sino usar DTOs para estructurar el conjunto de datos que vamos a enviar.
* Convenciones REST:
- GET /entity/{id} → Obtener recurso por Id
- POST /entity → Crear nuevo recurso
- PUT /entity/{id} → Actualizar recurso
- DELETE /entity/{id} → Eliminar recurso
* Validaciones en los endpoints: Usar @Valid para validar los datos de entrada en los métodos @RequestBody.
* Captura de excepciones: Usar @ControllerAdvice para manejar errores y devolver respuestas adecuadas.
* Uso de ResponseEntity: Para devolver las respuestas adecuadas con el estado HTTP.

## Servicios
* Capa media: No incluir la lógica de negocio ni en los controladores ni en los repositorios.
* Métodos claros y reutilizables: Cada servicio debe realizar bien un cometido único y definido.
* Uso de interfaces: Usar interfaces para definir los métodos de servicio y permitir posibles cambios en el futuro.


## Repositorios
* Extendiendo JpaRepository: para sacar ventaja de las funcionalidades CRUD de Spring Data JPA.
* Métodos concretos: hacer uso de consultas derivadas (findByUserId, findByCarId, etc.) o de anotaciones @Query.
* Esquema sin lógica de negocio: sólo acceder a la base de datos, la lógica va en los servicios.

## Vistas o plantillas (Thymeleaf)
* Dividir responsabilidades: mantener limpias las plantillas Thymeleaf sin lógica innecesaria.
* Usar fragmentos: reutilizar el código repetido en th:fragment, cabeceras, pie de página y menús.
* Validación en el frontend: implementar th:if, th:each, th:value, etc. Mejorar la presentación de datos.
