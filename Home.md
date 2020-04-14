# Gym Partner API Wiki

### About
This is the JSON REST API that serves as a back-end for the Gym Partner project. This application is built with Rails 6.0.2 and Ruby 2.6.5, is currently configured to use the PostgreSQL database, and is currently hosted on Heroku at https://gympartner.herokuapp.com/.

The main responsibility of this API is to provide a uniform interface for front-end applications to access the resources involved in the Gym Partner project. In summary, it does this by taking HTTP requests and other data served to it by the Gym Partner web and mobile interfaces, properly handles it, and returns whatever data is necessary back to the clients, in JSON format.

The other two applications involved in the Gym Partner project can be found here:
* [Gym Partner web-client repository](https://github.com/coped/gym-partner-web-client)
* [Gym Partner Android repository](https://github.com/coped/gym-partner-android)

### Data for exercises
Data for exercise descriptions and images were sourced from the [Everkinetic data repository](https://github.com/everkinetic/data). Many thanks to them.

### Setting up locally
If you'd like to play around with this application locally on your machine, follow these steps (these steps assume you already have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [Ruby](https://www.ruby-lang.org/en/downloads/), and [Rails](https://rubyonrails.org/) installed):
1. Navigate to your desired directory and clone this repository using the command `git clone git@github.com:coped/gym-partner-api.git`.
2. Navigate into the app's root directory and install the necessary dependencies using `bundle install`.
3. Run the app locally on your machine using `rails server -p 3000`.

Congrats! You now have the Gym Partner API running locally on your machine. 

From there, you can play with the various endpoints at `http://localhost:3000` using cURL. For example:
```bash
$ curl -G http://localhost:3000/api/v1/users

[{"id":1,"name":"Miss Willa Herman","email":"tilliesimonis@bradtke.co",...
```
### Running the testing suite
This application features a suite of unit and integration tests using the Minitest framework to define expected behaviors, prevent code regressions, and maintain programming confidence when making changes. 

To run this suite, navigate to the project's root directory and run `rails test`.

### Contributions
I don't have a formalized set of procedures for open-source contributions to this project. If you'd like to make a contribution, open an issue or a pull request with a good explanation of your changes, and we can have a discussion from there.

### Contact and support
If you have any questions or concerns, feel free to send me an email at **dennisaaroncope@gmail.com**