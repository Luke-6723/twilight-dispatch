# twilight-dispatch

A standalone Discord gateway service, written in Rust with
[twilight](https://github.com/twilight-rs/twilight). It holds your bot's gateway
connection so that the rest of the bot does not have to:

- every gateway event is published to an AMQP broker (LavinMQ or RabbitMQ)
- guilds, channels, roles, members and more are cached in Redis
- your services send gateway commands and channel messages back through a queue

Your bot's own code can then restart, scale out or be written in any language
without dropping the connection to Discord.

```text
                 events                     exchange "gateway"
  Discord  ---------------->  twilight-  ---------------------->  your
  gateway  <----------------  dispatch   <----------------------  services
                commands          |          queue "gateway.send"     |
                                  |                                   |
                                  +------->  Redis state cache  <-----+
                                    writes                       reads
```

> **This is a fork.** It comes from
> [top-stats/twilight-dispatch](https://github.com/top-stats/twilight-dispatch),
> itself a fork of the original
> [chamburr/twilight-dispatch](https://github.com/chamburr/twilight-dispatch),
> and only carries features we need ourselves. Please send feature requests to
> the original repository.

**Contents:** [Quick start](#quick-start) · [Configuration](#configuration) ·
[Receiving events](#receiving-events) · [Sending commands](#sending-commands) ·
[Reading the cache](#reading-the-cache) · [Monitoring](#monitoring) ·
[Operations](#operations) · [Troubleshooting](#troubleshooting) ·
[Development](#development)

## Quick start

You need Docker and a bot token from the
[Discord Developer Portal](https://discord.com/developers/applications).

1. Create your configuration and set `BOT_TOKEN` in it:

   ```bash
   cp .env.example .env
   ```

   The example's `INTENTS=32767` includes the privileged **Presence** and
   **Server Members** intents. Enable both for your bot in the Developer Portal
   (Bot, Privileged Gateway Intents), or Discord closes the connection with code
   4014.

2. Save this as `docker-compose.yml`:

   ```yaml
   services:
     redis:
       image: redis:7.4-alpine

     lavinmq:
       image: cloudamqp/lavinmq:2.10.1
       ports:
         - "127.0.0.1:5672:5672"
         - "127.0.0.1:15672:15672" # management UI, guest / guest

     dispatch:
       build: .
       env_file: .env
       environment:
         REDIS_HOST: redis
         RABBIT_HOST: lavinmq
       ports:
         - "127.0.0.1:8005:8005"
       depends_on: [redis, lavinmq]
       # The first connection to the broker is not retried, so let Docker
       # start the service again if the broker was not ready yet.
       restart: unless-stopped
       stop_grace_period: 30s
   ```

3. Start it, and check that it is healthy:

   ```bash
   docker compose up --build -d
   docker compose logs -f dispatch
   curl http://127.0.0.1:8005/healthcheck   # {"status":"OK"}
   ```

Events now arrive in the `gateway.recv` queue. To run the service without
Docker, start Redis and a broker, then use `cargo run --release`. It reads `.env`
from the working directory. The toolchain is pinned in `rust-toolchain.toml`, and
a C compiler is needed for two dependencies (`ring` and `zstd`).

## Configuration

Settings are environment variables, or lines in a `.env` file.
[`.env.example`](.env.example) documents every one of them; these are the ones
you are most likely to change. An empty value counts as unset.

The **Default** column is what applies when a variable is unset. `.env.example`
sets some of them to something else: most `STATE_*` caches are off by default and
on in the example.

**Required**

| Variable | Meaning |
| --- | --- |
| `BOT_TOKEN` | Discord bot token |
| `INTENTS` | Gateway intents as a number. Message text also needs `MESSAGE_CONTENT` (32768), which the example does not include |
| `RABBIT_HOST` or `AMQP_URL` | The broker. With `RABBIT_HOST`, also `RABBIT_PORT`, `RABBIT_USERNAME`, `RABBIT_PASSWORD` and `RABBIT_VHOST` |
| `REDIS_HOST` or `REDIS_URL` | Redis. With `REDIS_HOST`, also `REDIS_PORT`, `REDIS_USERNAME`, `REDIS_PASSWORD` and `REDIS_DB` |

**Shards and sessions**

| Variable | Default | Meaning |
| --- | --- | --- |
| `SHARDS_TOTAL` | Discord's recommendation | Shard count of the whole bot |
| `SHARDS_START`, `SHARDS_END` | all shards | Shards this process runs. `SHARDS_END` is inclusive: `0` and `1` of `2` runs both |
| `RESUME` | `true` | Resume sessions after a restart. Only works when `SHARDS_TOTAL` is set and unchanged |

**Events**

| Variable | Default | Meaning |
| --- | --- | --- |
| `DEFAULT_QUEUE` | `true` | Declare the `gateway.recv` queue, bound to every event |
| `AMQP_CONFIRMS` | `false` | Wait for the broker to confirm every event. Safer but slower, see [Operations](#operations) |
| `WORKERS` | `32` | Workers that cache and publish events in parallel (1 to 1024) |

**State cache**

| Variable | Default | Meaning |
| --- | --- | --- |
| `STATE_ENABLED` | `true` | Keep the cache at all |
| `STATE_MEMBER`, `STATE_MESSAGE`, `STATE_PRESENCE`, `STATE_EMOJI`, `STATE_VOICE` | `false` | Cache this kind of object. Guilds, channels, threads and roles are always cached |
| `STATE_MEMBER_TTL`, `STATE_MESSAGE_TTL` | `0` | Milliseconds until a cached member or message expires, `0` for never |
| `STATE_OLD` | `false` | Add the previous cached value to events as `old` |
| `REQUEST_MEMBERS` | on with the Server Members intent | Request the whole member list of every guild at each start |
| `MEMBER_REFRESH_HOURS` | `24` | Request each guild's members again this often, `0` for never |

**Monitoring and extras**

| Variable | Default | Meaning |
| --- | --- | --- |
| `PROMETHEUS_HOST`, `PROMETHEUS_PORT` | `0.0.0.0`, `8005` | Address of `/metrics` and `/healthcheck` |
| `RUST_LOG` | `info` | Log filter, for example `info,twilight_gateway=debug` |
| `LOG_CHANNEL`, `LOG_GUILD_CHANNEL` | off | Discord channel ids that get shard status messages, and guild joins and leaves |
| `DISCORD_API_PROXY`, `DISCORD_GATEWAY_URL` | Discord | Use a REST or gateway proxy |
| `TOPGG_TOKEN` | off | Post server and shard counts to top.gg every `TOPGG_INTERVAL_SECS` (`900`) |

## Receiving events

Every dispatch event goes to the durable topic exchange `gateway`, with the event
name as the routing key (`MESSAGE_CREATE`, `GUILD_MEMBER_ADD`, ...). The body is
JSON:

```json
{
  "op": 0,
  "t": "MESSAGE_UPDATE",
  "d": { "id": "2001", "channel_id": "1003", "content": "edited" },
  "old": { "id": "2001", "channel_id": "1003", "content": "hello" }
}
```

- `d` is exactly what Discord sent (shortened here).
- `old` is only there with `STATE_OLD=true`, when the previous value was cached.
- The `message_id` property is `shard:session:sequence`. An event can arrive
  twice, for example after a restart, so use it to skip duplicates.

A minimal consumer in Python, with [pika](https://pypi.org/project/pika/):

```python
import json
import pika

connection = pika.BlockingConnection(
    pika.URLParameters("amqp://guest:guest@127.0.0.1:5672/%2f")
)
channel = connection.channel()

for method, properties, body in channel.consume("gateway.recv"):
    event = json.loads(body)
    print(event["t"], properties.message_id)
    channel.basic_ack(method.delivery_tag)
```

`gateway.recv` is the quickest way to start. For more than one service, declare a
queue for each and bind it to the events it needs:

- Bind event names one by one, or `#` for all of them. Patterns such as `GUILD_*`
  do not work: AMQP wildcards only match whole words between dots.
- Set `DEFAULT_QUEUE=false` and delete `gateway.recv` when nothing reads it. It has
  no length limit, so it keeps growing.
- Events of one guild are published in order. Several consumers on the same queue
  share its events and lose that order.

[`examples/discordpy`](examples/discordpy) is a larger example that puts
discord.py on top of the queue and the cache.

## Sending commands

Publish JSON to the `gateway.send` queue (default exchange, routing key
`gateway.send`). `op` says what to do:

| `op` | Action | Fields |
| --- | --- | --- |
| `0` | Send a gateway command through a shard | `shard`, `data` |
| `1` | Reconnect a shard, which resumes its session | `shard` |
| `2` | Post a message to a channel | `data` |

A guild's shard is `(guild_id >> 22) % SHARDS_TOTAL`.

**Gateway command**, here a voice channel join:

```json
{
  "op": 0,
  "shard": 0,
  "data": {
    "op": 4,
    "d": {
      "guild_id": "123456789012345678",
      "channel_id": "234567890123456789",
      "self_mute": false,
      "self_deaf": false
    }
  }
}
```

`data` is the payload Discord gets, at most 4096 bytes. Its own `op` must be one
of 3 (presence update), 4 (voice state), 8 (request guild members), 31 (request
soundboard sounds) or 43 (request channel info).

**Channel message**, posted once through Discord's REST API:

```json
{
  "op": 2,
  "data": {
    "channel_id": "123456789012345678",
    "content": "Hello!",
    "embeds": [{ "title": "Title", "description": "Text" }],
    "components": [
      {
        "type": 1,
        "components": [
          { "type": 2, "style": 5, "label": "Open", "url": "https://example.com" }
        ]
      }
    ]
  }
}
```

A message needs `content` or `embeds`. The only buttons allowed are link buttons,
other fields are rejected, and mentions never ping anyone.

There is no reply to a command. Invalid ones are dropped with a warning in the
log, and a message that Discord refuses is not retried. Count both with the
`gateway_commands` metric. All limits are listed under
[Posting messages](docs/OPERATIONS.md#posting-messages-op-2).

## Reading the cache

With `STATE_ENABLED`, Redis holds these keys. Values are JSON strings. Only read
them: the service owns them.

| Key | Holds | Cached with |
| --- | --- | --- |
| `bot_user` | The bot's own user | always |
| `guild:<guild>` | The guild. Its channels, roles, emojis, members, presences and voice states are empty lists here and have their own keys | always |
| `channel:<channel>` | A guild or private channel | always |
| `thread:<guild>:<thread>` | An active thread | always |
| `role:<guild>:<role>` | A role | always |
| `emoji:<guild>:<emoji>` | An emoji | `STATE_EMOJI` |
| `member:<guild>:<user>` | A member | `STATE_MEMBER`, the bot's own always |
| `presence:<guild>:<user>` | The presence of a member who is not offline | `STATE_PRESENCE` |
| `voice:<guild>:<user>` | A voice state | `STATE_VOICE` |
| `message:<channel>:<message>` | A message | `STATE_MESSAGE` |

Sets list the keys, so you never need `KEYS` or `SCAN`:

| Set | Lists |
| --- | --- |
| `<type>_keys`, such as `guild_keys` or `member_keys` | Every key of that type |
| `guild_keys:<guild>` | Everything cached under a guild, except messages |
| `thread_keys:<guild>` | The active threads of a guild |
| `channel_keys:<channel>` | The cached messages of a channel or thread |

For example, with `redis-cli`:

```bash
SCARD guild_keys                     # how many guilds the bot is in
GET guild:123456789012345678         # one guild
SMEMBERS guild_keys:123456789012345678
```

The cache is updated before an event is published, so a consumer that gets an
event can already read its result, unless Redis was failing at that moment. Use `member_count` in the guild for its size:
member keys can be incomplete, above all with a TTL.

The service also writes `gateway_statuses` (status and latency of every shard),
`gateway_shards` (the shard total) and `gateway_started` (the last start).

## Monitoring

**`GET /healthcheck`** returns 503 only when a restart would help, which is when a
shard is stuck. A broker outage, or a shard that Discord closed for good, is
reported under `warnings` with status 200. The Docker image runs this check as its
`HEALTHCHECK`.

**`GET /metrics`** is for Prometheus. The metrics worth an alert:

| Metric | Look out for |
| --- | --- |
| `gateway_shard_fatal{shard}` | `1`: Discord closed the shard and it will not reconnect |
| `gateway_shard_silence_seconds{shard}` | Rising: the shard receives nothing |
| `amqp_connected` | `0`: no broker connection |
| `amqp_publish_failures` | Rising: events are being lost |
| `state_update_errors{reason}` | Rising: cache updates fail or are skipped, so the cache is out of date |

Others cover events (`gateway_events`), shards (`gateway_shards`,
`gateway_statuses`, `gateway_latencies`), commands (`gateway_commands{result}`),
member requests (`gateway_member_requests{result}`) and the size of the cache
(`state_guilds`, `state_members`, ...).

## Operations

[`docs/OPERATIONS.md`](docs/OPERATIONS.md) explains each of these in detail.

- **Restarts.** On SIGTERM the service closes its shards so that they can be
  resumed, publishes what is queued and saves the sessions. Set
  `stop_grace_period: 30s`, as Docker only waits 10 s by default. The next start
  resumes where it stopped if it comes within a few minutes and `SHARDS_TOTAL` is
  set and unchanged.
- **Outages.** Redis and the broker are reconnected automatically. While Redis is
  down, events are still published, without cache updates. While the broker is
  down, publishing waits up to 20 s, and events after that are dropped until it
  is back.
- **Delivery.** By default a broker crash can lose the events written to it last.
  `AMQP_CONFIRMS=true` closes that gap, but each worker then waits for a disk sync
  per event: about 200 events/s per worker on a dev machine.
- **Throughput.** Raise `WORKERS` when the log says `Event queue is full`, above
  all with confirms on. One guild always uses one worker, so this does not speed
  up a single busy guild. Each worker can hold 1024 events in memory.
- **Several processes.** Give each process its own `SHARDS_START` and
  `SHARDS_END`, with the same `SHARDS_TOTAL`, Redis database and broker. Commands
  reach the right process by themselves. Never run the same shard twice, not even
  during a rolling update: nothing prevents it, and every event would be published
  twice.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Exits with `missing environment variable ...` or `invalid environment variable ...` | The message names the variable and what it accepts |
| Exits at startup, though the settings are right | Redis, the broker and Discord must all be reachable at startup. Run it with a restart policy |
| A shard is `FatallyClosed` with code 4014 | A privileged intent in `INTENTS` is not enabled in the Developer Portal |
| A shard is `FatallyClosed` with code 4004 or 4013 | Wrong token (4004) or invalid `INTENTS` (4013) |
| `content` is empty in message events | `INTENTS` lacks `MESSAGE_CONTENT` (add 32768), which is privileged too |
| Members are missing from the cache | `STATE_MEMBER` is off, `STATE_MEMBER_TTL` expired them, or `INTENTS` lacks Server Members |
| Every restart starts new sessions | `SHARDS_TOTAL` is unset or changed, `RESUME=false`, or Redis lost its data |
| A command has no effect | Look for a warning in the log and at `gateway_commands{result="invalid"}` |

## Development

```bash
scripts/test.sh                 # everything, needs only Docker
scripts/test.sh --test cache    # one test file
```

The script starts throwaway Redis and LavinMQ containers and runs the formatter,
clippy, rustdoc and all tests. Plain `cargo test` skips the integration tests
unless `TEST_REDIS_URL` and `TEST_AMQP_URL` are set (the broker outage tests also
need `TEST_AMQP_HTTP`, the address of LavinMQ's management API).

> **Warning:** the integration tests flush the Redis databases they use. Never
> point `TEST_REDIS_URL` at a Redis you care about.

| Path | What is there |
| --- | --- |
| `src/gateway/` | Shards, sessions, identify turns, member requests and the event workers |
| `src/cache/` | The Redis state cache |
| `src/amqp.rs`, `src/commands.rs` | Publishing events, and handling `gateway.send` |
| `src/config.rs` | Every setting, with its default and checks |
| `src/metrics.rs` | `/metrics` and `/healthcheck` |
| `src/constants.rs` | Names of the exchanges, queues and Redis keys |
| `tests/` | Integration tests. The snapshots in `tests/snapshots/` pin the message and cache formats |
| `vendor/` | Patched copies of two twilight crates |

**CI** (`.github/workflows/docker.yml`) runs the same checks on every push and pull
request, and fails when line coverage of `src/` drops below 97%. Pushes to `main`
and tags also build the Docker image and push it to
`ghcr.io/<owner>/twilight-dispatch`. That job needs a self-hosted runner. Nothing
is deployed automatically.

**Upgrading twilight:** `twilight-model` and `twilight-gateway` are built from
`vendor/`, through `[patch.crates-io]` in `Cargo.toml`. Apply the patches listed in
[`vendor/twilight-model/PATCHES.md`](vendor/twilight-model/PATCHES.md) and
[`vendor/twilight-gateway/PATCHES.md`](vendor/twilight-gateway/PATCHES.md) to the
new version. `tests/repo_files.rs` checks that patches and lists still match.
Dependabot proposes updates for most other crates and for the GitHub Actions.

## License

[ISC](LICENSE)
