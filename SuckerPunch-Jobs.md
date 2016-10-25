[SuckerPunch](https://github.com/brandonhilkert/sucker_punch) is used to manage asynchronous jobs within USS RSS Reader.

##FeedsUpdateJob
Asynchronously updates the Feeds of every User, not just the current User. This is done by calling on itself for each individual Feed, breaking the job into several smaller pieces. To specify a single Feed to update, note the Feed id with `args[:id]`.

FeedsUpdateJob can optionally be continuous, relaunching itself every 300 seconds. This can be specified with args[:continuous].

When the application launches, one continuous FeedsUpdateJob will be launched, steadily running `update()` on each Feed.