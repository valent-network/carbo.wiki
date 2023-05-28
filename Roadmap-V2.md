This is the main Roadmap of entire project that includes React Native mobile, Ruby on Rails backend and any other service required to accomplish product's goal even though it is located in this repository. It includes main business-level features that are planned for development. It does not include ongoing fixes, adjustments, service-specific features and features that require less than about ~40 hours of work.

This Roadmap's goal is to finalize v2 of the application where friendship discovery from v1 is enriched with basic content creation of v2.

# Beeps
Users should receive notifications about significant system events, like for example: one of their friends from the contacts book signed up, ad from favorite got its price changed or deleted etc. Such notifications should arrive to the System Chat (individual for every user). Currently it is only supposed that when user clicks a link in a chat and if link is for `recar.io` domain — it will open Ad Screen instead of a browser. In future specific handler should be implemented to make those messages more user-friendly. By default some of the most significant Beeps are ON but they can be turned OFF in settings.

### List of Significant Events
* New Ad created by one of the contacts from User's contacts book
* Ad that is marked as Favorite received price update
* Ad that is marked as Favorite was deleted
* User from User's contacts signed up (adjust once Privacy feature implemented)
* TBD

### Issues
* https://github.com/viktorvsk/carbo/issues/4

# Comments
Ads should have associated comments. Comments should not form a thread, they are rather ad-hoc reviews. Every user can leave a comment regarding any Ad. However, other users only see comments they can see through their friends. The same logic applies as with Ads — you only have Ads user's contacts and other personal info if you know him directly. Only connection info is visible otherwise. This can be changed if Privacy feature introduces other behavior.

### Issues
* https://github.com/viktorvsk/ferrum/issues/17
* https://github.com/viktorvsk/carbo/issues/13

# Profile
Users should have Profile page with basic description, photo, statistics and ads displayed in some way, probably, according to Privacy feature. There also should exist different ways to get to user profile: from chat, contacts list, through link in chat, through deep link. After Profile is implemented (TBD if it should be before or after Privacy feature) Ads in lists should get header that will lead to Profile.

### Issues
* https://github.com/viktorvsk/ferrum/issues/15 
* https://github.com/viktorvsk/carbo/issues/17

# Achievements
Users should have Achievements on separate screen. Achievements will be assigned according to Events. Achievements should be displayed on Profile screen. Achievements should also be sent through chat using system chat. Some kind of a progress across all Users should be implemented. Achievements may be `unique` or `repeatable`.

### Issues
* https://github.com/viktorvsk/ferrum/issues/16
* https://github.com/viktorvsk/carbo/issues/12

# Privacy
Users should be able to control:
* Who can create chat with them and who can add them to chats
* Term friend should be defined (or maybe be configurable), i.e. is `friend` one who has your contact or who has your contact while you also have his contact
* Should your Profile link be included in Ads item in lists for not direct friends
* TBD

# Stories
The simplest implementation of Stories should be implemented. Without any Composer or similar, Users should only be able to update finished images and videos. They will disappear in 24 hours. No archive for the first phase. Stories may receive chat messages. Privacy applied to stories.

# Worldwide
Currently only Ukrainian phone numbers can sign up. Also, only Ukrainian phone numbers (`+380`) are parsed correctly to `UserContacts`. Any country (except with +7 code) should be allowed to sign up and some kind of guessing country codes for phone numbers in contacts books that are missing it should be implemented. Also, if we consider that Users may sign up from any country, we should allow creating Ads for any Country and City so we have to utilize some existing databases (for autocomplete and validations) and also we may consider adjusting our City->Region hierarchy. And, of course, consider sending SMS worldwide using Twilio or alternatives.

### Issues
* https://github.com/viktorvsk/carbo/issues/2
* https://github.com/viktorvsk/ferrum/issues/21

# Smart Filters
Filters should be of different data types (arrays, strings, numbers, floats etc), they should have individual validations if necessary (required, pattern etc), dynamic (filter2 is accessible if filter1 is selected). Of course, for this we have to mirror this functionality for `AdOption` or similar data structure so that Users could create those options with the same validations and rules.

### Issues
* https://github.com/viktorvsk/carbo/issues/15
* https://github.com/viktorvsk/ferrum/issues/13