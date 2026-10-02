The mod comes with a general configuration file for default options or other unrelated settings.

It's located at `config/mhs_discord_integration/general.json`.

In there, you can customize:
- `maxRetries`: How many times should a Webhook try to re-send in case it fails the first time. Be aware setting it too high can lead to rate limiting. The default is `3`.
- `defaultAvatarUrl`: Setting the avatar on every event can be annoying, especially if it's a long string. If you plan to use one multiple times, you can set it here and every other per-event avatar setting using `default` will use this one; changing it from `default` to its own link will override the avatar.