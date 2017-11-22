# Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* `GET /api/users` - get basic info for all users (name, profile pic)
* `POST /api/users` - sign up

### session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### conversations

* `GET /api/conversations` - get conversations for current user (convo_img_url, title, last_user_id, last_message_id)
* `GET /api/conversations/:conversation_id` - get conversation details (messages, user_ids)
* `POST /api/conversations` - create conversation
* `PATCH /api/conversations/:conversation_id` - update conversation

### messages

* `GET /api/messages/message_id` - get one message (for sidebar)
* `GET /api/messages` - get messages for current conversation
* `POST /api/conversations/:conversation_id/messages/` - create message

## Frontend Routes

* `/login`
* `/signup`
* `/conversations` //redirects to next path with newest convo as id
* `/conversations/:conversationId`