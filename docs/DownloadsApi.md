# DownloadsApi

All URIs are relative to *https://api.torbox.app*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getDownloadList**](DownloadsApi.md#getdownloadlist) | **GET** /v1/api/downloads/mylist | Get Download List |
| [**reportDownload**](DownloadsApi.md#reportdownload) | **POST** /v1/api/downloads/report | Report Download |
| [**searchDownloads**](DownloadsApi.md#searchdownloads) | **GET** /v1/api/downloads/search | Search Downloads |



## getDownloadList

> GetDownloadListResponse getDownloadList(bypass_cache, offset, limit, files, active, cached, airlocked, has_tags, tag, tag_match, download_state, progress, download_speed, eta, size, type, torrent_id, usenet_id, webdl_id)

Get Download List

### Overview  Gets the user\&#39;s torrents, usenet downloads and web downloads in one list, newest first. Each item has the same fields as in the list of its own type (Get Torrent List, Get Usenet List, Get Web Download List), plus &#x60;download_type&#x60;, which is &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;, and minus a few that are left out: &#x60;auth_id&#x60; and &#x60;server&#x60; on every item, &#x60;long_term_seeding&#x60; and &#x60;download_path&#x60; on torrents, and &#x60;download_id&#x60; on usenet and web downloads. Unlike those lists, &#x60;files&#x60; defaults to false here, so items leave out &#x60;files&#x60; and &#x60;expires_at&#x60; unless you send &#x60;files&#x3D;true&#x60;. Web downloads are spelled &#x60;webdl&#x60; here, in &#x60;download_type&#x60; and in the &#x60;type&#x60; filter.  ### Order and paging  Items are sorted by &#x60;created_at&#x60;, newest first. Items created at the same moment are ordered by type (torrents, then usenet downloads, then web downloads), then by &#x60;id&#x60;, highest first. Torrents with no &#x60;created_at&#x60; come last. &#x60;offset&#x60; and &#x60;limit&#x60; page through the sorted list, and a response holds at most &#x60;limit&#x60; items. The list is read live, so it always shows the current state of each download.  ### Filtering  Every filter is optional. Several filters combine with AND: an item is returned only when it matches all of them, for example &#x60;?type&#x3D;torrent&amp;type&#x3D;usenet&amp;cached&#x3D;true&#x60;. &#x60;offset&#x60; and &#x60;limit&#x60; then page through the matching items.  - &#x60;type&#x60; can be repeated, and keeps only those download types.  - &#x60;torrent_id&#x60;, &#x60;usenet_id&#x60; and &#x60;webdl_id&#x60; can each be repeated, and limit the list to the items they name: &#x60;?torrent_id&#x3D;5&amp;torrent_id&#x3D;9&amp;usenet_id&#x3D;12&#x60; returns at most those three items. Types with no ids given are left out. Ids that don\&#39;t exist, or that belong to another user, are simply missing from the list. They combine with every other filter, so &#x60;?type&#x3D;usenet&amp;torrent_id&#x3D;5&#x60; returns an empty list.  - &#x60;tag&#x60; can be repeated (&#x60;?tag&#x3D;favorite&amp;tag&#x3D;important&#x60;). With &#x60;tag_match&#x3D;any&#x60;, the default, an item needs at least one of the tags. With &#x60;tag_match&#x3D;all&#x60; it needs every one of them. Tags are compared ignoring case.  - &#x60;download_state&#x60; can be repeated, and matches the whole state exactly, ignoring case. Give the full text, for example &#x60;failed (uploading)&#x60;: &#x60;failed&#x60; alone does not match it. The states differ by type; see the list endpoint of each type for its common states.  - The number filters (&#x60;progress&#x60;, &#x60;download_speed&#x60;, &#x60;eta&#x60; and &#x60;size&#x60;) take &#x60;op:number&#x60; values, where &#x60;op&#x60; is &#x60;gt&#x60; (greater than), &#x60;gte&#x60; (at least), &#x60;lt&#x60; (less than), &#x60;lte&#x60; (at most) or &#x60;eq&#x60; (equal to). Repeat a filter to combine comparisons: &#x60;?eta&#x3D;gte:60&amp;eta&#x3D;lt:3600&#x60; returns items with an ETA of at least one minute and under one hour. Every comparison must hold. &#x60;progress&#x60; accepts decimals (&#x60;progress&#x3D;gte:0.5&#x60;); the other filters take whole numbers. An item with no value for the field never matches. &#x60;eq&#x60; compares decimals exactly, so on &#x60;progress&#x60; it is meant for &#x60;eq:0&#x60; and &#x60;eq:1&#x60;.  - Bounds that contradict each other, such as &#x60;progress&#x3D;gt:0.9&amp;progress&#x3D;lt:0.1&#x60;, return an empty list.  - Torrent-only filters (&#x60;private&#x60;, &#x60;seed&#x60;, &#x60;has_magnet&#x60;, &#x60;seeds&#x60;, &#x60;peers&#x60;, &#x60;upload_speed&#x60;, &#x60;ratio&#x60;) are not available here and are ignored. Use Get Torrent List for them.  - A value of the wrong type, such as &#x60;size&#x3D;gt:abc&#x60;, &#x60;size&#x3D;100&#x60; (no operator), &#x60;size&#x3D;gt:1.5&#x60; (a decimal for a whole-number field), &#x60;type&#x3D;webdownload&#x60; or &#x60;tag_match&#x3D;some&#x60;, returns a 422 &#x60;VALIDATION_ERROR&#x60;, with each problem in &#x60;data&#x60;.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Example

```ts
import {
  Configuration,
  DownloadsApi,
} from '@torbox/torbox-api';
import type { GetDownloadListRequest } from '@torbox/torbox-api';

async function example() {
  console.log("🚀 Testing @torbox/torbox-api SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: ApiKey
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DownloadsApi(config);

  const body = {
    // boolean | Accept cached data only if it is at most 3 seconds old. (optional)
    bypass_cache: true,
    // number | Determines how many matching items to skip. Default is 0. Optional. (optional)
    offset: 789,
    // number | Determines the number of items to recieve per request. Default is 1000. Optional. (optional)
    limit: 789,
    // boolean | Include each item\'s `files` and `expires_at`. Default is false, so the list leaves them out unless you set `files=true`. Optional. (optional)
    files: true,
    // boolean | Shows only active (true) or only inactive (false) downloads. Optional. (optional)
    active: true,
    // boolean | Shows only cached (true) or only uncached (false) downloads. Optional. (optional)
    cached: true,
    // boolean | Shows only airlocked (true) or only not airlocked (false) downloads. Optional. (optional)
    airlocked: true,
    // boolean | Shows only downloads with at least one tag (true), or with no tags (false). Optional. (optional)
    has_tags: true,
    // Array<string> | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. (optional)
    tag: ...,
    // 'any' | 'all' | How several tags match. `any` (the default) needs one of them, `all` needs every one. Optional. (optional)
    tag_match: tag_match_example,
    // Array<string> | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. (optional)
    download_state: ...,
    // Array<string> | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is `op:number`. Repeat it to combine comparisons, for example `progress=gte:0.5&progress=lt:1`. Optional. (optional)
    progress: ...,
    // Array<string> | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. (optional)
    download_speed: ...,
    // Array<string> | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons, for example `eta=gte:60&eta=lt:3600`. Optional. (optional)
    eta: ...,
    // Array<string> | Shows only downloads whose size, in bytes, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. (optional)
    size: ...,
    // Array<'torrent' | 'usenet' | 'webdl'> | Shows only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. (optional)
    type: ...,
    // Array<number> | Shows only the torrents with these ids. Repeat it for several ids. Optional. (optional)
    torrent_id: ...,
    // Array<number> | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. (optional)
    usenet_id: ...,
    // Array<number> | Shows only the web downloads with these ids. Repeat it for several ids. Optional. (optional)
    webdl_id: ...,
  } satisfies GetDownloadListRequest;

  try {
    const data = await api.getDownloadList(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **bypass_cache** | `boolean` | Accept cached data only if it is at most 3 seconds old. | [Optional] [Defaults to `false`] |
| **offset** | `number` | Determines how many matching items to skip. Default is 0. Optional. | [Optional] [Defaults to `0`] |
| **limit** | `number` | Determines the number of items to recieve per request. Default is 1000. Optional. | [Optional] [Defaults to `1000`] |
| **files** | `boolean` | Include each item\&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the list leaves them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [Optional] [Defaults to `false`] |
| **active** | `boolean` | Shows only active (true) or only inactive (false) downloads. Optional. | [Optional] [Defaults to `undefined`] |
| **cached** | `boolean` | Shows only cached (true) or only uncached (false) downloads. Optional. | [Optional] [Defaults to `undefined`] |
| **airlocked** | `boolean` | Shows only airlocked (true) or only not airlocked (false) downloads. Optional. | [Optional] [Defaults to `undefined`] |
| **has_tags** | `boolean` | Shows only downloads with at least one tag (true), or with no tags (false). Optional. | [Optional] [Defaults to `undefined`] |
| **tag** | `Array<string>` | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. | [Optional] |
| **tag_match** | `any`, `all` | How several tags match. &#x60;any&#x60; (the default) needs one of them, &#x60;all&#x60; needs every one. Optional. | [Optional] [Defaults to `&#39;any&#39;`] [Enum: any, all] |
| **download_state** | `Array<string>` | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. | [Optional] |
| **progress** | `Array<string>` | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is &#x60;op:number&#x60;. Repeat it to combine comparisons, for example &#x60;progress&#x3D;gte:0.5&amp;progress&#x3D;lt:1&#x60;. Optional. | [Optional] |
| **download_speed** | `Array<string>` | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [Optional] |
| **eta** | `Array<string>` | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons, for example &#x60;eta&#x3D;gte:60&amp;eta&#x3D;lt:3600&#x60;. Optional. | [Optional] |
| **size** | `Array<string>` | Shows only downloads whose size, in bytes, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [Optional] |
| **type** | `torrent`, `usenet`, `webdl` | Shows only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [Optional] [Enum: torrent, usenet, webdl] |
| **torrent_id** | `Array<number>` | Shows only the torrents with these ids. Repeat it for several ids. Optional. | [Optional] |
| **usenet_id** | `Array<number>` | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. | [Optional] |
| **webdl_id** | `Array<number>` | Shows only the web downloads with these ids. Repeat it for several ids. Optional. | [Optional] |

### Return type

[**GetDownloadListResponse**](GetDownloadListResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Validation Error |  -  |
| **429** | Too Many Requests |  -  |
| **500** | Internal Server Error |  -  |
| **503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## reportDownload

> ReportDownloadResponse reportDownload(DownloadReportQuery)

Report Download

### Overview  Reports one of the user\&#39;s downloads to the TorBox Safety team, for example because it contains malware, is missing files or does not work. The download is named by its &#x60;id&#x60; and &#x60;type&#x60;, and must belong to the user: an ID that does not exist, or that belongs to another user, returns a 404 &#x60;ITEM_NOT_FOUND&#x60;.  A user can have one open report per download. While an earlier report of the same download by the same user is still pending, another report returns a 409 &#x60;DUPLICATE_ITEM&#x60; and nothing is saved, whatever its reason. Once the TorBox Safety team has approved or rejected that report, the download can be reported again.  ### Reasons  &#x60;reason&#x60; must be one of:  - &#x60;not_working&#x60;  - &#x60;malware&#x60;  - &#x60;copyright&#x60;  - &#x60;slow_download&#x60;  - &#x60;illicit_content&#x60;  - &#x60;missing_files&#x60;  &#x60;reason&#x60; and &#x60;type&#x60; ignore case. Any other value, or a &#x60;comment&#x60; longer than 500 characters, returns a 422 &#x60;VALIDATION_ERROR&#x60;, with each problem in &#x60;data&#x60;.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Example

```ts
import {
  Configuration,
  DownloadsApi,
} from '@torbox/torbox-api';
import type { ReportDownloadRequest } from '@torbox/torbox-api';

async function example() {
  console.log("🚀 Testing @torbox/torbox-api SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: ApiKey
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DownloadsApi(config);

  const body = {
    // DownloadReportQuery
    DownloadReportQuery: {"id":812,"type":"torrent","reason":"malware","comment":"The archive holds an .exe file that my antivirus flags."},
  } satisfies ReportDownloadRequest;

  try {
    const data = await api.reportDownload(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **DownloadReportQuery** | [DownloadReportQuery](DownloadReportQuery.md) |  | |

### Return type

[**ReportDownloadResponse**](ReportDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **409** | Conflict |  -  |
| **422** | Validation Error |  -  |
| **429** | Too Many Requests |  -  |
| **500** | Internal Server Error |  -  |
| **503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## searchDownloads

> SearchDownloadsResponse searchDownloads(query, offset, limit, files, type, cached, tag)

Search Downloads

### Overview  Searches the user\&#39;s torrents, usenet downloads and web downloads by name and by file name, and returns the matches newest first. The items have the same fields and the same order as in Get Download List: each has &#x60;download_type&#x60; (&#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;), and &#x60;files&#x60; defaults to false, so items leave out &#x60;files&#x60; and &#x60;expires_at&#x60; unless you send &#x60;files&#x3D;true&#x60;. Nothing is cached, so results always show the current state of each download.  ### How the query matches  - &#x60;query&#x60; is split into words on whitespace. Every word must appear, in any order, and case is ignored.  - A word matches any part of the text, as a plain substring. Dots, dashes and underscores are ordinary characters, not word breaks, and &#x60;%&#x60; and &#x60;_&#x60; match only themselves.  - An item matches when its name holds every word, or when the file name of one of its files holds every word.  - Only the file\&#39;s own name is searched, not its folder. Downloads with many files that are stored as a single zip only have that zip\&#39;s name, &#x60;{name}.zip&#x60;, to match.  - Hashes, links, paths and tags are not searched. Use &#x60;tag&#x60; to narrow by tag.  - &#x60;query&#x60; must have 1 to 200 characters after trimming spaces, and at most 10 different words. Otherwise, or when &#x60;query&#x60; is missing, the response is a 422 &#x60;VALIDATION_ERROR&#x60;, with each problem in &#x60;data&#x60;.  ### Filtering and paging  - &#x60;type&#x60; can be repeated, and keeps only those download types.  - &#x60;cached&#x60; keeps only cached (true) or uncached (false) items.  - &#x60;tag&#x60; can be repeated (&#x60;?tag&#x3D;favorite&amp;tag&#x3D;important&#x60;), and keeps items with at least one of the tags, ignoring case.  - Filters combine with the query by AND. &#x60;offset&#x60; and &#x60;limit&#x60; then page through the matches, and a response holds at most &#x60;limit&#x60; items.  - A value of the wrong type, such as &#x60;type&#x3D;webdownload&#x60; or &#x60;cached&#x3D;maybe&#x60;, returns a 422 &#x60;VALIDATION_ERROR&#x60;, with each problem in &#x60;data&#x60;.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Example

```ts
import {
  Configuration,
  DownloadsApi,
} from '@torbox/torbox-api';
import type { SearchDownloadsRequest } from '@torbox/torbox-api';

async function example() {
  console.log("🚀 Testing @torbox/torbox-api SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: ApiKey
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new DownloadsApi(config);

  const body = {
    // string | The words to find in the download\'s name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required.
    query: query_example,
    // number | Determines how many matching items to skip. Default is 0. Optional. (optional)
    offset: 789,
    // number | Determines the number of items to receive per request. Default is 1000. Optional. (optional)
    limit: 789,
    // boolean | Include each item\'s `files` and `expires_at`. Default is false, so the results leave them out unless you set `files=true`. Optional. (optional)
    files: true,
    // Array<'torrent' | 'usenet' | 'webdl'> | Searches only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. (optional)
    type: ...,
    // boolean | Shows only cached (true) or only uncached (false) downloads. Optional. (optional)
    cached: true,
    // Array<string> | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. (optional)
    tag: ...,
  } satisfies SearchDownloadsRequest;

  try {
    const data = await api.searchDownloads(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **query** | `string` | The words to find in the download\&#39;s name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required. | [Defaults to `undefined`] |
| **offset** | `number` | Determines how many matching items to skip. Default is 0. Optional. | [Optional] [Defaults to `0`] |
| **limit** | `number` | Determines the number of items to receive per request. Default is 1000. Optional. | [Optional] [Defaults to `1000`] |
| **files** | `boolean` | Include each item\&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the results leave them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [Optional] [Defaults to `false`] |
| **type** | `torrent`, `usenet`, `webdl` | Searches only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [Optional] [Enum: torrent, usenet, webdl] |
| **cached** | `boolean` | Shows only cached (true) or only uncached (false) downloads. Optional. | [Optional] [Defaults to `undefined`] |
| **tag** | `Array<string>` | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. | [Optional] |

### Return type

[**SearchDownloadsResponse**](SearchDownloadsResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not Found |  -  |
| **422** | Validation Error |  -  |
| **429** | Too Many Requests |  -  |
| **500** | Internal Server Error |  -  |
| **503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

