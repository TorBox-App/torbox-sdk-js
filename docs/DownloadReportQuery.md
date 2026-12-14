
# DownloadReportQuery


## Properties

Name | Type
------------ | -------------
`id` | number
`reason` | [DownloadReportReason](DownloadReportReason.md)
`comment` | string
`type` | [DownloadReportType](DownloadReportType.md)

## Example

```typescript
import type { DownloadReportQuery } from '@torbox/torbox-api'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "reason": null,
  "comment": null,
  "type": null,
} satisfies DownloadReportQuery

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DownloadReportQuery
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


