# Table of contents
1. [Overview](#overview)
2. [Models@RT](#modelsrt)
3. [Context@RT](#contextrt)
4. [tirol.comeandgo@RT](#tirolcomeandgort)
 1. [tirol.comeandgo.frontend@RT](#tirolcomeandgofrontendrt)
 2. [tirol.comeandgo.business@RT](#tirolcomeandgobusinessrt)
 3. [tirol.comeandgo.infrastructure@RT](#tirolcomeandgoinfrastructurert)
5. [Deployment@DT](#deploymentdt)
6. [Technologies@RT](#technologiesrt)
7. [Technologies@DT](#technologiesdt)

# Overview
This is an overview diagram. It shows all other diagrams @ different timings:
1. Context - Is it a diagram for our system, or does it also show external systems
2. Devtime / Runtime - Shows the diagram a system at development time (files of classes etc.) or does it show the system in runtime (ex. instances of classes)
<br><br>
![aces.design](/uploads/c958674b9f51cfec37907f22d98b2082/aces.design.jpg)
<br><br>

# Models@RT
This diagram shows our domain objects (or models) -> those classes are also saved into our database. <br>
<We decided not to create a ER Diagram, because we use an OR-Mapper and so a class diagram is better.
<br><br>
![Models_RT](/uploads/f80862a8bf09463b3b27f132af8bdd70/Models_RT.jpg)
<br><br>

# Context@RT
This diagram shows our system and all actors of the system.
<br><br>
![Context_RT](/uploads/7ba47a98e86a5792da24fce737415091/Context_RT.jpg)
<br><br>

# tirol.comeandgo@RT
Here you can see the general architecture. The software is separated into 3 logical layers and one cross cutting layer.<br>
The layers are described in detail in the following sections.
<br><br>
![tirol.comeandgo_RT](/uploads/7a07c28454e71f670e36b10f0e1fa003/tirol.comeandgo_RT.jpg)
<br><br>

## tirol.comeandgo.frontend@RT
This layer is responsible for:
1. Data representation
2. Client Side Validation (AND ONLY CLIENT SIDE)
3. Convert user input to business layer objects

This layer is NOT responsible for:
1. Validation
2. Any business logic
<br><br>
![tirol.comeandgo.frontend_RT](/uploads/03c5102a68ba61651cfafe561144fc73/tirol.comeandgo.frontend_RT.jpg)

<br><br>

## tirol.comeandgo.business@RT
This layer is encapsulated from every external system. So it is very easy, to write unit tests using mocks. 

The Business layer is responsible for:
1. Validate input of upper layer (at this time it is only the frontend layer, later it could be an app etc.)
2. Control and execute the called use case
3. Trigger infrastructure to save data
4. Transaction Handling
5. Exception Handling - Doing exception handling and transaction handling is advantageous, because if an exception occurs, you can do different things: You always know the use case at this level and so you can decide to do a rollback and display an error, or to retry it 2 or 3 times etc. This could not be done in our Infrastructure layer, because it has no information about the current use case (and should not have this information).

This layer is NOT responsible for:
1. Save data into database
2. Data representation

Important note for developer: Every component, which offers an external interface MUST hide all other classes behind a facade.
<br><br>
![tirol.comeandgo.business_RT](/uploads/eaf6b4a296be4145d0672aa3d2edda8f/tirol.comeandgo.business_RT.jpg)
<br><br>

## tirol.comeandgo.infrastructure@RT
This layer is responsible for:
1. Create database schema if it does not exist
2. Migrate database schema if version is too old for our domain
3. Insert initial data (default admin)
4. Create, Read, Update and Delete methods for all domain models

This layer is NOT responsible for:
1. Transaction Handling
2. Exception Handling
<br><br>
![tirol.comeandgo.infrastructure_RT](/uploads/2b797ab3fabbe058f3da2504529f97df/tirol.comeandgo.infrastructure_RT.jpg)
<br><br>

# Deployment@DT
This diagram shows, how the application is deployed onto servers. This flow will be triggered after every git push. 
<br><br>
![Deployment_DT](/uploads/9660c8929da8ab1f65887e2fd125fbf4/Deployment_DT.jpg)
<br><br>

# Technologies@RT
This diagram shows technologies, which will be used by Come & Go at runtime.
<br><br>
![Technologies_RT](/uploads/f7d12c48a1a5e67bb7cce4cde605dcb5/Technologies_RT.jpg)
<br><br>

# Technologies@DT
This diagram shows all techologies, which are used @DevTime (for example from architects, developers etc.)
<br><br>
![Technologies_DT](/uploads/bcda8315999180778e1efa4330313708/Technologies_DT.jpg)
<br><br>


