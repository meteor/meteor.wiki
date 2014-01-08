December 13, 2013

We are beginning to rework how Meteor gets real-time database updates from MongoDB.

The key method that Meteor adds to the MongoDB API which makes it into a real-time database API is [`cursor.observeChanges`](http://docs.meteor.com/#observe_changes). `observeChanges` run an arbitrary MongoDB query, returns its results via `added` callbacks, and then **continues to watch the query** and calls additional callbacks as its results change.

Most users don't use `observeChanges` directly, but whenever you return a cursor from a [publish function](http://docs.meteor.com/#meteor_publish), Meteor calls `observeChanges` on that cursor and provides it with callbacks which publish the query's changes to clients.

Previous versions of Meteor only had one strategy for implementing `observeChanges`: the "poll-and-diff" algorithm, implemented by the `PollingObserveDriver` class.  This approach re-runs the query frequently and calculates the difference between each set of results. This code is simple and has historically contained very few bugs. But the cost of the `PollingObserveDriver` is proportional to the poll frequency and to the size of each query result, and the time from database change to callback invocation depends on whether the write originated in the same Meteor server process (very fast) or in another process (up to 10 seconds).

Starting with Meteor 0.7.0, Meteor can use an additional strategy to implemnt `observeChanges`: **oplog tailing**, implemented by the `OplogObserveDriver` class.
Meteor now knows how to read the MongoDB "operations log" --- a special collection that records all the write operations as they are applied to your database. This means changes to the database can be instantly noticed and reflected in Meteor, whether they originated from Meteor or from an external database client. Oplog tailing has different performance characteristics than "poll-and-diff" which are superior in many cases.

`OplogObserveDriver` needs to understand the meaning of MongoDB [selectors](http://docs.meteor.com/#selectors), [field specifiers](http://docs.meteor.com/#fieldspecifiers), [modifiers](http://docs.meteor.com/#modifiers), and [sort specifiers](http://docs.meteor.com/#sortspecifiers) at a much deeper level than `PollingObserveDriver`. This is because it actually needs to understand how write operations that it sees in the oplog interact with queries, instead of just relying on the MongoDB server to repeatedly execute the query. To deal with these structures, `OplogObserveDriver` uses Meteor's implementation of the MongoDB query engine, [Minimongo](https://github.com/meteor/meteor/tree/master/packages/minimongo), which Meteor also uses as its client-side local database cache.

We are startings by taking a conservative approach and only using `OplogObserveDriver` for a subset of queries where we have carefully audited the Minimongo source and are relatively confident that its logic matches MongoDB's. We plan to expand the set of supported queries substantially before Meteor 1.0.
In the current released version of Meteor (0.7.0.1), queries with the following restrictions will use `OplogObserveDriver`:

 * [Selectors](http://docs.meteor.com/#selectors) may only contain equality checks against scalars (strings, numbers, booleans, [`ObjectID`s](http://docs.meteor.com/#collection_object_id), or `null`). Selectors with `$` operators or with equality checks against objects or arrays currently use `PollingObserveDriver`.  (On the unreleased `devel` branch, this has been relaxed: any selector supported by Minimongo not containing `$where` or `$near` works. Run your app with `meteor --release oplog-with-operators` to try out a preview of what will come in the next release.)
 * Queries may not specify the `limit` or `skip` options.
 * [Field specifiers](http://docs.meteor.com/#fieldspecifiers) may not use `$` operators such as `$slice`.
 * Calls to `observeChanges` may not use the "ordered" callbacks `addedBefore` and `movedBefore`. (The implicit call to `observeChanges` which occurs when you return a cursor from a [publish function](http://docs.meteor.com/#meteor_publish) does not uses the ordered callbacks.)

Oplog tailing is automatically enabled in development mode with `meteor run`, and can be enabled in production with the `MONGO_OPLOG_URL` environment variable.


### `OplogObserveDriver` in production

To use oplog tailing in your production Meteor app, your MongoDB servers must be configured as a [replica set](http://docs.mongodb.org/manual/replication/); a single-`mongod` database has no oplog. Your cluster may not use Mongo sharding.

Once you have set up your replica set, you need to provide read access to the oplog to a user; we recommend creating a special user (say, `oplogger`) that is used only for this purpose. Note that the oplog is shared between **all databases** served by your replica set of `mongod` processes; if you are sharing your cluster with unrelated apps, the `oplogger` user will be able to see **all changes to all databases** in your cluster. You will need Mongo administrator credentials to create this user.

Log in to the `admin` database with the Mongo shell using your administrator credentials. (You must connect to the current primary in your replica set; if the prompt says `SECONDARY` instead of `PRIMARY`, type `db.isMaster()` in the `mongo` shell and try again connecting to the server listed under `primary`.)

```
$ mongo -u YourExistingAdminUserName -p YourExistingAdminPassword mongo-server-1.example.com/admin
cluster:PRIMARY> db.addUser({user: "oplogger", pwd: "PasswordForOplogger", roles: [], otherDBRoles: {local: ["read"]}})
```

Then, when running your bundled Meteor app, set the `MONGO_OPLOG_URL` environment variable:

```
MONGO_OPLOG_URL=mongodb://oplogger:PasswordForOplogger@mongo-server-1.example.com,mongo-server-2.example.com,mongo-server-3.example.com/local?authSource=admin
```

(You may be used to running `db.addUser` inside the actual database that you want the new user to be able to access, instead of running it in `admin` and using the `authSource` flag to specify that you want to authenticate against `admin`.  While you could do this here (running `db.addUser` in the `local` database and eliding the `authSource` flag), you would find that you need to run `db.addUser` separately against each database server, because the `local` database is not itself replicated across servers.)

`OplogObserveDriver` is currently not supported for apps deployed with `meteor deploy`.  Galaxy (the in-progress replacement for the `meteor deploy` servers which currently hosts some of Meteor Development Group's sites) will support `OplogObserveDriver`.


### `OplogObserveDriver` during development

Starting with Meteor 0.7.0, whenever you run your local development server, the `meteor` tool will set up your local development database as a single-member replica set and automatically enable `OplogObserveDriver`.

Our goal is for `OplogObserveDriver` to be indistinguishable from `PollingObserveDriver` (except that it should notice database changes faster). However, if you do find a bug in `OplogObserveDriver` that affects your app's development, then (after [reporting it](https://github.com/meteor/meteor/wiki/Contributing-to-Meteor#reporting-a-bug-in-meteor)), you can disable `OplogObserveDriver` as a workaround.

There are several ways to do so. For a specific query, you can specify the undocumented option `_disableOplog` to the find call:

```js
Meteor.publish("comments", function (postId) {
  return Comments.find({post: postId}, {_disableOplog: true, fields: {secret: 0}});
});
```

Or to entirely disable `OplogObserveDriver` for your app, run `$ meteor add disable-oplog`.  (And please let us know why!)

When running Meteor's internal tests with `meteor test-packages`, pass the `--disable-oplog` flag to disable `OplogObserveDriver`. (We do this during our pre-release QA process, to ensure that our tests pass with both observe drivers.)


### How to tell if your queries are using `OplogObserveDriver`

For now, we only have a crude way to tell how many `observeChanges` calls are using `OplogObserveDriver`, and not which calls they are.

This uses the `facts` package, an internal Meteor package that exposes real-time metrics for the current Meteor server.  In your app, run `$ meteor add facts`, and add the `{{> serverFacts}}` template to your app.  If you are using the `autopublish` package, Meteor will automatically publish all metrics to all users. If you are not using `autopublish`, you will have to tell Meteor which users can see your metrics by calling `Facts.setUserIdFilter` in server code; for example:

```js
Facts.setUserIdFilter(function (userId) {
  var user = Meteor.users.findOne(userId);
  return user && user.admin;
});
```

(When running your app locally, `Facts.setUserIdFilter(function () { return true; });` may be good enough!)

Now look at your app. The `facts` template will render a variety of metrics; the ones we're looking for are `observe-drivers-oplog` and `observe-drivers-polling` in the `mongo-livedata` section. If `observe-drivers-polling` is zero or not rendered at all, then all of your `observeChanges` calls are using `OplogObserveDriver`!
