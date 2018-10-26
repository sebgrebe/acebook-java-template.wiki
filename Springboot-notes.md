* Walkthrough for setting up spring-boot app with CRUDRepository: https://spring.io/guides/gs/accessing-data-jpa/  
  * In order to get it work, I had to replace the dependencies in pom.xml with the dependencies in acebook-template

* Database configuration 
  * Happens in the files application.properties and application-dev.properties in the resources folder. 
  * In application.properties you can set things such as the base-path (for example /api) or the type of databse (postgres)
  * In application-dev.properties you set the path to the database (for example: localhost:5432/acebook_springboot_development)
  * For production, we'd need to create application-prod.properties and set path to a live database