Papeos es un proyecto personal que consiste en una aplicación Web para llevar los planes semanales de comidas y cenas de una casa. Permite crear un inventario de platos con sus respectivos ingredientes para poder ofrecer diversas sugerencias para cada día de la semana.

La aplicación consta de 3 módulos orquestados mediante Docker Compose:
- base de datos relacional
- backend Java Spring Boot
- frontend HTML y JavaScript

# Base de datos
Modelo relacional diseñado a mano e implementado mediante HeidiSQL para MariaDB. Se despliega con Docker y los datos persisten guardando el volumen de datos en el host.

# Backend
API REST Java (21) realizada con Spring MVC sobre Spring Boot 4.0. Se despliega conjuntamente con la base de datos mediante Docker Compose. Accede a los datos mediante JPA. Usa Lombok y records para reducir código boilerplate. Se usa JUnit para los test de integración, para los cuales la BD se replica en memoria gracias a H2. 
Se ha utilizado GenAI (GitHub Copilot) para las sugerencias inline en los IDEs de desarrollo (Eclipse y Visual Studio Code), la implementación completa de algunas funcionalidades repetitivas de la API o que no habían sido previstas inicialmente, y también en la ampliación de la batería de tests.

# Frontend
HTML y JavaScript puros generados de forma íntegra con GenAI (GitHub Copilot) en base a un diseño manual documentado como lista de especificaciones funcionales, pautas sobre la organización del código e indicaciones con el estilo visual a seguir. Las iteraciones de diseño y correcciones de bugs han seguido siendo llevadas a cabo por el agente de IA mediante prompts y validaciones manuales.
