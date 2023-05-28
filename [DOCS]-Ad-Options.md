Initially implementation was pretty much like standard EAV design. However, later it was partially denormalized. Currently `Ad` model has dependent model `AdExtra` which in turn has column `details` of type `jsonb`. For search to work correctly with manually created (not through 3rd-party flow) ads client has to ensure that keys and values in the JSON are correctly mapped to `FilterableValue`. Actual SQL search on those fields is basically a set of conditions like `(ad_extras.details @> '{"key": "value"}')` utilizing JSONB operator `@>` which checks for existence.

# Known Limitations
* Performance may be slow but currently it is not a problem at all
* Implementing something other than exact match, i.e. `>=` or ranges etc, is pretty difficult, error prone and may require complex (thus slow) SQL queries
* Indexing becomes more manual and its pretty complex to create indexes that would cover every case perfectly
* Different data types handling for values may become tricky