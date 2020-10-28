|Route|Method|Response|
|-|-|-|
| /api/users/ | POST | Creates a new user |
| /api/users/session | PUT | Updates information about a specific user by email |
| /api/users/session | DELETE | Removed the token from the user |
| /api/users/:id/ | GET | Returns information about a user with the |
| /api/users/:id/ | DELETE | Removes a specific user from the database|
| /api/users/:id/servers/ | GET | Returns a list of all servers a user is a part of |
| /api/users/:id/servers/ | POST | Creates a new server associated with the user |
| /api/servers/:id/ | GET | Returns information about a specific server |
| /api/servers/:id/ | PUT | Updates information about a specific server |
| /api/servers/:id/ | DELETE | Removes a specific server from the database|
| /api/servers/:id/channels/ | GET | Returns a list of all channels from a specific server |
| /api/servers/:id/channels/ | POST | Creates a new channel associated with the server |
| /api/channels/:id/ | GET | Returns information about a specific channel | 
| /api/channels/:id/ | PUT | Updates information about a specific channel |
| /api/channels/:id/ | DELETE | Removes a specific channel from the database| 
| /api/channels/:id/messages | GET | Returns a list of all messages from a specific channel |
| /api/channels/:id/messages | POST | Creates a new message associated with the channel |
| /api/messages/:id/ | GET | Returns information about a specific message |
| /api/messages/:id/ | PUT | Updates information about a specific message |
| /api/messages/:id/ | DELETE | Deletes a specific message from the database |
| /api/users/:id/privateChat/ | GET | Returns a list of all private chats associated with the user |
| /api/users/:id/privateChat/ | POST | Creates a new private chat for a user |
| /api/privateChat/:id/ | GET | Returns information for a specific private chat | 
| /api/privateChat/:id/ | PUT | Updates information for a specific private chat | 
| /api/privateChat/:id/ | DELETE | Deletes a specific private chat from the database |
| /api/privateChat/:id/privateMessage | GET | Returns a list of all private messages for a private chat |
| /api/privateChat/:id/privateMessage | POST | Creates a new private message associated with a private chat |
| /api/privateMessage/:id/ | GET | Returns information for a specific private message |
| /api/privateMessage/:id/ | PUT | Updates information for a specific private message | 
| /api/privateMessage/:id/ | DELETE | Deletes a specific private message from the database |
  
 