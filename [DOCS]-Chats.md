Currently there is the most basic implementation of private and group chats available. Its built with Rails' ActionCable (thus, Redis) both on the server and on the client sides.

### Chat Rooms
Hold Messages and Users that can communicate.

### Chat Room Users
Is a projection of a User to a Chat. Currently, in each chat User may have potentially different name. This was implemented to avoid: a) requiring Users to add a name on sign up; b) Having un-named Users in chats. If User wants to leave a chat — system deletes corresponding ChatRoomUser. Push notifications are also sent to ChatRoomUsers.

### System Chat Room
Imitates normal chat for current client integrations. But it's not connected to any Ad. It had random Ad associated though for backward compatibility. This type of chat room has only one ChatRoomUser — only for User who requests to create such a chat and nothing for system ChatRoomUser.

### Admin System Chat Rooms
Admin Users are able to see all System Chat Rooms and communicate. They can't create them neither through mobile nor from ActiveAdmin. Client behavior is slightly different for those chat rooms, but its the same in general.

### Message
Its a very simple entity that just holds text and associations to User and ChatRoom.

### System Message
Some Messages hold system meta data and are utilized differently on clients. Usually its something like invitation messages etc

# Known Limitations
* Client side ActionCable library seems to be not really supported and its actually not the best practice for client-side currently
* Typing... feature is not implemented
* Read by/Read at feature is not implemented
* Reply/Threading feature is not implemented
* Media feature is not implemented, only text (up to 200 chars per message)
* Editing feature is not implemented
* Links preview feature is not implemented
* Mute chat feature is not implemented
* Currently there is no way to have a chat with user, chats only exist around Ads (plus system chat)
* New users added to chats see all previous history and it can't be configured
* Currently it can't be configured who can start chats with you (or invite you to a chat), its planned in Privacy feature though
* Messages are sent and stored not encrypted
