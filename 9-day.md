##Tasks: 
* Implementing SpringMVC
    - Spring MVC configuration: WebAppConfiguration.class, WebAppInitializer.class
    - MarkController - REST API ready
    - Simple jsp page index.jsp, entry.jsp
* Spiting maven project to one parent and two child modules: AJAmarksServer and AJAmarksWeb

##Dependencies:
* spring-webmvc, javax.servlet-api, to create create RESTful service
* jackson-databind, jackson-annotations - to prepare JSON's equivalent of entity for use by other applications 

##Nice features
* implementing own Serializers which extends JsonSerializer it allows me to avoid looping between objects and stackoverflow when getting jsons eg: @JsonSerialize(using = ClassroomSerializer.class) on Classroom.class