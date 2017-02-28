For this project, we use a fairly basic MEAN.js template. For the new dev who does not know what MEAN is, it is the collection of MongoDB (database), Express (for routing), Angular (for front-end) and Node (for the server side framework). The new developer is encouraged to read https://thinkster.io/tutorials/mean-stack.

The code can be divided up to the client side and the server side, and the middleware in the config folders. The system is configured mainly as follows: server.js in root listens on a port, and when a request comes, it is routed through routes.js in config folder. For either GET or POST HTTP requests, the router redirects it to the necessary controller (found in /server/controllers) associated with the request. For GET requests, the controller returns a HTML page (found in client), and for POST requests, the controller uses functions that manipulate the state of the database.

The database is composed of models (found in /server/controllers), and the database access is done through mongoose package. For a full layout of the models and database architecture used in the project, check [these database tables.](https://github.com/anikard/ECE_inventory_system/blob/master/database_tables.md)

To find out what technologies are in use, check the Technologies Guide.

To see how the project is deployed from a technical standpoint, check our [Deployment Guide](https://github.com/anikard/ECE_inventory_system/blob/ea89/README.md) located in our README file for the project.  







