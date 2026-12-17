# Moving a Rails app off Pusher

If your Rails app publishes events with the [`pusher` gem](https://github.com/pusher/pusher-http-ruby) and the browser subscribes with [pusher-js](https://github.com/pusher/pusher-js) or Laravel Echo, you can move to AnyCable in two steps:

1. **Swap the server.** AnyCable speaks the [Pusher protocol](../anycable-go/pusher.md), so you change connection settings in two places: the gem initializer and the JavaScript client. Channel names, events, your `/pusher/auth` action and your `Pusher.trigger` calls stay as they are.
2. **Optionally, move features to Action Cable or Turbo Streams.** That's where you get [reliable streams](../anycable-go/reliable_streams.md): clients that drop and reconnect receive the messages they missed. The Pusher protocol has no way to resume a stream.

Step 1 is a configuration change you can roll out gradually and roll back. Step 2 can happen feature by feature, on the same AnyCable server.

## Check what your app uses

We tested this path with `pusher` gem 2.1.1, pusher-js 8.6.0 and AnyCable 1.6.23.

These work unchanged:

- Public, private and presence channels.
- `Pusher.authenticate` in your auth action. AnyCable issues socket IDs in the format the gem validates.
- `Pusher.trigger` to one channel or an array of channels, including the `socket_id` option to skip the sender.
- Client events (`client-*`) on private and presence channels.
- `Pusher.channel_users` for presence channels.
- End-to-end encrypted channels (`private-encrypted-*`). The gem encrypts each payload with your `encryption_master_key_base64`, and AnyCable relays it to pusher-js still encrypted.

These are not available, so find them before you switch:

| Feature | In AnyCable |
|---------|-------------|
| `Pusher.trigger_batch` | Responds with 200 but delivers nothing ([#365](https://github.com/anycable/anycable/issues/365)). Replace it with `Pusher.trigger` calls. |
| `Pusher.channels`, `Pusher.channel_info` | 404 |
| Webhooks (channel occupied/vacated, member added/removed, client events) | Not sent |
| User authentication (`pusher.signin()`, `Pusher.authenticate_user`) and server-to-user events | The server ignores the sign-in request, so it never completes |
| Cache channels (`cache-*`) | Subscribing works as a regular channel; no cached event and no `pusher:cache_miss` |
| Watchlist events, terminating connections over the API | Not available |

A quick search shows most of them:

```sh
git grep -nE "trigger_batch|channel_info|Pusher\.channels|authenticate_user|signin|cache-|webhook" -- app config lib
```

Presence works with three differences:

- **Pass `user_id` as a string.** The gem's own doc comment uses `user_id: current_user.id`, an Integer. AnyCable 1.6.23 can't parse a numeric `user_id`, and the subscription hangs without an error ([#364](https://github.com/anycable/anycable/issues/364)). Use `current_user.id.to_s`.
- **Your own connection receives `pusher:member_added` for itself** right after subscribing ([#366](https://github.com/anycable/anycable/issues/366)). Soketi and Laravel Reverb send it only to the other members. If a handler shows a "joined" notice, skip the event when `member.id === channel.members.me.id`.
- **`pusher:member_removed` arrives after the presence TTL** (15 seconds by default) when a client disconnects without unsubscribing. Tune it with `--presence_ttl`. A user with several open tabs counts as one member, as on Pusher.

## Step 1: Switch servers

### Run AnyCable in Pusher mode

Install the server (see [Quick start](../quickstart.md#install) for other options):

```sh
brew install anycable-go
```

Start it with your Pusher credentials:

```sh
anycable-go \
  --pusher_app_id=$PUSHER_APP_ID \
  --pusher_app_key=$PUSHER_KEY \
  --pusher_secret=$PUSHER_SECRET \
  --broker=memory

INFO Handle Pusher WebSocket connections at http://localhost:8080/app/<key>
INFO Handle Pusher API requests at http://localhost:8080/apps/<app-id>/
```

The same settings are available as environment variables: `ANYCABLE_PUSHER_APP_ID`, `ANYCABLE_PUSHER_APP_KEY`, `ANYCABLE_PUSHER_SECRET` and `ANYCABLE_BROKER`.

Notes:

- **Presence channels need a broker.** Without `--broker=memory` (or `--presets=broker`), presence subscriptions never confirm ([#367](https://github.com/anycable/anycable/issues/367)). The memory broker keeps presence on one node. To run several AnyCable nodes with presence, use [AnyCable Pro](../pro.md) with `--broker=redis` (see [Presence](../anycable-go/presence.md)).
- **Reusing the Pusher app ID, key and secret lets you move users over gradually.** Your auth action signs with the same secret, so its signatures are valid on both Pusher and AnyCable. Once all traffic is on AnyCable, rotate to new credentials.
- **The HTTP API listens on the WebSocket port by default.** Requests must be signed with your secret. To keep the API on a private network, move it to its own port with `--pusher_api_port`.
- **Pusher-mode connections don't call your Rails app.** Authorization stays in your auth action, and there's no RPC server to run.

### Point the gem at AnyCable

Set the gem's host with `Pusher.url`:

```ruby
# config/initializers/pusher.rb
Pusher.url = ENV.fetch("PUSHER_URL")
# development: http://<key>:<secret>@localhost:8080/apps/<app-id>
# production:  https://<key>:<secret>@ws.example.com/apps/<app-id>
```

If your initializer sets `Pusher.cluster`, remove that line: the `cluster=` setter overwrites `Pusher.host` with `api-<cluster>.pusher.com`, whatever order you set them in.

Your auth action stays the same, apart from the string `user_id`:

```ruby
class PusherController < ApplicationController
  def auth
    channel = params[:channel_name]

    if channel.start_with?("presence-")
      render json: Pusher.authenticate(channel, params[:socket_id], {
        user_id: current_user.id.to_s,
        user_info: {name: current_user.name}
      })
    else
      render json: Pusher.authenticate(channel, params[:socket_id])
    end
  end
end
```

Broadcasting doesn't change:

```ruby
Pusher.trigger("private-account-#{account.id}", "invoice-paid", {id: invoice.id})
```

### Point the client at AnyCable

Add the AnyCable host to your pusher-js options:

```js
import Pusher from "pusher-js";

const pusher = new Pusher(PUSHER_KEY, {
  cluster: "mt1", // required by pusher-js 8; ignored when wsHost is set
  wsHost: "ws.example.com",
  wssPort: 443,
  forceTLS: true,
  enabledTransports: ["ws", "wss"],
  channelAuthorization: {endpoint: "/pusher/auth"},
});
```

pusher-js 8 throws `Options object must provide a cluster` if `cluster` is missing, so keep it. For local development, use `wsHost: "localhost"`, `wsPort: 8080` and `forceTLS: false`.

### Roll out gradually

Because the auth action signs for both servers, you can move users over in batches. Render the WebSocket host per user (for example, behind a feature flag), and publish each event to both servers until the switch is complete:

```ruby
# config/initializers/pusher.rb
PUSHER_HOSTED = Pusher::Client.new(
  app_id: ENV["PUSHER_APP_ID"], key: ENV["PUSHER_KEY"],
  secret: ENV["PUSHER_SECRET"], cluster: ENV["PUSHER_CLUSTER"], use_tls: true
)
ANYCABLE = Pusher::Client.from_url(ENV.fetch("ANYCABLE_PUSHER_URL"))

def broadcast(channel, event, data)
  [PUSHER_HOSTED, ANYCABLE].each { |client| client.trigger(channel, event, data) }
end
```

Clients connected to either server receive every event. When the flag covers all users, remove the hosted client and rotate the credentials.

If anything goes wrong, turn the flag off: clients reconnect to Pusher on the next page load.

## Step 2: Move features to Action Cable or Turbo Streams

The same AnyCable process serves Action Cable clients at `/cable` alongside Pusher clients at `/app/<key>`, so you can migrate one feature at a time:

- **Turbo Streams.** For server-rendered updates, `turbo_stream_from` plus `broadcast_*_to` with [signed streams](../anycable-go/signed_streams.md) needs no channels code and no RPC. See [Hotwire](../guides/hotwire.md).
- **Channels.** For custom logic, install `anycable-rails` and follow [Getting started](./getting_started.md). Presence and whispers have Action Cable equivalents in [Rails extensions](./extensions.md).
- **Reliability.** Use the [AnyCable JS client](../guides/client-side.md) to get [reliable streams](../anycable-go/reliable_streams.md) and resumable sessions. The Pusher protocol offers neither.

When the last Pusher feature is moved, remove the `pusher` gem, pusher-js and the `--pusher_*` flags.
