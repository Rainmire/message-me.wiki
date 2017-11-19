# Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* `GET /api/users/:id` - fetch one user by id
* `POST /api/users` - sign up
* `GET /api/users/conversations` - get conversations user is subscribed to

### session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### conversations

* `GET /api/conversations/:conversation_id` - get conversation details
* `GET /api/conversations/:conversation_id/users` - get all users for a conversation
* `POST /api/conversations` - create conversation
* `PATCH /api/conversations/:conversation_id` - update conversation
* `GET /api/conversations/:conversation_id/messages

### messages

* `POST /api/messages/` - create message

## Frontend Routes

* `/login`
* `/signup`
* `/conversations` //redirects to next path with newest convo as id
* `/conversations/:conversation_id` //redirects again to next path
* `/conversations/:conversation_id/messages`