December 13, 2013

We are beginning to rework how Meteor gets real-time database updates from MongoDB.

The key method that Meteor adds to the MongoDB API which makes it into a real-time database API is [*cursor*.`observeChanges`](http://docs.meteor.com/#observe_changes). `observeChanges` run an arbitrary MongoDB query, returns its results via `added` callbacks, and then **continues to watch the query** and calls additional callbacks as its results change.

Most users don't use `observeChanges` directly, but whenever you return a cursor from a [publish function](http://docs.meteor.com/#meteor_publish), Meteor calls `observeChanges` on that cursor and provides it with callbacks which publish the query's changes to clients.

Previous versions of Meteor only had one strategy for implementing `observeChanges`: the "poll-and-diff" algorithm, implemented by the `PollingObserveDriver` class.  This approach re-runs the query frequently and calculates the difference between each set of results. This code is simple and has historically contained very few bugs. But the cost of the `PollingObserveDriver` is proportional to the poll frequency and to the size of each query result, and the time from database change to callback invocation depends on whether the write originated in the same Meteor server process (very fast) or in another process (up to 10 seconds).

Starting with Meteor 0.6.7, Meteor can use an additional strategy to implemnt `observeChanges`: **oplog tailing**, implemented by the `OplogObserveDriver` class.
Meteor now knows how to read the MongoDB "operation log"-- a special collection that records all the write operations as they are applied to your database. This means changes to the database can be instantly noticed and reflected in Meteor, whether they originated from Meteor or from an external database client. Oplog tailing has different performance characteristics than "poll-and-diff" which are superior in many cases.

`OplogObserveDriver` needs to understand the meaning of MongoDB [selectors](http://docs.meteor.com/#selectors), [field specifiers](http://docs.meteor.com/#fieldspecifiers), [modifiers](http://docs.meteor.com/#modifiers), and [sort specifiers](http://docs.meteor.com/#sortspecifiers) at a much deeper level than `PollingObserveDriver`. This is because it actually needs to understand how write operations that it sees in the oplog interact with queries, instead of just relying on the MongoDB server to repeatedly execute the query. To deal with these structures, `OplogObserveDriver` uses Meteor's implementation of the MongoDB query engine, [Minimongo](https://github.com/meteor/meteor/tree/master/packages/minimongo), which Meteor also uses as its client-side local database cache.

In Meteor 0.6.7, we are taking a conservative approach and only using `OplogObserveDriver` for a subset of queries where we have carefully audited the Minimongo source and are relatively confident that its logic matches MongoDB's. We plan to expand the set of supported queries substantially before Meteor 1.0.
Currently, queries with the following restrictions will use `OplogObserveDriver`:

 * [Selectors](http://docs.meteor.com/#selectors) may only contain equality checks against scalars (strings, numbers, booleans, [`ObjectID`s](http://docs.meteor.com/#collection_object_id), or `null`). Selectors with `$` operators or with equality checks against objects or arrays currently use `PollingObserveDriver`.
 * Queries may not specify the `limit` or `skip` options.
 * [Field specifiers](http://docs.meteor.com/#fieldspecifiers) may not use `$` operators such as `$slice`.
 * Calls to `observeChanges` may not use the "ordered" callbacks `addedBefore` and `movedBefore`. (The implicit call to `observeChanges` which occurs when you return a cursor from a [publish function](http://docs.meteor.com/#meteor_publish) does not uses the ordered callbacks.)

Oplog tailing is automatically enabled in development mode with `meteor run`, and can be enabled in production with the `MONGO_OPLOG_URL` environment variable.

The following sections, listed here, explain the major changes in the new template engine:

XXX finish this weekend
