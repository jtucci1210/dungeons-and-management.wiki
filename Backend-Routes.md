# Backend Routes

## HTML

+ `GET /` `App.js`

## API Endpoints

### `users`
+ `GET /api/users/current` - returns the current user
+ `POST /api/users/register` - sign up
+ `POST /api/users/login` - log in

### `characters`
+ `GET /api/characters` - returns pojo of all characters
+ `GET /api/characters/:charId` - returns pojo of character
+ `POST /api/characters/create` - creates a character
+ `PATCH /api/characters/:charId` - updates character
+ `DELETE /api/characters/:charId` - removes the character

### `campaigns`
+ `GET /api/campaigns/:campId` - returns pojo of campaign info
+ `POST /api/campaigns/create` - creates a campaign
+ `PATCH /api/campaigns/:campId/join` - add character to campaign
+ `DELETE /api/campaigns/:campId/delete` - deletes the campaign

