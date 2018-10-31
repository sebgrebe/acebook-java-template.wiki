# Notes on authentication in springboot 

[Example](https://hellokoding.com/registration-and-login-example-with-spring-security-spring-boot-spring-data-jpa-hsql-jsp/) 

## Databases
- set up databases
  - need a user database
  - need to expand the posts database so that it has a foreign key to the user database, indicating who posted it 
- Implementation
  - set up user model (see example) 
  - modify posts database so that it includes foreign key to user database 
- Question: What sort of relationship? Not many-to-many. One (user) to many (posts). What is the database setup with springboot for that? 

## Authentication
- Add signup functionality to users model 
- Add login functionality to users model
- Implementation 
  - for both functionalities, we need findByUsername function, which can be added in UserRepository (see Spring Data JPA Repositories in example)
  - there is a spring interface for user authentication: see Spring Security's UserDetailsService in example. I don't think we need the "Granted Authorities" stuff as it is about roles
  - For signup, see "User Service" in example). Again, ignore anything involving "roles"
  - Controller: we can ignore the validation bit for now. Login ("Registration") is handled in UserController in example under ```@RequestMapping(value = "/registration", method = RequestMethod.POST)```