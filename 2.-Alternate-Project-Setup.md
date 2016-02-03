Below is an alternate (slightly better) way to setup Maven Spring MVC Multi Module project.

- Setup the parent POM project the usual way
- To create a new Spring Web module, use the new project creation wizard and choose Spring Legacy--> Spring Web Maven (instead of Maven Module). Be sure to choose the location (on the file system) as inside the already created parent POM project folder. Once this project is created, go to the parent POM and under modules add the new module. While doing so, select the check box to update the child/modules pom file.

Thats it. This way a lot of Spring related dependency and project natures are already taken care of.

Bonus Tip: If you need to change the compiler settings (JRE version), instead of changing it in the Project Facets, we can directly change it under Build Path. Under Libraries, just double click on the JRE System Library and select the right one.