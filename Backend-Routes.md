# Backend Routes

## HTML

+ `GET /` `App.js`

## API Endpoints

### `users`
+ `GET /api/users/current` - returns the current user
+ `POST /api/users/register` - sign up
+ `POST /api/users/login` - log in

### `characters`
+ `GET /api/characters/users/:user_id` - returns array of pojos of all characters belonging to a user
+ `GET /api/characters/:id` - returns pojo of character
+ `POST /api/characters/create` - creates a character
+ `PATCH /api/characters/:id/edit` - updates character
+ `DELETE /api/characters/:id` - removes the character

### `campaigns`
+ `GET /api/campaigns/:id` - returns pojo of campaign info
+ `POST /api/campaigns/create` - creates a campaign
+ `PATCH /api/campaigns/:id/join` - adds a character to campaign
+ `PATCH /api/campaigns/:id/leave` - removes a character from a campaign
+ `DELETE /api/campaigns/:id/delete` - deletes the campaign

