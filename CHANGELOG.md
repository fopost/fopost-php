# Changelog

All notable changes to `fopost/sdk` are documented here.

## Unreleased

### Changed

- **Breaking:** `$client->ads()->uploadConversions()` returns a `ConversionUploadResult`
  (`id`, `accepted`, `eventCount`, `replayed`) instead of the accepted count, and takes an
  optional `$idempotencyKey` sent as the `Idempotency-Key` header. Each event also accepts
  `eventId`, `actionSource`, `sourceUrl`, `externalId`, `clientIpAddress`, `clientUserAgent`,
  `clickId`, `browserId` and `contentIds`.
- `HttpClient::request()` takes a fifth `$headers` argument merged over the defaults.

### Added

- `linkedin-page` in `Platforms::ALL`.
- `$client->designs()` over `/designs` (`posts` scope): `list()`, `create()`, `get()`, `update()`,
  `delete()`, `versions()`, `restoreVersion()`, `duplicate()`, `export()`, `bulk()`, `posts()`,
  `fromPost()` and `textToSlides()` (also `ai` scope), with `Design`, `DesignVersion`,
  `DesignRevision`, `DesignExport`, `DesignExportFile`, `DesignPost` and `SlideOutline`. The
  design document is passed through as a plain array.
- `$client->fonts()` over `/fonts` (`posts` scope): `list()` returns a `FontCatalog` of
  `LibraryFont` and `UploadedFont`, `upload()` sends one font file as multipart from a path or
  bytes, and `delete()` removes an uploaded font.
- `$client->videoEdits()` over `/video-edits` (`posts` scope, plus `ai` for AI operations):
  `ops()`, `list()`, `create()` with `[{op, params}]` operations, and `get()`, as `VideoEditOp`
  and `VideoEdit`.
- `$client->media()->generateAltText($mediaId)` writes and stores alt text for a library image
  (also `ai` scope), returning a `GeneratedAltText`.
- `validateBulkImport()` and `commitBulkImport()` take an optional `$accounts` list (account
  ids or platform names), sent comma-separated and applied to every CSV row whose own
  `accounts` cell is empty.
- `$client->inbox()->resolve($workspaceId, $type, $accountId = null, $before = null)` resolves
  every unanswered item of one type, optionally only on some accounts or only items dated
  before `$before`, and returns how many changed. Nothing is sent to a platform.
- `$client->inbox()->list()`, `threads()` and `conversations()` take `status` (`unanswered`,
  `replied` or `resolved`) and `since` (a `DateTimeInterface` or ISO 8601 string), and
  `accountId` accepts an array of ids.
- `$client->ads()->sendConversions()` posts to `/ads/conversions/events` with a required
  `Idempotency-Key`; a replay answers `replayed: true`. `listConversionEvents()` reads the
  stored batches as `ConversionBatch` rows whose events carry identifiers as hashes only.
- Pixels: `pixels()`, `createPixel()`, `pixel()`, `updatePixel()`, `sharePixel()`,
  `pixelStats()` and `eventMatchQuality()`, with `AdPixel`, `AdPixelDetail`, `AdPixelStats`,
  `AdPixelEventCount`, `EventMatchQuality` and `EventMatchKey`.
- Custom conversions: `customConversions()`, `createCustomConversion()`, `customConversion()`,
  `updateCustomConversion()` and `deleteCustomConversion()`, with `CustomConversion` and
  `CustomConversionRule`.
- `$client->inbox()->repost()`, `unrepost()`, `bookmark()` and `unbookmark()` for X items,
  mirroring `like()`/`unlike()` (`inbox` + `publish` scopes). `InboxItem` carries `reposted`,
  `bookmarked`, `canRepost` and `canBookmark`.
- `$client->accounts()->followXUser($accountId, $userId)` and `unfollowXUser()` (numeric X user
  id, `inbox` + `publish` scopes), returning an `XFollowResult`.
- `$client->inbox()->getXPost($postId, $accountId)` and `searchXPosts($q, $accountId, $options)`
  (`inbox` scope): live X reads through the account's token, as `XPost` and `XSearchPage`
  (`posts` plus `nextToken` to pass back as `next_token`).
- Every one of these is an X API call metered to the workspace; a spent X balance is a 402
  `platform_balance_spent`. An X account connected before this release must be reconnected for
  repost, bookmark and follow, and answers 409 `reconnect_required` until then.

### Removed

- **Breaking:** the `state`, `platform` and `q` filters on `$client->inbox()->list()`,
  `threads()` and `conversations()`, and the `unanswered` sort. Filter with `status` and
  `accountId`; `sort` is `newest` or `oldest`. Positional callers should switch to named
  arguments, since the parameter order changed.
- **Breaking:** `$client->blog()` (`/blog`: settings, website secret and test, keywords and
  articles), the `Blog` constants class, the `BlogSettings`, `BlogSettingsUpdate`, `BlogPlanRun`,
  `BlogWebsiteTest`, `BlogKeyword`, `BlogArticle`, `BlogArticleFull`, `BlogArticleImage` and
  `BlogArticleWebhookPayload` models, and `WebhookEvent::article()`. The API no longer serves
  them; articles are ordinary posts. `$client->blogs()` is unchanged.
- **Breaking:** the ads campaign tree and network objects: `accountTree()`, `createCampaign()`,
  `campaign()`, `updateCampaign()`, `deleteCampaign()`, `duplicateCampaign()`, `createAdSet()`,
  `adSet()`, `updateAdSet()`, `deleteAdSet()`, `duplicateAdSet()`, `createNetworkAd()`,
  `networkAd()`, `updateNetworkAd()`, `deleteNetworkAd()` and `duplicateNetworkAd()`, with the
  `AdAccountTree`, `AdCampaign`, `AdSet` and `NetworkAd` models. The API no longer serves them.
  `bulkSetStatus()` and the `$client->ads()` methods on `/ads` and `/ads/{id}` are unchanged.
- **Breaking:** creatives (`creatives()`, `createCreative()`, `creative()`, `deleteCreative()` and
  `AdCreative`), product catalogs (`catalogs()`, `createCatalog()`, `getCatalog()`,
  `updateCatalog()`, `deleteCatalog()`, `catalogProducts()`, `writeCatalogProducts()`,
  `productFeeds()`, `createProductFeed()`, `deleteProductFeed()`, `feedUploads()`,
  `startFeedUpload()`, `productSets()`, `createProductSet()`, `updateProductSet()`,
  `deleteProductSet()` and their models) and the Ad Library (`library()`, `AdLibraryPage`,
  `AdLibraryEntry`). The API no longer serves them.
- **Breaking:** the Google keyword, search term, negative keyword list, asset, asset group,
  recommendation and optimization score methods on `$client->ads()->google()`, with their
  `Google*` models. Bid strategies, the ad schedule, Local Services leads, conversions and
  `query()` are unchanged.

## 0.4.0 - 2026-10-18

### Added

- `$client->queue()` wraps the posting queue: `listSlots`, `createSlot`, `updateSlot`,
  `deleteSlot`, `next` and `preview`, with `QueueSlot`, `QueueMove`, `QueueSlotUpdate` and
  `QueueSlotDeletion`. `posts()->create()` and `update()` take `schedule: 'queue'`.
- `$client->posts()->unpublish()` takes a published post down everywhere and answers an
  `UnpublishResult` with one `PlatformRemoval` per network. `validateBulkImport()`,
  `commitBulkImport()` and `rollbackBulkImport()` wrap the CSV import.
- `$client->connectSessions()` creates and reads hosted connect links (`ConnectSession`).
- `$client->webhooks()` manages endpoints (`list`, `create`, `update`, `delete`, `test`) and
  their delivery log (`listDeliveries`, `getDelivery`, `redeliver`), with `Webhook` and
  `WebhookDelivery`.
- `$client->automations()` wraps `/automations`: `list`, `stats`, `get`, `create`, `update`,
  `delete`, `toggle`, versions (`listVersions`, `getVersion`, `restoreVersion`) and runs
  (`listRuns`, `getRun`), with `Automation`, `AutomationStep`, `AutomationStats`,
  `AutomationVersion`, `AutomationNodeRef`, `AutomationRestore`, `AutomationRun`,
  `AutomationRunLog` and `AutomationToggle`.
- `$client->workspaces()->create()`, `update()`, `delete()` and `analytics()` (`WorkspaceAnalytics`,
  `WorkspaceAccountStats`). `Workspace` carries
  `connectRedirectDomains` and `updatedAt`.
- `$client->accounts()->validate()` (`AccountValidation`), `refreshToken()`, `togglePrimary()`
  (`AccountPrimary`) and `analyticsHistory()` (`AccountAnalyticsHistory`, `AccountSnapshot`).
- `$client->accounts()` X communities: `listCommunities`, `syncCommunities`,
  `searchCommunities`, `addCommunity` and `removeCommunity` (`XCommunity`, `XCommunityMatch`).
- `$client->logs()->list()` reads the request log into `RequestLogPage` (`RequestLog`,
  `RequestLogBucket`).
- `$client->analytics()` dashboard calls: `overview`, `timeSeries`, `topPosts`, `labels`,
  `postsTable`, `postingStreak`, `demographics` and `inbox`, with `AnalyticsOverview`,
  `AnalyticsAccountTotal`, `AnalyticsTimeSeries`, `AnalyticsSeriesPoint`, `TopPost`,
  `LabelAnalytics`, `PostsTablePage`, `PostsTableRow`, `PostingStreakDay`,
  `AudienceDemographics`, `DemographicsBucket` and `InboxAnalytics`.
- `$client->media()->upload()` sends files through the API in one multipart request;
  `list()` pages through the library and `delete()` removes a file. `MediaAsset` carries every
  library field (`mimeType`, `tags`, `brandRole`, `hasPersonConsent`, `share`, ...).

## 0.3.0 - 2026-10-18

### Removed

- **Breaking:** `BlogSettings::$autoPublish` is gone, and `updateSettings()` no longer takes
  `autoPublish`. Nothing publishes without approval: a draft goes to `in_review` through
  `submitArticle()` first.

### Added

- `$client->blog()->suggestSeeds($workspaceId, $seeds, $prompt)` returns about 10 search
  terms from the blog goal and topics (`ai` scope; an empty balance is a
  `PaymentRequiredException`).
- `$client->blog()->submitArticle()` moves a draft, failed or rejected article to `in_review`
  (`posts` scope, 409 from any other state). `publishArticle()` and `publishAt` now need an
  article in review, so a draft answers 409 until it is submitted.
- `BlogSettings` carries `goal`, `focusTopics`, `avoidTopics` and `planRun` (a `BlogPlanRun`),
  and `updateSettings()` accepts `goal`, `focusTopics` and `avoidTopics`. `BlogKeyword::$fitReason`,
  `Blog::GOALS`, and `in_review` in `Blog::ARTICLE_STATUSES`. `planKeywords()` no longer fills
  the calendar: setting a keyword to `planned` picks it, and `reviewHoldDays` is how many days
  before its date it starts being written.
- `$client->blog()` wraps `/blog`: settings (`getSettings`, `updateSettings`,
  `rotateWebsiteSecret`, `testWebsite`), keywords (`listKeywords`, `planKeywords`,
  `addKeyword`, `updateKeyword`, `deleteKeyword`) and articles (`listArticles`,
  `requestArticle`, `getArticle`, `updateArticle`, `regenerateArticle`, `publishArticle`,
  `rejectArticle`, `deleteArticle`), with `BlogSettings`, `BlogKeyword`, `BlogArticle`,
  `BlogArticleFull` and `BlogArticleImage` models and the `Blog` status constants.
  The workspace travels as `workspace_id` on the query string, and `testWebsite()` returns the
  site's answer as `BlogWebsiteTest::$httpStatus`.
- `Webhooks::verify($rawBody, $headers, $secret)` checks a delivery's signature in constant
  time, preferring `X-FoPost-Signature-256` with a 300 second timestamp tolerance and
  falling back to `X-FoPost-Signature` when no timestamp travels, and returns a
  `WebhookEvent`. `WebhookEvent::article()` types an `article.published` payload as
  `BlogArticleWebhookPayload`. A refused delivery is a `WebhookSignatureException`.
- `$client->media()->limits($workspaceId)` reads `GET /media/limits` into `UploadLimits`:
  `maxFileBytes`, `source`, `connectedAccounts`, `largeUploadsEnabled`, `nextTier`
  (`UploadLimitTier`), `multipartMaxFileBytes`, `maxFilesPerUpload`, `directUploadAvailable`
  and `allowedTypes`.
- `presign()` and `uploadDirect()` accept `folderId`, `origin`, `brandRole`, `brandVoiceId` and
  `personConsent`; `PresignedUpload` gains `maxFileBytes`. Files up to the account's limit
  (5 GB at most) may be presigned.
- `posts()->create()` and `posts()->update()` accept `files` (paths or
  `['filename', 'contents', 'mimeType']`). Files within the multipart ceiling travel in one
  `multipart/form-data` request; larger files are uploaded direct and attached to the first
  content block. `update()` without `content` appends to the post's existing first block.
- `HttpClient::requestMultipart()` sends multipart bodies through the same retry loop.
- Reddit on `AccountsResource`: `listRedditSubreddits()`, `listRedditSubredditRules($accountId,
  $subreddit)`, `listRedditFlairs($accountId, $subreddit)` and `setRedditDefaultSubreddit()`, with
  `RedditSubreddit`, `RedditSubredditRules`, `RedditFlairs` and `RedditDefaultSubreddit` models.
  A flair id is valid only in the subreddit it was listed for. `$client->validate()->subreddit($accountId,
  $name)` answers whether a subreddit exists and takes a post from that account (`SubredditCheck`), and
  `$client->inbox()->vote($itemId, $direction)` votes `up`, `down` or `none` where `canVote` is true
  (`publish` scope).
- `$client->blogs()` wraps `/accounts/{id}/blogs`: the blogs, articles and products a connected
  WordPress site or Shopify store already owns (`listBlogs`, `listArticles`, `getArticle`,
  `createArticle`, `updateArticle`, `deleteArticle`, `listProducts`, `updateProduct`), with
  `RemoteBlog`, `RemoteArticle` and `RemoteProduct` models. Every id is the platform's own, never a
  FoPost id; `updateArticle()` edits the live article in place and never leaves a duplicate. Reads
  need the `posts` scope, anything that changes the site `publish` as well.

### Changed

- A `413 file_too_large` answer carries `max_file_bytes`, `file_bytes` and `upgrade_url` on the
  `ApiException` body.
