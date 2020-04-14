### Description
The Gym Partner API uses a [JWT (JSON web token)](https://en.wikipedia.org/wiki/JSON_Web_Token) based system to authenticate users. The reason this token based system is used, as opposed to a more traditional cookie based authentication system, is to allow easier mobile app integration (which is still in the works), and to fall in line with the app's overall structure as a JSON API.

### Basic authentication procedure

1. User provides credentials to web client.
2. Web client sends credentials to API.
3. If provided credentials are incorrect, API returns an error message. Otherwise, API authenticates the user and returns JSON data with JWT to client.
4. JWT is stored in user's local storage.
4. JWT is provided to API within the [Authorization header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) of each request as a bearer token to maintain user authentication.

### More details...

JWT authentication in this app is implemented using the [jwt ruby gem](https://rubygems.org/gems/jwt/versions/1.5.4), which provides methods to encode and decode a given JWT payload / token. For example:
```ruby
JWT.encode(payload, ENV['SECRET_KEY'])
# => "eyJhbGciOiJIUzI1NiJ9.eyJtZXNzYWdlIjoiaGVsbG8ifQ.QdnuQGUXjCW5NpUuuRrSH24fcoh_s7sa0k3x0JHvkvE

JWT.decode(token, ENV['SECRET_KEY'], true, algorithm: "HS256")
# => [{"message"=>"hello"}, {"alg"=>"HS256"}]
```