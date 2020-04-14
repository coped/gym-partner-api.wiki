## Endpoints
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