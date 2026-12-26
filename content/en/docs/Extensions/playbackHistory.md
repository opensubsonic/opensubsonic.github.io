---
title: "Playback History"
linkTitle: "Playback History"
OpenSubsonic:
  - Extension
description: >
  Add support for reporting finished playbacks, including skipped, partial and offline ones.
---

**OpenSubsonic version**: [1](../../opensubsonic-versions)

**OpenSubsonic extension name** `playbackHistory` (As returned by [`getOpenSubsonicExtensions`](../../endpoints/getopensubsonicextensions))

When a server supports this extension, it provides the [`reportPlaybackHistory`](../../endpoints/reportplaybackhistory) endpoint and can return skip data in [`Child`](../../responses/child).

## Version 1

A **playback** is one attempt to play one media. It starts when the media starts to be heard and ends when the media finishes or the player leaves it. Pausing, buffering and seeking do not end a playback. Playing the same media again, or restarting it from the beginning, is a new playback. If the user moves on before anything could be heard, that is also a playback, with `playedMs` set to `0`.

When a playback ends, the client creates one [`PlaybackHistoryEntry`](../../payloads/playbackhistoryentry) that says how much was played and why it ended. It sends the entry with [`reportPlaybackHistory`](../../endpoints/reportplaybackhistory) right away, or days later if the server cannot be reached.

The connection does not matter for the entry. A playback that starts online and ends offline, or the other way round, is still one playback with one entry.

An entry can also carry details such as the exact end time, the local time, the list it was played from, the output and every volume change. They are optional. They exist because statistics and recommendations get better with them, and because nobody can add them to old entries later.

This extension requires the following endpoint:

- [`reportPlaybackHistory`](../../endpoints/reportplaybackhistory) To report one or more finished playbacks.

### Relation to the other endpoints

| Endpoint | What it is for |
| --- | --- |
| [`reportPlayback`](../../endpoints/reportplayback) | What is playing right now. |
| [`scrobble`](../../endpoints/scrobble) | Count a media as played, and forward it to services such as Last.fm. |
| [`reportPlaybackHistory`](../../endpoints/reportplaybackhistory) | What happened in a playback that is over. |

Entries are records only. A server **must not** change `playCount` or `played`, update "now playing", or submit a scrobble because of an entry. Clients keep using [`scrobble`](../../endpoints/scrobble) or [`reportPlayback`](../../endpoints/reportplayback) for that, so supporting this extension cannot count a play twice.

### Skip data

Servers **should** return two optional fields in [`Child`](../../responses/child) for the current user:

- `skipCount`: how often the media was skipped.
- `lastSkipped`: when it was last skipped.

Both are based on entries with `endReason` set to `skipped`. The server decides which of those entries count, for example it may leave out a skip in the last seconds of a song. `lastSkipped` is the time of the playback, not of the report, so an entry that arrives late never sets it back.

### Recommendations for clients

- Use one path for online and offline: save every entry to a queue on the device first, then send the queue when the server can be reached.
- Try to send when the app opens or returns to the foreground, when the connection to the server comes back, and after a playback ends. Do not rely on background execution only.
- Record every playback on the device from its start, also while it is reported live with [`reportPlayback`](../../endpoints/reportplayback). Then nothing is lost when the connection drops in the middle.
- Create the `id` when the playback starts, and save it with the state of the playback from time to time. If the app is killed, the next launch can then still create an entry with `endReason` set to `interrupted`.
- If the server can be reached but keeps refusing a request, send fewer entries at a time. Then a single entry cannot block all the others.
- When also using [`scrobble`](../../endpoints/scrobble), send `startedAt` as its `time`. The server can then tell that both are about the same playback.
- Keep a separate queue for each server and user.
- Let users turn this reporting off, and create no entries while a private mode is on. Offer a separate choice for the details in `output` and `events`.

### Recommendations for servers

- Entries can arrive late and out of order, from several devices. Use `startedAt` to order them, not the time of arrival.
- A missing `endReason` means that the reason is unknown. Do not treat it as a skip.
- Store the optional fields too, even if the server does not use them yet. Also store the client name (`c`) of the request, because volume values can only be compared on the same device.
- Keep entries when the media is deleted from the library. Store the data from [`PlaybackMedia`](../../payloads/playbackmedia) with each entry, from the library if the client did not send it. Then the history stays readable for years, also without this server.
- The values in `media` come from the client, so treat them as untrusted text.
- Playback history is personal data. Only use it for, and show it to, the user who reported it.
