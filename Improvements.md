## Architecture improvements

The response time of the api is good, but we could improve it even more:
- by adding a cache that stored the responses for the requests.
- by instead of calling the spotify API in the controller, doing it when batch processing the results.

## Design improvements

- It would better for readability and cohesion to have different clients for the collections of the database, with clear messages that indicate the task to be done. This way we could potentially also reuse the code.
- The queue subscribers could be in different files to improve the readability and to avoid the file to become very large.
- Tests for the Spotify service would be nice.