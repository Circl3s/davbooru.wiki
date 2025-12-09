# Authorization, favourites, and sync

DAVbooru itself does not authorize or store any information about the user, it only locks any features that permanently alter its database behind a global admin password set at startup (same credentials it uses to index files). It's actually the WebDAV server itself that prompts the user for credentials and decides whether to allow them to access the files or not. Since DAVbooru does not store any information about the user, storing their preferences and favourites in a persistent manner is tricky. By default, user preferences and favourites are **stored locally in the browser**, but users can **opt-in to enable backup and syncing** of their data to a remote server.

## How does syncing work?

Your browser will store a copy of your local data on the very same WebDAV server that DAVbooru uses. Every time you make a meaningful change to your local state (adding a favourite, changing your theme, etc.), the browser will upload the new copy of your data to the specified path on the WebDAV server, and any time you access the site, the browser will download the latest copy of your data from the WebDAV server. **This may require additional configuration of the [CORS policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) of the WebDAV server to allow the browser to access it.** This will let you keep your data in sync across multiple devices.

## How do I enable syncing?

#### 1. Enable the option in the settings

Go to the [preferences](/settings) page and enable the "Sync over WebDAV" option.

#### 2. Set the desired path on the WebDAV server

You probably want to use your personal folder nobody else has access to. A `davbooru.json` file will be created in that folder, containing your preferences and favourites.

#### 3. Choose an appropriate initial sync option

When sync is enabled, the `Save` button will be replaced with two options: `Save to cloud` and `Sync with cloud`. Choosing the wrong option can result in data loss, so be careful (although any reputable WebDAV server should probably keep a history of changes).

- `Save to cloud` will overwrite (or create) the remote file with the current state of your local data. Use this if you are setting up sync for the first time and want your current configuration to be backed up and replicated on other devices.
- `Sync with cloud` will download the remote file and overwrite your local data. Use this if you are configuring a new device and want to replicate the data already stored on the cloud. This can also be used if your data ever becomes out of sync for some reason.
