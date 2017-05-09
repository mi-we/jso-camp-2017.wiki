Welcome to the jso-camp-2017 wiki!



a spring-boot configurationn example for a h2 database: application-defaults.propoerties

--# this property causes spring data to execute the following sql scripts startup
--# - schema-h2.sql
--# - data-h2.sql
spring.datasource.platform=h2

--# enable the h2 console
spring.h2.console.enabled=true
spring.datasource.url=jdbc:h2:mem:testdb;MODE=Oracle;DB_CLOSE_ON_EXIT=FALSE;
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.generate-ddl=true

spring.jpa.hibernate.use-new-id-generator-mappings=false



