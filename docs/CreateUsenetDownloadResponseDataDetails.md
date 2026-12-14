
# CreateUsenetDownloadResponseDataDetails


## Properties

Name | Type
------------ | -------------
`id` | number
`auth_id` | string
`hash` | string
`name` | string
`size` | number
`download_id` | string
`active` | boolean
`created_at` | string
`updated_at` | string
`download_state` | string
`progress` | number
`download_present` | boolean
`download_finished` | boolean
`files` | [Array&lt;CreateTorrentResponseDataDetailsFilesInner&gt;](CreateTorrentResponseDataDetailsFilesInner.md)
`cached` | boolean
`cached_at` | string
`tags` | Array&lt;any&gt;

## Example

```typescript
import type { CreateUsenetDownloadResponseDataDetails } from '@torbox/torbox-api'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "auth_id": null,
  "hash": null,
  "name": null,
  "size": null,
  "download_id": null,
  "active": null,
  "created_at": null,
  "updated_at": null,
  "download_state": null,
  "progress": null,
  "download_present": null,
  "download_finished": null,
  "files": null,
  "cached": null,
  "cached_at": null,
  "tags": null,
} satisfies CreateUsenetDownloadResponseDataDetails

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateUsenetDownloadResponseDataDetails
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


