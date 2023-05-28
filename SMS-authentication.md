Currently the only authentication method is SMS code. Since currently application is only operational in Ukraine, we use [Ukrainian service](https://turbosms.ua) to send SMS which is simpler and cheaper.

# Known limitations

* Not every network operator may be supported for 100%, there were issues with Lycamobile
* No error handling, feedback or retries are implemented now
* Monitoring, alerts etc are not implemented and only available on the SMS service provider platform
* SMS may not be delivered to Ukrainian numbers in roaming