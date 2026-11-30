
# SearchDownloadsResponseDataInner


## Properties

Name | Type
------------ | -------------
`download_type` | string
`id` | number
`created_at` | string
`updated_at` | string
`name` | string
`hash` | string
`magnet` | string
`download_state` | string
`download_speed` | number
`upload_speed` | number
`seeds` | number
`peers` | number
`ratio` | number
`eta` | number
`progress` | number
`size` | number
`active` | boolean
`cached` | boolean
`airlocked` | boolean
`_private` | boolean
`seed_torrent` | boolean
`cached_at` | string
`tags` | Array&lt;string&gt;

## Example

```typescript
import type { SearchDownloadsResponseDataInner } from '@torbox/torbox-api'

// TODO: Update the object below with actual values
const example = {
  "download_type": null,
  "id": null,
  "created_at": null,
  "updated_at": null,
  "name": null,
  "hash": null,
  "magnet": null,
  "download_state": null,
  "download_speed": null,
  "upload_speed": null,
  "seeds": null,
  "peers": null,
  "ratio": null,
  "eta": null,
  "progress": null,
  "size": null,
  "active": null,
  "cached": null,
  "airlocked": null,
  "_private": null,
  "seed_torrent": null,
  "cached_at": null,
  "tags": null,
} satisfies SearchDownloadsResponseDataInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SearchDownloadsResponseDataInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


