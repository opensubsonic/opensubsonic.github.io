---
title: "reportPlaybackHistory"
linkTitle: "reportPlaybackHistory [OS]"
OpenSubsonic:
  - Extension
categories:
  - Media annotation
description: >
  Reports one or more finished playbacks.
---

**OpenSubsonic version**: [1](../../opensubsonic-versions)

**OpenSubsonic extension name** `playbackHistory` (As returned by [`getOpenSubsonicExtensions`](../../endpoints/getopensubsonicextensions))

`http://your-server/rest/reportPlaybackHistory`

Reports one or more finished playbacks of the current user, including skipped and partial ones. Playbacks can be reported long after they happened.

This endpoint must be accessed using a POST request.

### Parameters

Only the [common parameters](../../api-reference), passed through the URL.

### Request Body

The request body must be a JSON object (`Content-Type: application/json`).

| Field | Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `entries` | Array of [`PlaybackHistoryEntry`](../../payloads/playbackhistoryentry) | **Yes** | **Yes** | The finished playbacks, in any order. |

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
  "entries": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "mediaId": "123",
      "mediaType": "song",
      "startedAt": 1798101000000,
      "playedMs": 12000,
      "positionMs": 12000,
      "endReason": "skipped",
      "contextType": "playlist",
      "contextId": "800000075"
    },
    {
      "id": "0b0f6f0e-6d0c-4c55-9a57-3f1c0c5f7f11",
      "mediaId": "124",
      "mediaType": "song",
      "startedAt": 1798101012000,
      "playedMs": 227000,
      "media": {
        "title": "Example Song",
        "artist": "Example Artist",
        "album": "Example Album",
        "duration": 227
      },
      "endedAt": 1798101239000,
      "utcOffsetMinutes": 60,
      "positionMs": 227000,
      "startReason": "queue",
      "endReason": "completed",
      "contextType": "playlist",
      "contextId": "800000075",
      "output": "network"
    }
  ]
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

A request can have at most 500 entries and a body of at most 1 MB (1,000,000 bytes). Clients split a longer history into several requests.

### Example

{{% alert color="primary" %}} `curl -X POST -H 'Content-Type: application/json' 'http://your-server/rest/reportPlaybackHistory.view?u=demo&p=demo&v=1.16.1&c=AwesomeClientName&f=json' --data @entries.json` {{% /alert %}}

### Result

An empty [`subsonic-response`](../../responses/subsonic-response) element on success.

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
  "subsonic-response": {
    "status": "ok",
    "version": "1.16.1",
    "type": "AwesomeServerName",
    "serverVersion": "0.1.3 (tag)",
    "openSubsonic": true
  }
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

A successful response means that the server is done with **every** entry of the request. The client can delete them all.

After an error, a timeout or a lost connection, the client keeps the entries and sends them again later, with the same `id` values.

To make this work, servers:

- **must** store the entries before they answer with a success.
- **must** ignore an entry when they already stored one with the same `id` for the same user.
- **must not** fail the request because of a single entry. An entry with an invalid required value is ignored. If only an optional value is invalid, the rest of the entry is kept.
- **should** keep an entry with an unknown `mediaId` if it has a `media` object, because the media may have been deleted or replaced since then. Without `media`, such an entry can be ignored.
- **should** keep a `contextId` they do not know, because the playlist or album may have been deleted or replaced since then.
- **must** accept requests up to the limits above, and can refuse larger ones with error `0`.
- **must not** ignore an entry because of its age.

If the body is not valid JSON or has no `entries`, the server returns error `10`.

{{% alert color="warning" title="OpenSubsonic" %}}
This is a new extension endpoint.
{{% /alert %}}
