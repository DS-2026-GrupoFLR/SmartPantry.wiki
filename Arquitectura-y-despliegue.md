Elegimos una arquitectura monolítica en capas con ABP:  
Un solo paquete y un solo repo: Todo el código del backend vive en un único repositorio de GitHub y se sube/despliega al servidor todo junto en un solo paquete.   
El proyecto está dividido lógicamente en cuatro partes:
Angular: Es la pantalla (el frontend) donde el usuario hace clic y ve los datos. 
HttpApi/Host: Es la puerta de entrada al backend; recibe los pedidos de Angular mediante la API REST.  
Application: Es el organizador; recibe la orden del controller y coordina los pasos a seguir.  
Domain: Es el cerebro del sistema; acá están los productos, las fechas de vencimiento y la lógica del negocio.  
EntityFrameworkCore: Es el encargado de guardar y leer los datos en SQL Server y consultar a Open Food Facts.  
Sin microservicios: No hay varios programas o servidores independientes corriendo por separado; es un solo bloque monolítico.  

Ventaja principal: Es más fácil de programar, probar en las compus del grupo y desplegar durante la cursada.  
Riesgo principal: Como todo está en el mismo proyecto, si no somos ordenados nos podemos pisar mezclando cosas de la base de datos dentro de la pantalla o viceversa (acoplamiento).
<img width="736" height="452" alt="Deployment_Diagram0" src="https://github.com/user-attachments/assets/2f899260-d355-4fce-8465-4a8970393bfa" />
<img width="718" height="828" alt="ClassDiagram_000" src="https://github.com/user-attachments/assets/78935123-7494-4300-8c85-ea8fb5d8d9cf" />
