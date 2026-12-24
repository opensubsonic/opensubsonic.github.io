---
title: "PlaybackMedia"
linkTitle: "PlaybackMedia [OS]"
opensubsonic:
- Extension
description: >
  Describes the media of a playback, independent of the server.
---

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
  "title": "Example Song",
  "artist": "Example Artist",
  "album": "Example Album",
  "duration": 227,
  "musicBrainzId": "189002e7-3285-4e2e-92a3-7f6c30d407a2",
  "isrc": ["USSM18300073"],
  "externalIds": [
    { "source": "spotify", "id": "6rqhFgbbKwnb9MLmUQDhG6" },
    { "source": "deezer", "id": "363747251" }
  ]
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

| Field | Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `title` | `string` | **Yes** | **Yes** | The media name. |
| `artist` | `string` | No | **Yes** | The artist name. |
| `album` | `string` | No | **Yes** | The album name. |
| `duration` | `int` | No | **Yes** | The duration of the media in seconds. |
| `musicBrainzId` | `string` | No | **Yes** | The track MusicBrainzID. |
| `isrc` | Array of `string` | No | **Yes** | The track ISRC(s). |
| `externalIds` | Array of [`ExternalId`](../../responses/externalid) | No | **Yes** | The IDs of the song at other services. |

The fields have the same names and values as in [`Child`](../../responses/child). Clients copy what the server gave them. They do not look anything up, and leave out what they do not have.

A `mediaId` only has a meaning on the server it comes from. These fields identify the media without that server, so an entry stays useful when the media is deleted, gets a new ID, or the history is moved to another server.
