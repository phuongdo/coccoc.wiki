How we use Redis and Lua to rate limit requests per second
AUGUST 28, 2018
Very early in building the telecom platform at CALLR, we needed to implement rate limiting for calls and API requests.

You probably know the story of lazy developers that fetch items on the API within a loop, for ∞. We also have call centers that use auto dialers badly configured ; they send too many calls per second (CPS). They think that the more “simultaneous” calls they send, the more calls they will “process”. Anyway, we implemented:

Rate-limiting from upstream carriers and customers: calls above the limit are rejected,
Rate-limiting to downstream carriers: calls above the limit are delayed (queued) or rejected if the wait is too long.
We needed to use a rolling time window of 1 second. The rolling window is an essential requirement, as it allows fair distribution over time, avoiding spikes every other second.

Given a limit of 10 calls per second, we do not want the user to be able to send 10 calls at 00:42:00.999 and 10 calls at 00:42:01.000. Using a rolling window, we make sure that the limit is respected at any given 1-second time window.

Here is another example:

rolling window
Rolling time window illustrated
This illustration shows that it all depends on when you look back 1 second, and you cannot be more precise than a rolling window.

Our platform is distributed: calls are processed by a pool of servers. This means we cannot keep counters “locally”, we have to use “centralized” counters.

We chose Redis, with its powerful Lua scripting and clustering capabilities. Lua scripts run by Redis are extremely fast, and also atomic. Therefore they can safely be used by concurrent processes.

The implementation
For our needs, we implemented the [token bucket](https://en.wikipedia.org/wiki/Token_bucket) and the [leaky bucket](https://en.wikipedia.org/wiki/Leaky_bucket) algorithms in Redis scripts in Lua.

The token bucket algorithm in Redis and Lua
We use this algorithm when we simply want to reject calls that are above a given limit. We wrote 2 scripts:

one script to add an event to a list of “token buckets”
one script to get the current size (number of events) of a “token bucket”
A “bucket” has a pre-defined size (the number of calls per second we want to allow), and contains tokens (that represent events, like calls or API requests).

Here is the add script:

-- Redis script to add an event to a token bucket
-- see https://medium.com/callr-techblog/rate-limiting-for-distributed-systems-with-redis-and-lua-eeea745cb260
-- (c) Florent CHAUVEAU <florent.chauveau@gmail.com>

local ts = tonumber(ARGV[1])

-- set the token bucket to 1 second (rolling)
local min = ts -1

-- iterate overs keys
for i,key in pairs(KEYS) do
    -- remove tokens < min
    redis.call('ZREMRANGEBYSCORE', key, '-inf', min)

    -- add a new token (ts)
    redis.call('ZADD', key, ts, ts)

    -- make the key expire in 10s
    redis.call('EXPIRE', key, 10)
end
[view raw](https://gist.github.com/florentchauveau/35b1ed9885ade9f1c2cd6fc5577fbb4f/raw/9628389615650cc5d528252a2b8e5230aef924e8/bucket_add.lua)[bucket_add.lua ](https://gist.github.com/florentchauveau/35b1ed9885ade9f1c2cd6fc5577fbb4f#file-bucket_add-lua)hosted with ❤ by [GitHub](https://github.com/)
Quite simple right?

The script needs one argument: the timestamp of the event. It should be the Unix time with below-second precision. Like date +%s.%N : 1535457633.818637500. What ever format you choose, it is important that the values can be compared as numerics, because we use Redis sorted sets.

The script makes it easy to fill many buckets at a time: pass the buckets as Redis keys.

Every time we add an event to a bucket, we first remove the events that are past the current second with ZREMRANGEBYSCORE, to keep the sets small (more on that later).

Then we add the token with ZADD. Finally, we set an EXPIRE on each bucket we update, however that’s not mandatory. (We prefer self deleting keys to have a clean Redis keyspace.)

Redis sorted sets allow us to easily add and remove tokens based on time, with nanosecond precision.

ZREMRANGEBYSCORE does all the job, by clearing tokens that are below a certain “score”; in our case, 1 second in the past. Because we are using sub second precision, we keep a rolling window of 1 second in the bucket.

Let’s have an example. This is the bucket RT/CPS/OUT/PEER:45 at 1535458825.374375802:

pa2-rediscore42 ~ $ date +%s.%N && redis-cli ZRANGE RT/CPS/OUT/PEER:45 0 -1
1535458825.374375802
1) "1535458824.5664001"
2) "1535458824.6389999"
3) "1535458825.2572"
4) "1535458825.3072"
We have 4 events in the bucket. The oldest is at 1535458824.5664001 and the earliest is at 1535458825.3072. They are all within 1 second of 1535458825.374375802 (the current time).

Now, let’s have a look a few milliseconds later. The time is now 1535458825.632840728 (less than 1 second after our previous query):

pa2-rediscore42 ~ $ date +%s.%N && redis-cli ZRANGE RT/CPS/OUT/PEER:45 0 -1
1535458825.632840728
1) "1535458824.6389999"
2) "1535458825.2572"
3) "1535458825.3072"
4) "1535458825.4689"
5) "1535458825.5662999"
6) "1535458825.6162999"
We now have 6 events in the bucket. But did you notice that 1535458824.5664001 is gone? Of course it is! it’s more than 1 second away from the current time 1535458825.632840728. It was removed by ZREMRANGEBYSCORE. The oldest event is now at 1535458824.6389999, that’s still within 1 second of the current time.

To get the current size of a token bucket, this is the script:

-- Redis script to get the size of a token bucket
-- see https://medium.com/callr-techblog/rate-limiting-for-distributed-systems-with-redis-and-lua-eeea745cb260
-- (c) Florent CHAUVEAU <florent.chauveau@gmail.com>

local ts  = tonumber(ARGV[1])
local key = KEYS[1]

-- remove tokens < min (older than now() -1s)
local min = ts -1

redis.call('ZREMRANGEBYSCORE', key, '-inf', min)
return redis.call('ZCARD', key)
[view raw](https://gist.github.com/florentchauveau/18fb5279db0eace78b4828e8282aa56b/raw/60d214a8d675220701271406c53ab78d984c1335/bucket_get.lua)[bucket_get.lua ](https://gist.github.com/florentchauveau/18fb5279db0eace78b4828e8282aa56b#file-bucket_get-lua)hosted with ❤ by [GitHub](https://github.com/)
As usual, the script needs the timestamp as a argument. Pass the bucket name as a key.

As you might have guessed, all we have to do is call ZREMRANGEBYSCORE to remove tokens older than 1 second in the past, and read the bucket size with ZCARD. This will give us the number of events in the past second.

Remember Redis scripts are atomic, which means that nothing can happen when one script is running.

You might wonder why we call ZREMRANGEBYSCORE in the add script. And you are right. This is not needed per se. An simpler implementation could ZADD when adding and ZREMRANGEBYSCORE+ZCARD when reading. But what would happen if you kept adding without ever reading? The bucket would grow indefinitely, and at some point, you would use all memory. That is why we remove old tokens when adding.

This is it for the token bucket! The usage is really simple: call the add script to fill buckets. Call the get script to read one bucket size.

The leaky bucket algorithm in Redis and Lua
The goal is to send calls to downstream carriers with a constant rate, with calls above the rate limit being queued (thus delayed), or rejected if the queue is too big.

The implementation is quite simple.

Let’s say that you want to respect 4 calls per second at a constant rate. Between each call, we must respect 1/4 second (250ms):

00:42:00.000
00:42:00.250
00:42:00.500
00:42:00.750
When we need to add an event to a leaky bucket, we “place it” at the next “slot” available with ZADD. Then we return the “offset”: the time we must wait in order to achieve a constant rate.

Here is the code.

-- Redis script to implement a leaky bucket
-- see https://medium.com/callr-techblog/rate-limiting-for-distributed-systems-with-redis-and-lua-eeea745cb260
-- (c) Florent CHAUVEAU <florent.chauveau@gmail.com>

local ts  = tonumber(ARGV[1])
local cps = tonumber(ARGV[2])
local key = KEYS[1]

-- remove tokens < min (older than now() -1s)
local min = ts -1
redis.call('ZREMRANGEBYSCORE', key, '-inf', min)

local last = redis.call('ZRANGE', key, -1, -1)

local next = ts

if type(last) == 'table' and #last > 0 then
  for key,value in pairs(last) do
    next = tonumber(value) + 1/cps
    break -- break at first item
  end
end

if ts > next then
  -- the current ts is > than last+1/cps
  -- we'll keep ts
  next = ts
end

redis.call('ZADD', key, next, next)

return tostring(next - ts)
[view raw](https://gist.github.com/florentchauveau/4396797e4668bccf80294a27f0b2a76b/raw/c2d7efb934371864200a7fff7d95df8fab29919a/leaky_bucket.lua)[leaky_bucket.lua ](https://gist.github.com/florentchauveau/4396797e4668bccf80294a27f0b2a76b#file-leaky_bucket-lua)hosted with ❤ by [GitHub](https://github.com/)
As usual, the timestamp of the event is passed as an argument. This time, we also the need rate that needs to be respected (second argument).

The bucket is passed as a key.

Like the token bucket algorithm, every time we add an event we remove older tokens. Then, we fetch the last event in the queue with ZRANGE, and we add our own event at last + 1/rate.

In the end, we return the difference of time between the slot chosen, and the current time.

The application calling the script MUST respect the time to wait before actually doing the “event”!

Before running this script, we read the queue “length”, by reading the top item (ZRANGE KEY -1 -1) and comparing with the current time. If the queue is too big, meaning the wait is too long, we reject the call (actually we might send this call to another carrier).

This is it!

Gists
The scripts are available as gist here:

[token bucket add](https://gist.github.com/florentchauveau/35b1ed9885ade9f1c2cd6fc5577fbb4f)
[token bucket get](https://gist.github.com/florentchauveau/18fb5279db0eace78b4828e8282aa56b)
[leaky bucket](https://gist.github.com/florentchauveau/4396797e4668bccf80294a27f0b2a76b)
We’ve been using them for about two years, and it has been working great, even with tens of thousands of events per second.

Let us know what you think!

Other solutions
[Basic Rate Limiting from Redis Labs](https://redislabs.com/redis-best-practices/basic-rate-limiting/): very basic. Might be enough if you need to limit per minute or per hour. No rolling window.
[Redis-cell](https://github.com/brandur/redis-cell): a redis module that provides rate limiting using a GCRA algorithm. Best suited for HTTP requets with “per minute”/“per hour” limits.
[Better rate limiting with Redis sorted sets](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/): very well explained. Javascript implementation using MULTI. Inspiration for our implementation in Lua.