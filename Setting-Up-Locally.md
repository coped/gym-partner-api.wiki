## Setting up locally
If you'd like to play around with this application locally on your machine, follow these steps (these steps assume you already have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [Ruby](https://www.ruby-lang.org/en/downloads/), [Rails](https://rubyonrails.org/), and [PostgreSQL](https://www.postgresql.org/) installed, and are using linux):
1. Navigate to your desired directory and clone this repository using the command `git clone git@github.com:coped/gym-partner-api.git`.
2. Navigate into the app's root directory and install the necessary dependencies using `bundle install`.
3. Run the app locally on your machine using `rails server -p 3000`.

Congrats! You now have the Gym Partner API running locally on your machine. 

From there, you can play with the various endpoints at `http://localhost:3000` using cURL. For example:
```bash
$ curl -G http://localhost:3000/api/v1/users

[{"id":1,"name":"Miss Willa Herman","email":"tilliesimonis@bradtke.co",...
```
## Running the testing suite
This application features a suite of unit and integration tests using the Minitest framework to define expected behaviors, prevent code regressions, and maintain programming confidence when making changes. 

To run this suite, navigate to the project's root directory and run `rails test`.