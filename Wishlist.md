## Beeps Connecting
Send notification when Ads from favorites get a new connection path

## Beeps Trending
Send notification when my Ads get attention (views, chats, favorites, comments etc)

## Ad Direction
Probably every category has some sort of **buy**/**sell** indication which happens around the same good or service. For example "Waiter job" can be "employee wanted" or "looking for a job". Consider some universal UX for different categories to utilize this.

## Flexible Pricing
Price may be per piece, per month, percentage etc. Also price may have different currencies associated. It may also require to have dynamic exchange rates associated. Consider if it makes sense to make price complex or just leave it as simple as possible.

## Block Specific Ads
It is a bit challenging to describe how can we block specific Ads now since we don't actually see their authors but connections to authors and currently the only way to remove Ad from your feed — is to manually block all connections to it. And repeat the process after new connections appear. Also, Privacy feature implementation may affect blocking of specific ads.

## User Connections Timeline Animation
It would be an interesting showcase to see how User Connections changed over time using some animations like d3.js

## Extract Budget Widget
Currently, we generate materialized view and expose API at /budget/:price. It makes less sense the more we get Native Ads created. Instead, it would be great to schedule calculation of data required for Budget feature and instead of creating materialized view, save JSON on S3 and create completely separate SPA to search models using this JSON data.

## Performance Testing on CI
Number of Users, UserConnections and Ads can dramatically affect overall app performance for example, once regular queries don't fit in cache. It would be great to test different scenarios automatically from time to time.

## Redis Cache
We don't use Redis cache at all even though we do use 2 different Redis servers

## Redis, RedisGraph and PostgreSQL Terraform
Manually setup droplets that persist state should be managed using some IaaS tool.

## Consider RabbitMQ or SNS Instead of Redis for Queues
On one hand, Redis does not have any guarantees. One the other hand we don't actually care about 100% guarantees in the area we use Redis queues for. Plus, in future we are aiming to reduce reliance on Redis queues for main business logic.

## User Visibility
Using https://github.com/xanderdeseyn/react-native-responsive-linechart on client, build charts on Users visibility dynamic. First we should figure out what exact numbers we want to show: reach, network or visible ads count etc.

## Dynamic OTP/Password Pattern
Client should read pattern settings from the server response and render it for UX. Once phone number submitted, there should be different options to confirm it: OTP (the only option right now), Authenticator, password etc.

## Guest Login
There should be a way to use application without authentication. We could have a temporary user created and assigned user contacts. Some parts of functionality will become limited and only unlocked once user submits and confirms phone number. In this case Chats should be locked. User Contacts should also probably be locked. Feed and Ads Lists should be accessible but starting a chat should first require User to confirm phone number.