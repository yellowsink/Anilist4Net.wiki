# `class MediaRanking`
## How to get
They are part of a [`Media` class](media)
## What data it contains
- `Id` (`int`) The ID of the rank
- `Rank` (`int`) The numerical rank of the media
- `Type` ([`MediaRankTypes`](MediaRankType)) The type of ranking
- `Format` ([`MediaFormats`](MediaFormats)) The format of the media being ranked
- `Year` (`int?`) The year of the media's release
- `Season` ([`Seasons?`](Seasons)) The season of the media
- `AllTime` (`bool`) If the ranking is independent of year and season
- `Context` (`string`) Context for the ranking type and time span