---
title: "PlaybackEvent"
linkTitle: "PlaybackEvent [OS]"
opensubsonic:
- Extension
description: >
  Describes a change during a playback, such as a pause, a seek, a new volume or a new output.
---

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
  "type": "volume",
  "at": 1798101004000,
  "positionMs": 4000,
  "value": 0.8
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

| Field | Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `type` | `string` | **Yes** | **Yes** | What changed. See below. |
| `at` | `long` | **Yes** | **Yes** | When it happened, in milliseconds since 1 Jan 1970 (UTC). |
| `positionMs` | `long` | **Yes** | **Yes** | The position in the media at that moment, in milliseconds. For `seeked`, the position before the jump. |
| `value` | `number` | No | **Yes** | The new value. Required for `seeked`, `volume` and `speed`. |
| `output` | `string` | No | **Yes** | The new output, with the same values as `output` in [`PlaybackHistoryEntry`](../playbackhistoryentry). Required for `output`. |

| Type | Meaning | `value` |
| --- | --- | --- |
| `paused` | The playback was paused. | |
| `resumed` | The playback went on after a pause. | |
| `seeked` | The user jumped to another position. | The new position in milliseconds. |
| `volume` | The volume the user listens at. | From `0.0` (silent) to `1.0` (maximum). |
| `speed` | The playback speed. | The multiplier, for example `1.5`. |
| `output` | The sound moved to another output, for example from the phone to an AirPlay speaker. | |

For `volume` and `speed`, the first event gives the value at the start of the playback, and further events are changes. Clients omit `speed` when it is `1.0` all the time.

`volume` is the device volume if the client can read it, otherwise the volume of the player. Clients **should** wait until the user has finished moving the slider and then report one event, not every step. If the client cannot read the volume, it sends no `volume` event.

After an `output` event, clients **should** add a `volume` event with the volume on the new output. That value is a new starting point, not a change made by the user.

Volume values are only comparable on the same device and the same output. The useful part is the change: the user turned one song up and the next one down again.

Later versions can add types. Servers **must** ignore events with a type they do not know.
