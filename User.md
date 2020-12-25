# `class User`
The `User` class represents a user on Anilist.
## How to get
Use the [`Client`](client)'s `GetUserById()` and `GetUserByName()` tasks.
## What data it contains
- `Id` (`int`) The ID of the user.
- `Name` (`string`) The user's username
- `AboutMd` (`string`) The user's bio / about section in Markdown
- `AboutHtml` (`string`) The user's bio / about section in HTML
- `LargeAvatar` (`string`) The URL of the user's avatar (large)
- `MediumAvatar` (`string`) The URL of the user's avatar (medium)
- `BannerImage` (`string`) The URL of the user's banner image
- `TitleLanguage` ([`UserTitleLanguages`](UserTitleLanguages)) The language the user likes titles to be displayed in
- `DisplayAdultContent` (`bool`) If the user has enabled seeing adult content
- `AiringNotifications` (`bool`) If the user receives notifications for new episodes of watching / planning shows
- `ProfileColour` ([`UserProfileColours`](UserProfileColours)) The accent colour of the user's profile
- `ScoreFormat` ([`ScoreFormats`](ScoreFormats)) The user's chosen scoring format
- `RowOrder` (`string`) The user's chosen row order
- `AnimeList` ([`UserMediaListTypeOptions`](UserMediaListTypeOptions)) The user's anime list options
- `MangaList` ([`UserMediaListTypeOptions`](UserMediaListTypeOptions)) The user's manga list options
- `UnreadNotificationCount` (`int?`) The user's amount of unread notifications
- `SiteUrl` (`string`) The URL of the user's Anilist page
- `DonatorTier` (`int`) The user's donator tier. 0 means not a donator.
- `DonatorBadge` (`string`) The user's custom donator badge text. "Donator" by default, including non-donating users
- `ModeratorStatus` (`string`) The user's moderator status
- `UpdatedAt` (`int`) When the user's metadata was last changed