# API RESTful - Proyecto Semestral Fullstack Jordan A. Moreno Sanchez.

Este proyecto es una API RESTful desarrollada con Java y Spring Boot que implementa una arquitectura por capas (Controller, Service, Repository) para la gestión de entidades del negocio. Los datos se manejan mediante persistencia en memoria.

## Tecnologías Utilizadas
* **Java:** Lenguaje principal.
* **Spring Boot:** Framework para la creación de la API REST.
* **Maven:** Gestor de dependencias.
* **Lombok:** Librería para reducir el código boilerplate (Getters, Setters, Constructores).

## Arquitectura del Proyecto (CSR)
El proyecto sigue el patrón de diseño estructurado en tres capas principales:
1. **Controllers:** Exponen los endpoints REST y gestionan las solicitudes HTTP, incluyendo la configuración de CORS.
2. **Services:** Contienen toda la lógica de negocio y validaciones antes de interactuar con los datos.
3. **Repositories:** Gestionan el acceso y almacenamiento de los datos a través de listas en memoria.

## Endpoints Principales (CRUD)
Cada entidad del proyecto cuenta con los siguientes endpoints funcionales:
* `GET /api/{entidad}` - Lista todos los registros.
* `GET /api/{entidad}/{id}` - Obtiene un registro específico por su ID.
* `POST /api/{entidad}` - Crea un nuevo registro.
* `PUT /api/{entidad}/{id}` - Actualiza un registro existente.
* `DELETE /api/{entidad}/{id}` - Elimina un registro del sistema.

## Ejecución del Proyecto
1. Abrir el proyecto en el IDE NetBeans.
2. Esperar a que Maven descargue las dependencias necesarias.
3. Ejecutar la clase principal que contiene la anotación `@SpringBootApplication`.
4. La API estará disponible localmente para realizar pruebas mediante Postman.
