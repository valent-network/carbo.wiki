To get proper connections between friends, we match phone numbers from Users contacts book. Often times, phone numbers in contacts book are missing country code because people never actually need them since they only call those numbers being in the "correct" country and let network operators do the right work by matching country code correctly.

However in our case we have to implement better contacts guessing. There are different well-known ways to guess country code. But we should also do additional research before, for example on "How Telegram guesses country code?", "How Instagram guesses country code?" etc.

Implementation could be done on backend or frontend or both side that's why this is located in the Wiki section and not in the Issues.

### What should be supported in every implementation

* Phone number should be valid according to `phonelib` 
* Phone numbers where we were not able to detect country code, should still be displayed as `UserContacts` but indicated that they are invalid and not used for friends network connections. It will be more obvious for Users that there is an issues though.
* UI should allow some easy way of editing contacts country code on local devices and indicate that specific country code was guessed automatically and suggest to update it (maybe in bulk too)

### Ways to guess country code

* Take the same country code as User's phone number used on sign up
* Take country code that is used the most in contacts book
* Infer from device current network operator (?)
* Let Users determine which country code to use for contacts that are missing (consider to suggest updating country codes locally)