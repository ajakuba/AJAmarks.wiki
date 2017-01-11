Welcome to the AJAmarks wiki!



#1 day 11.01.2017
Tasks:1. 
* Account on [github](https://github.com/ajakuba/AJAmarks), create repository
2. .gitigonre
3. Installing new version of Intellij IDEA, configure
4. First task was to established database and first few class that show that projetc works - some data save in database
5. Dependencies:
    5.1. spring-context -> (AnnotationConfigApplicationContext.class, Annotations, MessageSource.class, ResourceBundleMessageSource.class, PropertyOverrideConfigurer.class, ClassPathResource.class)
    5.2. spring-orm -> (HibernateJpaVendorAdapter.class, LocalContainerEntityManagerFactoryBean.class, DriverManagerDataSource.class (it is from dependency spring-jdbc, but spring-orm contains spring-jdb so it is not neccesary to implement it separately)
    5.3. mysql-connector-java -> used for driver to this database
    5.4. hsqldb -> used for driver to this database
    5.5. hibernate-core -> to implement ORM, used to annotate entity, it works with spring orm
6. Nice features
    6.1 PropertyOverrideConfigurer - simplifies creatin beans because instead of seting some properties e.g Datasource, HibernateJPAVendorAdapter avrything is set to propertu files in respource directory, you dont need class variables to provide values from properties file. Property file has to be settled in an convention first out put class name next variable of thic class and next =value e.g: hibernateJpaVendorAdapter.showSql=true. So to change database you have to change the value in PropertyOverrideConfigurer bean just puting a proper file into path.




