Currently `regis-graph` module for `Redis` (note, not `RedisStack`) We only store `User` model in `redid-graph` and connections between them based on `UserContact` model. The rest is handled on PostgreSQL side.

### How it works

1. On `redis-graph` side we have the graph `UserFriends` which has nodes (labels) `User` and relation `KNOWS` between them. `(User)-[:KNOWS]->(User)`.
2. Those relations are added when `UploadUserContactsJob` is called. They are deleted only once `Api::V1::ContactBooksController#destroy` is called.
3. `UploadUserContactsJob` also calls `User#update_connections!` which queries `redid-graph` for all possible paths for this user in a form of `user_id, friend_id, connection_id, hops_count` and stores them into `UserConnection` model (`user_connections` table in PostgreSQL)
4. `UserConnection` model basically answers a question `Which friends of the User can connect to which other Users registered in Application using how many hops between them?`
5. Once `UserConnection` model is filled with records, `UserFriendlyAdsQueryV2` will use it to show feed for each individual User using JOIN on `User#id->UserConnection#connection_id->User#id->UserContact#phone_number_id->Ad`. This works like some kind of cache in order to enable using feed of friends & mates with filters for `Ads` by `AdOptions`

### Known Limitations
* Slow queries due to joins between `user_connections`->`user_contacts`->`ads`
* Invalid cache most of the time when friends of friends etc update their connections because only by deleting UserContacts you can completely re-create your graph
* Multiple different complex queries are used
* On Feed screen and on Ad screen we can see non-unique connections (what does it mean will be described below)