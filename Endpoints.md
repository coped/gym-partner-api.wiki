As of [commit a1c2b4b](https://github.com/coped/gym-partner-api/tree/a1c2b4b9804e6f87ffd06ad461d839b176f89039), the Gym Partner API has these endpoints exposed in production:

### Public endpoints:
#### Authorization
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| POST   | https://gympartner.herokuapp.com/api/v1/login.json  | Logging in |
| DELETE | https://gympartner.herokuapp.com/api/v1/logout.json | Logging out |

#### Users
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| POST   | https://gympartner.herokuapp.com/api/v1/users.json | Creates a new user |

#### Exercises
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| GET    | https://gympartner.herokuapp.com/api/v1/exercises.json       | Show all exercises |
| GET    | https://gympartner.herokuapp.com/api/v1/exercises/:name.json | Show a specific exercise |
---

### Private endpoints (requires authorization):
#### Users
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| GET    | https://gympartner.herokuapp.com/api/v1/users/:id.json | Show a specific user |
| PATCH  | https://gympartner.herokuapp.com/api/v1/users/:id.json | Update user attributes |
| DELETE | https://gympartner.herokuapp.com/api/v1/users/:id.json | Delete a user |    

#### Workouts
| HTTP   | Endpoint | Description |
|:------:|----------|-------------|
| POST   | https://gympartner.herokuapp.com/api/v1/workouts.json     | Creates a new workout |
| GET    | https://gympartner.herokuapp.com/api/v1/workouts/:id.json | Show a specific workout |
| PATCH  | https://gympartner.herokuapp.com/api/v1/workouts/:id.json | Update workout attributes |
| DELETE | https://gympartner.herokuapp.com/api/v1/workouts/:id.json | Delete a workout |    

If you want to play around with these endpoints, you can use tools such as [Postman](https://www.postman.com/), or cURL from the command-line:
```bash
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{"login":{"email":"user@email.com","password":"foobar256"}}' \
  https://gympartner.herokuapp.com/api/v1/login

# {"status":"success","payload":{"user":{"id":1,"email":"user@email.com","name":"User"...
```