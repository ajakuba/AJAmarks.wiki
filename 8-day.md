##Tasks: 
* Implementing SLF4j/logback
    - I prepared 4 files (appenders) each for one of 4 service to log info from Impl classes
    - for this appenders there is one logger with additivity false if about root level logger
    - 5 appended for debug layer is STDOUT type and used by root logger
* I prepared configuration which allows to run separately integration tests 
    - mvn integration-test (only Integration tests are invoked)
    - mvn test (Integration adn unit test are invoked)
    - I had to resign from TestNG cause after conf. surefire plugin there was sth. wrong with tests. I skiped to JUnit.

##Dependencies:
* slf4j-api, logback-classic, logback-core - all used to configure logging system

##Nice features
* adding new Source Directory to maven build allowed me to put and invoke Integration tests from another (after main and test) source root 