---
title: "PlaybackHistoryEntry"
linkTitle: "PlaybackHistoryEntry [OS]"
opensubsonic:
- Extension
description: >
  Describes one finished playback of a media.
---

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "mediaId": "123",
  "mediaType": "song",
  "startedAt": 1798101000000,
  "endedAt": 1798101015000,
  "utcOffsetMinutes": 60,
  "playedMs": 12000,
  "media": {
    "title": "Example Song",
    "artist": "Example Artist",
    "album": "Example Album",
    "duration": 227,
    "musicBrainzId": "189002e7-3285-4e2e-92a3-7f6c30d407a2",
    "isrc": ["USSM18300073"],
    "externalIds": [{ "source": "deezer", "id": "363747251" }]
  },
  "positionMs": 207000,
  "startReason": "queue",
  "endReason": "skipped",
  "contextType": "playlist",
  "contextId": "800000075",
  "shuffle": true,
  "output": "bluetooth",
  "loudnessNormalized": true,
  "events": [
    { "type": "volume", "at": 1798101000000, "positionMs": 0, "value": 0.5 },
    { "type": "volume", "at": 1798101004000, "positionMs": 4000, "value": 0.8 },
    { "type": "seeked", "at": 1798101005000, "positionMs": 5000, "value": 200000 },
    { "type": "paused", "at": 1798101007000, "positionMs": 202000 },
    { "type": "resumed", "at": 1798101010000, "positionMs": 202000 }
  ]
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

| Field | Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `id` | `string` | **Yes** | **Yes** | A unique id for this playback, created by the client, at most 64 characters. Clients **should** use a UUID. It never changes when the entry is sent again. |
| `mediaId` | `string` | **Yes** | **Yes** | The ID of the media that was played. |
| `mediaType` | `string` | **Yes** | **Yes** | Either `song` or `podcast`, so the server knows what the `mediaId` is referring to. |
| `startedAt` | `long` | **Yes** | **Yes** | When the playback started, in milliseconds since 1 Jan 1970 (UTC). |
| `playedMs` | `long` | **Yes** | **Yes** | How much of the media was actually played, in milliseconds. See below. |
| `media` | [`PlaybackMedia`](../playbackmedia) | No | **Yes** | What was played, independent of the server: title, artist, album, duration and permanent IDs. See below. |
| `endedAt` | `long` | No | **Yes** | When the playback ended, in milliseconds since 1 Jan 1970 (UTC). |
| `utcOffsetMinutes` | `int` | No | **Yes** | The difference between local time and UTC when the playback started, in minutes. For example `60` for UTC+1. |
| `positionMs` | `long` | No | **Yes** | The position in the media when the playback ended, in milliseconds. |
| `startReason` | `string` | No | **Yes** | Why the playback started. See below. |
| `endReason` | `string` | No | **Yes** | Why the playback ended. See below. |
| `contextType` | `string` | No | **Yes** | The kind of list the media was played from. See below. |
| `contextId` | `string` | No | **Yes** | The ID that belongs to `contextType`. See below. |
| `shuffle` | `boolean` | No | **Yes** | Whether shuffle was on. |
| `output` | `string` | No | **Yes** | Where the sound came out when the playback started. See below. |
| `loudnessNormalized` | `boolean` | No | **Yes** | Whether the client evened out the loudness of the media, for example with ReplayGain. |
| `events` | Array of [`PlaybackEvent`](../playbackevent) | No | **Yes** | What changed during the playback, such as pauses, seeks and volume, in the order it happened. At most 100, further ones are left out. |

Only the required fields are needed for a useful entry. Clients **should** send the optional ones they know, because they cannot be added later. They omit a field if they do not know the value, and never guess.

### playedMs

`playedMs` is measured on the timeline of the media. Pauses, buffering and parts that were jumped over do not count. A part that was played twice counts twice, so the value can be larger than the duration of the media. The playback speed does not matter: one minute of a podcast is `60000`, also when it was played at double speed.

It is `0` if the user moved on before anything could be heard. `startedAt` is then the time when the player switched to the media.

In the example above, the user listened to the first 5 seconds, jumped to 3:20, listened for 7 more seconds with a pause of 3 seconds in between, and pressed next. `playedMs` is `12000`, `positionMs` is `207000`, and `endedAt` is 15 seconds after `startedAt`.

### media

An entry can arrive weeks after the playback. By then the media may be deleted, or have a new ID because its file was replaced. With `media` the server still knows what was played. The `mediaId` always comes first: servers only use `media` to identify the media if they do not know the `mediaId`.

### startReason

| Value | Meaning |
| --- | --- |
| `selected` | The user chose this media, or started an album or playlist with it. |
| `queue` | It was the next media in the queue. The player got there on its own, or the user pressed next or previous. |

### endReason

| Value | Meaning |
| --- | --- |
| `completed` | The media played to its end. This includes an early end caused by crossfade or gapless playback. |
| `skipped` | The user moved on to the next media, for example with a next button in the app, on headphones or in a car. |
| `stopped` | The user ended the playback in another way: stopped the player, went back, restarted the media, or chose something else to play. |
| `interrupted` | The playback ended without a decision by the user about this media: the app was closed, an error occurred, a sleep timer ran out, or another app or device took over. |

Clients report what happened, even if the user pressed next one second before the end. Judging what it means is up to the server, which has `playedMs` and `positionMs` for that.

### contextType and contextId

The list from which the media got into the queue. Skipping a song on an album the user put on means something else than skipping a suggestion, and nobody can tell the two apart later.

| `contextType` | Meaning | `contextId` |
| --- | --- | --- |
| `playlist` | A playlist, including the ones generated by the server. | The playlist ID. |
| `album` | An album. | The album ID. |
| `artist` | The songs of an artist, for example from [`getTopSongs`](../../endpoints/gettopsongs). | The artist ID. |
| `similar` | Suggestions that sound like something else, for example from [`getSimilarSongs`](../../endpoints/getsimilarsongs) or [`getSonicSimilarTracks`](../../endpoints/getsonicsimilartracks), also when the player adds them on its own at the end of the queue. | The ID of the song, album or artist they are based on. |

For everything else, such as a search result, clients omit both. `contextId` can be missing if the client only knows the kind of list.

### output

| Value | Meaning |
| --- | --- |
| `speaker` | The built-in speaker of the device. |
| `wired` | Headphones or speakers connected with a cable. |
| `bluetooth` | A Bluetooth device other than a car. |
| `car` | A car, for example with CarPlay or Android Auto. |
| `network` | Another device in the network, for example with AirPlay or Google Cast. |

If the output changes during the playback, `output` keeps the first value and an `output` event says when it changed.

### Unknown values

Later versions can add values to `startReason`, `endReason`, `contextType` and `output`. Servers **must** treat a value they do not know as if the field was omitted. They **should** still store it, so that it can be read later.
