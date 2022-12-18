* users

    GET /api/users - returns the user information of displayed chirps and for the User Search feature
    POST /api/users - sign up

* session

    GET /api/session - restore session
    POST /api/session - log in
    DELETE /api/session - log out

* channel
  
    GET /api/channels - show a list of channel
    POST /api/channels - creates a channel
    GET /api/channel/:channelId - view a specific channel
    DELETE /api/channel - delete a channel from workspace if admin

* messages

    GET /api/messages/channel/:channelId - show a list of messages
    POST /api/message/channel/:channelId - creates a message in a channel
    UPDATE /api/message/:messageId/channel/:channelId - edit your own specific message
    DELETE /api/message/:messageId/channel/:channelId - delete a message from a channel

* direct messages

    GET /api/directMessage/user/:userId - show a list of messages between a user
    POST /api/directMessage/user/:userId - creates a message with a user
    DELETE /api/directMessage/:messageId/user/:userId - delete a message in a chat.