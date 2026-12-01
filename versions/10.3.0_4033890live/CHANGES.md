# live · 10.3.0_4033890live

| | |
|---|---|
| Build date | 2026-12-01 14:21 UTC |
| CDN version | `10.3.0_4033890live-1796134913` |
| Key | `10.3.0_live` |
| Compared with | [10.3.0_4031147live](../10.3.0_4031147live/CHANGES.md) (2026-11-30 17:06 UTC) |

## Summary

**0** added · **3** modified · **0** removed · 217 unchanged

## Modified files

### [`catalog.json`](catalog.json)

[Full line-by-line diff](diffs/catalog.json.diff)

```diff
+ $[id=K21_W016].eventCostList[0]
+ $[id=K21_W016].metaData.temporaryDiscounts
- $[id=K44_Head01_WinterEvent2024].metaData.eventID: "Winter2024"
+ $[id=K44_Head01_WinterEvent2024].metaData.eventID: "Winter2026"
+ $[id=S054_Torso008].defaultCost
+ $[id=S054_Torso008].metaData.limitedTimeEndDate: "2027-01-06T16:00:00"
+ $[id=S054_Torso008].metaData.limitedTimeEndDateInMs: 1799251200000
- $[id=S054_Torso008].metaData.availablePeriods[0].startDate: "2018-06-12T00:00:00"
+ $[id=S054_Torso008].metaData.availablePeriods[0].startDate: "2026-12-08T16:00:00"
- $[id=S054_Torso008].metaData.availablePeriods[0].startDateInMs: 1528761600000
+ $[id=S054_Torso008].metaData.availablePeriods[0].startDateInMs: 1796745600000
- $[id=S054_Torso008].metaData.releaseDate: "2018-06-12T00:00:00"
+ $[id=S054_Torso008].metaData.releaseDate: "2026-12-08T16:00:00"
- $[id=S054_Torso008].metaData.releaseDateInMs: 1528761600000
+ $[id=S054_Torso008].metaData.releaseDateInMs: 1796745600000
- $[id=S054_Torso008].purchasable: false
+ $[id=S054_Torso008].purchasable: true
+ $[id=S23_Head030].eventCostList[0]
+ $[id=S23_Head030].metaData.temporaryDiscounts
+ $[id=US_Torso011].eventCostList[0]
+ $[id=US_Torso011].metaData.temporaryDiscounts
+ $[id=HolidayHorror_collection_item].collectionItemIds[]: "S23_Head030"
```

### [`collections.json`](collections.json)

[Full line-by-line diff](diffs/collections.json.diff)

```diff
+ $.collections[70].items[]: "S23_Head030"
- $.collections[70].updatedDate: "2026-10-07T17:01:12Z"
+ $.collections[70].updatedDate: "2026-11-30T14:53:02.486Z"
```

### [`dynamicContent/DynamicContent.json`](dynamicContent/DynamicContent.json)

[Full line-by-line diff](diffs/dynamicContent/DynamicContent.json.diff)

```diff
- $.entries[20].contentVersion: "aeb2403ff5db569d290b1ea649e1aeeca0c496f0"
+ $.entries[20].contentVersion: "dbe809b5c7f7d3846223ad5127e4c079811c2d91"
- $.entries[192].contentVersion: "73f5dd12a579c507d48432cd0a2318771b336167"
+ $.entries[192].contentVersion: "7d3f0f8b0e6b313eff96eb8dd0341e51512e1446"
```

