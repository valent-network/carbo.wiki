Currently there are 2 places where images are uploaded:

1. User avatar 
2. Create/Update Ad Form

User avatars uploads use default approach `client->server->s3` since it's only 1 photo to upload and usually it should be small. Ad Form on the other hand implements more complex direct upload flow which doesn't block web server synchronously while uploading multiple big files. It looks like `client->server(get resigned URLs)->s3->client->server(send uploaded files)`. In this way server doesn't handle heavy uploads from clients instead it only receives s3 keys that it has to process later in background.

### Mobile requests AWS pre-signed URLs
After images are selected on the Create/Update Ad Form screen, client sends those images meta data (name, mime-type, size etc) to server endpoint which generates predesigned S3 URL for each of the files that will allow to upload those files later to appropriate s3 locations.

### Mobile saves files
Once client gets presigned URLs it immediately uploads them without waiting until the form is submitted. It makes things look much better for User, however, may lead to unused files if for example, user decides to not create an ad.

### Mobile creates an Ad with a list of images to FINALIZE
For each successfully uploaded to S3 image client save `s3_key` of this image. Those keys then sent along with Ad data. Server puts those keys in background queue with `Ad#id` that was created. It means that Ad will exist for some time without images, or in other words, with images in progress until they are finalized.

### Worker scheduled to remove Ad images that were never FINALIZED after some period of time
Since there are possible images that were uploaded to S3 directly from client but not resulted into successfully created Ad, they may become orphaned. We will cleanup images on S3 that were uploaded more that couple of hours ago but were not processed.

