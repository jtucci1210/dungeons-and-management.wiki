# Backend Routes

## HTML

+ `GET /` `App.js`

## API Endpoints

### `users`
+ `GET /api/users/current` - returns the current user
+ `POST /api/users/register` - sign up
+ `POST /api/users/login` - log in

### `characters`
+ `GET /api/characters/user/:user_id` - returns array of pojos of all characters belonging to a user
+ `GET /api/characters/:id` - returns pojo of character
+ `POST /api/characters/campaign` - returns array of all characters in a campaign
+ `POST /api/characters/create` - creates a character and returns it in a pojo with a key of char
+ `PATCH /api/characters/:id/edit` - updates character and returns it in a pojo
+ `DELETE /api/characters/:id` - removes the character and returns string of "Success"

### `campaigns`
+ `GET /api/campaigns/:id` - returns pojo of campaign info and array of characters and their info
+ `Post /api/campaigns/fetch` - finds campaign by it's camp key and returns pojo of campaign info and array of characters and their info. Also adds character to campaign if it is not already part of it.
+ `POST /api/campaigns/create` - creates a campaign and returns returns pojo of campaign
+ `PATCH /api/campaigns/:id/leave` - removes a character from a campaign
+ `DELETE /api/campaigns/:id` - deletes the campaign

