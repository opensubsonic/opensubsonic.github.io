---
title: "ExternalId"
linkTitle: "ExternalId [OS]"
opensubsonic:
- Addition
description: >
  The ID of a song at another service.
---

{{< tabpane persist=false >}}
{{< tab header="**Example**:" disabled=true />}}
{{< tab header="OpenSubsonic" lang="json">}}
{
  "source": "deezer",
  "id": "363747251"
}
{{< /tab >}}
{{< tab header="Subsonic" >}}
Does not exist.
{{< /tab >}}
{{< /tabpane >}}

| Field | Type | Req. | OpenS. | Details |
| --- | --- | --- | --- | --- |
| `source` | `string` | **Yes** | **Yes** | The service the ID belongs to, in lower case. |
| `id` | `string` | **Yes** | **Yes** | The ID of the song at that service, without a URL or prefix. |

Use these names for common services, so that everyone writes them the same way: `spotify`, `deezer`, `itunes` (also for Apple Music), `tidal`, `qobuz`, `discogs`. Other names are allowed. Clients and servers **must** accept a `source` they do not know.

MusicBrainz IDs and ISRCs have their own fields and are not repeated here.

{{% alert color="warning" title="OpenSubsonic" %}}
This is a new OpenSubsonic response type.
{{% /alert %}}
