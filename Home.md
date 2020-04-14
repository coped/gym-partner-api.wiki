# Gym Partner API Wiki

### About
This is the JSON REST API that serves as a back-end for the Gym Partner project. This application is built with Rails 6.0.2 and Ruby 2.6.5, is currently configured to use the PostgreSQL database, and is currently hosted on Heroku at https://gympartner.herokuapp.com/.

The main responsibility of this API is to provide a uniform interface for UI applications (React, Android) to access the resources involved in the Gym Partner project. In summary, it does this by taking HTTP requests and data served to it by the Gym Partner web and mobile interfaces, properly handling it, and returning whatever data is necessary back to the clients, in JSON format.

The main responsibility of this API is to provide a uniform interface for React and Android clients, so that they may access the resources involved in the overall Gym Partner project (user data, workout creation, etc.). This API does this by taking HTTP requests and other data served to it by web and mobile clients, properly handling it, and returning necessary data back to the clients in JSON format, like a conventional REST API.

The other two applications involved in the Gym Partner project can be found here:
* [Gym Partner web-client repository](https://github.com/coped/gym-partner-web-client)
* [Gym Partner Android repository](https://github.com/coped/gym-partner-android)

### Data for exercises
Data for exercise descriptions and images were sourced from the [Everkinetic data repository](https://github.com/everkinetic/data). Many thanks to them.

### Contributions
I don't have a formalized set of procedures for open-source contributions to this project. If you'd like to make a contribution, open an issue or a pull request with a good explanation of your changes, and we can have a discussion from there.

### Contact and support
If you have any questions or concerns, feel free to send me an email at **dennisaaroncope@gmail.com**