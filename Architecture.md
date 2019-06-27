# Overview

The architecture is based on a queue, a mongodb, and a rack app.

![image](https://user-images.githubusercontent.com/1610311/60232364-ca587800-9872-11e9-9638-8e3e6b8851d7.png)


## Queue

The api subscribes to a queue that listens to the played tracks. (The messages would be published by an external service, but for the purpose of this example a cron job does the publishing).

Every message published to the queue has several tracks with id, user_id and timestamp. This was a design decision taken to allow these messages to be processed by batches, and not track by track. This is better for large scales since it allows the workload to remain heavier on the database side, which means that the processing of the messages doesn't have to be that performant in order to guarantee the real-timeness of the api.

When receiving a "tracks played" message, the tracks are stored in the database. Then, a delayed message(*) runs every 10 minutes to process in background the top-10 of the last 10 minutes (we could adjust the time just by running this job more often).

(*) The delayed message was implemented publishing a message to a queue without subscribers, with a configuration that routes the message to another queue once its TTL expires. Then that destination queue has a subscriber that does the job. For more details [follow the link](https://www.cloudamqp.com/docs/delayed-messages.html).

## Database

The database is a MongoDB. The flexibility of the schema is good for a service like this one, because it can scale quickly if new requirements arise. Besides, it is very natural when working with non relational databases to store pre-aggregated data. This means that we can run in background processes that do different calculations for a specific set of data, store the results, and browse them with no time penalty.

The information of the top 10 tracks is stored in buckets inside a collection named `top_10`. The buckets store the starting time (from), the end time (to), and the tracks. This design pattern (the bucket pattern) is ideal for this because this way we can retrieve the results quickly, without having to create storage-consuming indexes or doing time-consuming calculations.