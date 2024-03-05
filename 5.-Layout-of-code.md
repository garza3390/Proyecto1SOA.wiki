### At the Principal Folder:
1. The file requirements.txt describes all the libraries needed to install to run the project.
2. The file README.md provides a general description of the project.
3. The folder SOAP1 contains the overall project code.
### Inside the SOAP1 folder:
1. The file db.sqlite3 describes internal database configuration.
2. The file manage.py describes commands to interact with DJANGO such as starting the server.
3. The folder OpenApi contains Open API documentation.
4. The folder SOAP1 contains general configurations for the DJANGO server.
5. The folder RecService contains API configurations.
### Inside the SOAP1/SOAP1 folder:
1. The file asgi.py describes the ASGI entry point for the application. ASGI (Asynchronous Server Gateway Interface) is a necessary specification of DJANGO.
2. The file wsgi.py describes the WSGI entry point for the application. WSGI (Python Web Server Gateway Interface) is a necessary specification of DJANGO.
3. The file settings.py describes the configuration of all Django project options.
4. The file urls.py describes how URLs are mapped to views of the application.
### Inside the SOAP1/RecService folder:
1. The file apps.py describes the application configuration, such as the application name and additional settings.
2. The file urls.py describes specific URLs of the application.
3. The file views.py describes handling responses to requests to the API.
### Inside the SOAP1/OpenApi folder:
1. The file openApiServices.json describes in API format the endpoints that can be used.