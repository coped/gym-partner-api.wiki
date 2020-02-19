### Description
The Gym Partner API uses a [JWT (JSON web token)](https://en.wikipedia.org/wiki/JSON_Web_Token) based system to authenticate users. The reason this token based system was used, as opposed to the more traditional cookie based authentication system, was to allow easier mobile app integration (which is still in the works), and to fall in line with the app's overall structure as a JSON API.
### Basic procedure

1. User provides correct credentials to web client.
2. Web client sends credentials to API.
3. API authenticates the user and returns JSON data with JWT to client.
4. JWT is stored in user's local storage.
4. JWT is provided to API with each request to maintain user authentication.

### More details...

