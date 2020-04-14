## Setting up locally
If you'd like to play around with this application locally on your machine, follow these steps (these steps assume you already have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [Ruby](https://www.ruby-lang.org/en/downloads/), and [Rails](https://rubyonrails.org/) installed, and are using linux):
1. Navigate to your desired directory and clone this repository using the command `git clone git@github.com:coped/gym-partner-api.git`.
2. Navigate into the app's root directory and install the necessary dependencies using `bundle install`.
3. Run the app locally on your machine using `rails server -p 3000`.

Congrats! You now have the Gym Partner API running locally on your machine. 

From there, you can play with the various endpoints at `http://localhost:3000` using cURL. For example:
```bash
$ curl -G http://localhost:3000/api/v1/users

[{"id":1,"name":"Miss Willa Herman","email":"tilliesimonis@bradtke.co",...
```

## Endpoints in production
As of [commit da2e3cd](https://github.com/coped/gym-partner-api/tree/da2e3cde5a742a1f9156271bf51fb12af145db12), the Gym Partner API has these endpoints exposed in production:

### Public endpoints:
#### Authorization
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| POST   | https://gympartner.herokuapp.com/api/v1/login  | Logging in |
| DELETE | https://gympartner.herokuapp.com/api/v1/logout | Logging out |

#### Users
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| POST   | https://gympartner.herokuapp.com/api/v1/users | Creates a new user |
---

### Private endpoints (requires authorization):
#### Users
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| GET    | https://gympartner.herokuapp.com/api/v1/users/:id | Show a specific user |
| PATCH  | https://gympartner.herokuapp.com/api/v1/users/:id | Update user attributes |
| DELETE | https://gympartner.herokuapp.com/api/v1/users/:id | Delete a user |    

#### Workouts
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| POST   | https://gympartner.herokuapp.com/api/v1/workouts     | Creates a new workout |
| GET    | https://gympartner.herokuapp.com/api/v1/workouts/:id | Show a specific workout |
| PATCH  | https://gympartner.herokuapp.com/api/v1/workouts/:id | Update workout attributes |
| DELETE | https://gympartner.herokuapp.com/api/v1/workouts/:id | Delete a workout |    

If you want to play around with these endpoints, you can use tools such as [Postman](https://www.postman.com/), or cURL from the command-line:
```bash
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{"login":{"email":"user@email.com","password":"foobar256"}}' \
  https://gympartner.herokuapp.com/api/v1/login

# {"status":"success","payload":{"user":{"id":1,"email":"user@email.com","name":"User"...
```
## Running the testing suite
This application features a suite of unit and integration tests using the Minitest framework to define expected behaviors, prevent code regressions, and maintain programming confidence when making changes. 

To run this suite, navigate to the project's root directory and run `rails test`.