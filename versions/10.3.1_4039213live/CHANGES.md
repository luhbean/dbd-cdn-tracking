# live · 10.3.1_4039213live

| | |
|---|---|
| Build date | 2026-12-02 16:22 UTC |
| CDN version | `10.3.1_4039213live-1796228558` |
| Key | `10.3.1_live` |
| Compared with | [10.3.0_4035631live](../10.3.0_4035631live/CHANGES.md) (2026-12-01 17:05 UTC) |

## Summary

**0** added · **18** modified · **8** removed · 194 unchanged

## Removed files

- `images/T_UI_ChapterBundle_Terrifier.png`
- `images/T_UI_CollectionBanner_Scooby_Doo.png`
- `images/T_UI_CollectionBanner_Terrifier.png`
- `images/T_UI_SpecialPack_NewPlayer_Killer.png`
- `images/T_UI_SpecialPack_NewPlayer_Survivor.png`
- `images/T_UI_SpecialPack_Scooby_Doo.png`
- `images/T_UI_SpecialPack_Terrifier.png`
- `images/T_UI_icon_Event_Map.png`

## Modified files

### [`catalog.json`](catalog.json)

[Full line-by-line diff](diffs/catalog.json.diff)

```diff
- $[id=WAF_004].defaultCost[0].currencyId: "Cells"
+ $[id=WAF_004].defaultCost[0].currencyId: "WinterEventCurrency"
- $[id=WAF_004].defaultCost[0].price: 50
+ $[id=WAF_004].defaultCost[0].price: 100
+ $[id=WAF_004].metaData.availablePeriods
+ $[id=WAF_004].metaData.limitedTimeEndDate: "2027-01-05T16:00:00"
+ $[id=WAF_004].metaData.limitedTimeEndDateInMs: 1799164800000
- $[id=WAF_004].metaData.eventID: "Winter2025"
+ $[id=WAF_004].metaData.eventID: "Winter2026"
- $[id=WAF_004].metaData.releaseDate: "2026-12-01T16:00:00"
+ $[id=WAF_004].metaData.releaseDate: "2026-12-08T16:00:00"
- $[id=WAF_004].metaData.releaseDateInMs: 1796140800000
+ $[id=WAF_004].metaData.releaseDateInMs: 1796745600000
- $[id=WAF_004].purchasable: false
+ $[id=WAF_004].purchasable: true
- $[id=WAF_BNR_08].defaultCost[0].currencyId: "Cells"
+ $[id=WAF_BNR_08].defaultCost[0].currencyId: "WinterEventCurrency"
- $[id=WAF_BNR_08].defaultCost[0].price: 150
+ $[id=WAF_BNR_08].defaultCost[0].price: 100
- $[id=WAF_BNR_08].metaData.availablePeriods[0].startDate: "2026-12-01T16:00:00"
+ $[id=WAF_BNR_08].metaData.availablePeriods[0].startDate: "2026-12-08T16:00:00"
- $[id=WAF_BNR_08].metaData.availablePeriods[0].startDateInMs: 1796140800000
+ $[id=WAF_BNR_08].metaData.availablePeriods[0].startDateInMs: 1796745600000
- $[id=WAF_BNR_08].metaData.eventID: "Winter2025"
+ $[id=WAF_BNR_08].metaData.eventID: "Winter2026"
- $[id=WAF_BNR_08].metaData.releaseDate: "2026-12-01T16:00:00"
+ $[id=WAF_BNR_08].metaData.releaseDate: "2026-12-08T16:00:00"
- $[id=WAF_BNR_08].metaData.releaseDateInMs: 1796140800000
+ $[id=WAF_BNR_08].metaData.releaseDateInMs: 1796745600000
- $[id=WAF_BNR_08].purchasable: false
+ $[id=WAF_BNR_08].purchasable: true
+ $[id=10.0.0_Ugly_Sweater_Bundle].metaData.imagePath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Gelato/T_UI_SpecialPack_UglySweaters.T_UI_SpecialPack_UglySweaters"
- $[id=Recurring_Charm_Bundle_261201].consumptionReward[id=FL_016]
- $[id=Recurring_Charm_Bundle_261201].defaultCost[0].price: 140
+ $[id=Recurring_Charm_Bundle_261201].defaultCost[0].price: 105
- $[id=Recurring_Charm_Bundle_261201].metaData.fullPrice[0].price: 140
+ $[id=Recurring_Charm_Bundle_261201].metaData.fullPrice[0].price: 105
```

### [`challengeLocs/challengeText_de.json`](challengeLocs/challengeText_de.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_de.json.diff)

```diff
- $.locText[221].text: "Hake <b>{0} Überlebende(n)</b> in „Kalt bis auf die Knochen“ fest."
+ $.locText[221].text: "Hake {0} Überlebende(n) in „Kalt bis auf die Knochen“ fest."
```

### [`challengeLocs/challengeText_en.json`](challengeLocs/challengeText_en.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_en.json.diff)

```diff
- $.locText[221].text: "Hook <b>{0} Survivor(s)</b> in Bone Chill"
+ $.locText[221].text: "Hook {0} Survivor(s) in Bone Chill"
```

### [`challengeLocs/challengeText_es-MX.json`](challengeLocs/challengeText_es-MX.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_es-MX.json.diff)

```diff
- $.locText[221].text: "Cuelga a <b>{0} sobreviviente(s)</b> en Frío en los huesos."
+ $.locText[221].text: "Cuelga a {0} sobreviviente(s) en Frío en los huesos."
```

### [`challengeLocs/challengeText_es.json`](challengeLocs/challengeText_es.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_es.json.diff)

```diff
- $.locText[221].text: "Cuelga a <b>{0} superviviente(s)</b> en Frío en los huesos."
+ $.locText[221].text: "Cuelga a {0} superviviente(s) en Frío en los huesos."
```

### [`challengeLocs/challengeText_it.json`](challengeLocs/challengeText_it.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_it.json.diff)

```diff
- $.locText[221].text: "Appendi al gancio <b>{0} sopravvissuto/i</b> in Ossa congelate"
+ $.locText[221].text: "Appendi al gancio {0} sopravvissuto/i in Ossa congelate"
```

### [`challengeLocs/challengeText_ja.json`](challengeLocs/challengeText_ja.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_ja.json.diff)

```diff
- $.locText[221].text: "極寒で<b>生存者{0}人</b>をフックに吊るす\\n"
+ $.locText[221].text: "極寒で生存者{0}人をフックに吊るす\\n"
```

### [`challengeLocs/challengeText_ko.json`](challengeLocs/challengeText_ko.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_ko.json.diff)

```diff
- $.locText[221].text: "매서운 추위에서 갈고리에 <b>생존자 {0}명</b> 걸기"
+ $.locText[221].text: "매서운 추위에서 갈고리에 생존자 {0}명 걸기"
```

### [`challengeLocs/challengeText_pl.json`](challengeLocs/challengeText_pl.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_pl.json.diff)

```diff
- $.locText[221].text: "Powieś na haku tylu <b>ocalałych</b> podczas „Do szpiku kości”: {0}"
+ $.locText[221].text: "Powieś na haku tylu ocalałych podczas „Do szpiku kości”: {0}"
- $.locText[733].text: "{0} раз(а) выполните задания торгового центра «Хартшорн»."
+ $.locText[733].text: "Ukończ tyle zadań galerii handlowej Hartshorne: {0}."
- $.locText[743].text: "{0} раз(а) завершите матч в торговом центре «Хартшорн»."
+ $.locText[743].text: "Ukończ tyle prób w galerii handlowej Hartshorne: {0}."
```

### [`challengeLocs/challengeText_pt-BR.json`](challengeLocs/challengeText_pt-BR.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_pt-BR.json.diff)

```diff
- $.locText[221].text: "Enganche <b>{0} Sobrevivente(s)</b> em Frio de Matar"
+ $.locText[221].text: "Enganche {0} Sobrevivente(s) em Frio de Matar"
```

### [`challengeLocs/challengeText_ru.json`](challengeLocs/challengeText_ru.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_ru.json.diff)

```diff
- $.locText[221].text: "Подвесьте на крюк <b>выживших {0} раз(а)</b> в «Пробирающем холоде»"
+ $.locText[221].text: "Подвесьте на крюк выживших {0} раз(а) в «Пробирающем холоде»"
- $.locText[733].text: "Ukończ tyle zadań galerii handlowej Hartshorne: {0}."
+ $.locText[733].text: "{0} раз(а) выполните задания торгового центра «Хартшорн»."
- $.locText[743].text: "Ukończ tyle prób w galerii handlowej Hartshorne: {0}."
+ $.locText[743].text: "{0} раз(а) завершите матч в торговом центре «Хартшорн»."
```

### [`challengeLocs/challengeText_th.json`](challengeLocs/challengeText_th.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_th.json.diff)

```diff
- $.locText[221].text: "แขวนตะขอ<b>ผู้รอดชีวิต {0} คน</b>ในหนาวเสียดกระดูก"
+ $.locText[221].text: "แขวนตะขอผู้รอดชีวิต {0} คนในหนาวเสียดกระดูก"
```

### [`challengeLocs/challengeText_zh-Hans.json`](challengeLocs/challengeText_zh-Hans.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_zh-Hans.json.diff)

```diff
- $.locText[221].text: "在刺骨严寒活动中钩住<b>{0}名逃生者</b>"
+ $.locText[221].text: "在刺骨严寒活动中钩住{0}名逃生者"
```

### [`challengeLocs/challengeText_zh-Hant.json`](challengeLocs/challengeText_zh-Hant.json)

[Full line-by-line diff](diffs/challengeLocs/challengeText_zh-Hant.json.diff)

```diff
- $.locText[221].text: "在刺骨寒慄中鉤住<b>{0}名倖存者</b>"
+ $.locText[221].text: "在刺骨寒慄中鉤住{0}名倖存者"
```

### [`contentSchedule.json`](contentSchedule.json)

[Full line-by-line diff](diffs/contentSchedule.json.diff)

```diff
- $.schedule[4].LinkedEventId: "MapShowcaseWaffle"
- $.schedule[4].Description: "MapShowcase Map List"
+ $.schedule[4].Description: "EventMapAdjust"
- $.schedule[4].GameModes[]: "MapShowcase"
+ $.schedule[4].GameModes[]: "SeasonalEvent"
+ $.schedule[4].MapsWeight.Apl_Level_01: "45"
+ $.schedule[4].MapsWeight.Apl_Level_02: "45"
+ $.schedule[4].MapsWeight.Apl_Shack: "70"
+ $.schedule[4].MapsWeight.Asy_Asylum: "90"
+ $.schedule[4].MapsWeight.Ecl_Level_01: "45"
+ $.schedule[4].MapsWeight.Ecl_Level_WestSide: "45"
+ $.schedule[4].MapsWeight.Frm_Barn: "45"
+ $.schedule[4].MapsWeight.Frm_Cornfield: "45"
+ $.schedule[4].MapsWeight.Frm_Silo: "45"
+ $.schedule[4].MapsWeight.Frm_Slaughterhouse: "45"
+ $.schedule[4].MapsWeight.Glo_Level_01: "200"
+ $.schedule[4].MapsWeight.Ind_Foundry: "45"
+ $.schedule[4].MapsWeight.Ion_Shack: "60"
+ $.schedule[4].MapsWeight.Ion_level_01: "45"
+ $.schedule[4].MapsWeight.Jnk_Garage: "45"
+ $.schedule[4].MapsWeight.Jnk_Lodge: "45"
+ $.schedule[4].MapsWeight.Jnk_Office: "45"
+ $.schedule[4].MapsWeight.Kny_Cottage: "200"
+ $.schedule[4].MapsWeight.Mtr_Level_1: "60"
+ $.schedule[4].MapsWeight.Qat_Lab: "45"
+ $.schedule[4].MapsWeight.Ukr_Saloon: "200"
- $.schedule[4].MapsWeight.LM_Liminal: "1000"
+ $.schedule[4].MapsWeight.LM_Liminal: "200"
- $.schedule[4].Priority: "7"
+ $.schedule[4].Priority: "6"
+ $.schedule[5]
```

### [`dynamicContent/DynamicContent.json`](dynamicContent/DynamicContent.json)

[Full line-by-line diff](diffs/dynamicContent/DynamicContent.json.diff)

```diff
- $.entries[0].contentVersion: "a37de56bbf759acee4e1c8a177d7e64c0d5652e8"
+ $.entries[0].contentVersion: "2fb6fb0393c84c836203afd6f6788486aec41f67"
- $.entries[0].downloadStrategy: "preferPackaged"
+ $.entries[0].downloadStrategy: "preferRemote"
- $.entries[0].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Waffle/T_UI_SpecialPack_Scooby_Doo.T_UI_SpecialPack_Scooby_Doo"
+ $.entries[0].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Vanilla/T_UI_CollectionBanner_StrangerThings_Vecna.T_UI_CollectionBanner_StrangerThings_Vecna"
- $.entries[0].uri: "images/T_UI_SpecialPack_Scooby_Doo.png"
+ $.entries[0].uri: "images/T_UI_CollectionBanner_StrangerThings_Vecna.png"
- $.entries[1].contentVersion: "082e4aabb399d9850dae090b4d2a9cff671f4e1e"
+ $.entries[1].contentVersion: "c5133d5babbfee41cabd6215fc138c3109d8798f"
- $.entries[1].downloadStrategy: "preferPackaged"
+ $.entries[1].downloadStrategy: "preferRemote"
- $.entries[1].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Waffle/T_UI_SpecialPack_NewPlayer_Killer.T_UI_SpecialPack_NewPlayer_Killer"
+ $.entries[1].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Vanilla/T_UI_SpecialPack_StrangerThings_Vecna.T_UI_SpecialPack_StrangerThings_Vecna"
- $.entries[1].uri: "images/T_UI_SpecialPack_NewPlayer_Killer.png"
+ $.entries[1].uri: "images/T_UI_SpecialPack_StrangerThings_Vecna.png"
- $.entries[2].contentVersion: "e0d1ffaebbb50230d0e49c25ccc57d628ffef304"
+ $.entries[2].contentVersion: "f7c93776f522193fdbac58c1416ed2bb8ee190ec"
- $.entries[2].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Waffle/T_UI_SpecialPack_NewPlayer_Survivor.T_UI_SpecialPack_NewPlayer_Survivor"
+ $.entries[2].packagedPath: "/DBDUICore/Assets/HUD/Tutorial/T_UI_Tutorial_ImageBG_GenQuest1.T_UI_Tutorial_ImageBG_GenQuest1"
- $.entries[2].uri: "images/T_UI_SpecialPack_NewPlayer_Survivor.png"
+ $.entries[2].uri: "images/T_UI_Tutorial_ImageBG_GenQuest1.png"
- $.entries[3].contentVersion: "2fb6fb0393c84c836203afd6f6788486aec41f67"
+ $.entries[3].contentVersion: "4ae305ae1f966db3228ce77826da57e2ece140b4"
- $.entries[3].downloadStrategy: "preferRemote"
+ $.entries[3].downloadStrategy: "preferPackaged"
- $.entries[3].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Vanilla/T_UI_CollectionBanner_StrangerThings_Vecna.T_UI_CollectionBanner_StrangerThings_Vecna"
+ $.entries[3].packagedPath: "/DBDUICore/Assets/HUD/Tutorial/T_UI_Tutorial_ImageBG_cosmetic.T_UI_Tutorial_ImageBG_cosmetic"
- $.entries[3].uri: "images/T_UI_CollectionBanner_StrangerThings_Vecna.png"
+ $.entries[3].uri: "images/T_UI_Tutorial_ImageBG_cosmetic.png"
- $.entries[4].contentVersion: "c5133d5babbfee41cabd6215fc138c3109d8798f"
+ $.entries[4].contentVersion: "f8c74b123d0ba3a66d82d9ba6e26486b88797b88"
- $.entries[4].downloadStrategy: "preferRemote"
+ $.entries[4].downloadStrategy: "preferPackaged"
- $.entries[4].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Vanilla/T_UI_SpecialPack_StrangerThings_Vecna.T_UI_SpecialPack_StrangerThings_Vecna"
+ $.entries[4].packagedPath: "/DBDUICore/Assets/HUD/Tutorial/T_UI_Tutorial_ImageBG_gift.T_UI_Tutorial_ImageBG_gift"
- $.entries[4].uri: "images/T_UI_SpecialPack_StrangerThings_Vecna.png"
+ $.entries[4].uri: "images/T_UI_Tutorial_ImageBG_gift.png"
- $.entries[5].contentVersion: "07c7263f9b26989d803e43fd6bcec9595a455c73"
+ $.entries[5].contentVersion: "2fb6fb0393c84c836203afd6f6788486aec41f67"
- $.entries[5].downloadStrategy: "preferPackaged"
+ $.entries[5].downloadStrategy: "preferRemote"
- $.entries[5].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Waffle/T_UI_CollectionBanner_Scooby_Doo.T_UI_CollectionBanner_Scooby_Doo"
+ $.entries[5].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Vanilla/T_UI_CollectionBanner_StrangerThings_Vecna.T_UI_CollectionBanner_StrangerThings_Vecna"
- $.entries[5].uri: "images/T_UI_CollectionBanner_Scooby_Doo.png"
+ $.entries[5].uri: "images/T_UI_CollectionBanner_StrangerThings_Vecna.png"
- $.entries[6].contentVersion: "a37de56bbf759acee4e1c8a177d7e64c0d5652e8"
+ $.entries[6].contentVersion: "c5133d5babbfee41cabd6215fc138c3109d8798f"
- $.entries[6].downloadStrategy: "preferPackaged"
+ $.entries[6].downloadStrategy: "preferRemote"
- $.entries[6].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Waffle/T_UI_SpecialPack_Scooby_Doo.T_UI_SpecialPack_Scooby_Doo"
+ $.entries[6].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Vanilla/T_UI_SpecialPack_StrangerThings_Vecna.T_UI_SpecialPack_StrangerThings_Vecna"
- $.entries[6].uri: "images/T_UI_SpecialPack_Scooby_Doo.png"
+ $.entries[6].uri: "images/T_UI_SpecialPack_StrangerThings_Vecna.png"
- $.entries[7].contentVersion: "6a844573d4f9d84c37d6694d2118687a044d17cb"
+ $.entries[7].contentVersion: "8c32f07cab73576d239f544757dcfa09e2078ba1"
- $.entries[7].downloadStrategy: "preferPackaged"
+ $.entries[7].downloadStrategy: "preferRemote"
- $.entries[7].enableChecksum: false
+ $.entries[7].enableChecksum: true
- $.entries[7].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Waffle/T_UI_CollectionBanner_Terrifier.T_UI_CollectionBanner_Terrifier"
+ $.entries[7].packagedPath: ""
- $.entries[7].schema: "s3verbin://"
+ $.entries[7].schema: "s3ver://"
- $.entries[7].uri: "images/T_UI_CollectionBanner_Terrifier.png"
+ $.entries[7].uri: "catalog.json"
- $.entries[8].contentVersion: "87ee7b7298808774a08a92b10c38f3902e8b523b"
+ $.entries[8].contentVersion: "5cd1b001b86686e09f3a17e92a73f32d943ef4d1"
- $.entries[8].downloadStrategy: "preferPackaged"
+ $.entries[8].downloadStrategy: "preferRemote"
- $.entries[8].enableChecksum: false
+ $.entries[8].enableChecksum: true
- $.entries[8].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Waffle/T_UI_SpecialPack_Terrifier.T_UI_SpecialPack_Terrifier"
+ $.entries[8].packagedPath: ""
- $.entries[8].schema: "s3verbin://"
+ $.entries[8].schema: "s3ver://"
- $.entries[8].uri: "images/T_UI_SpecialPack_Terrifier.png"
+ $.entries[8].uri: "bonusPointEventsContent.json"
- $.entries[9].contentVersion: "f7c93776f522193fdbac58c1416ed2bb8ee190ec"
+ $.entries[9].contentVersion: "74f48b08a8ce5d77afc6d69262f66acfb1a38eb8"
- $.entries[9].downloadStrategy: "preferPackaged"
+ $.entries[9].downloadStrategy: "preferRemote"
- $.entries[9].enableChecksum: false
+ $.entries[9].enableChecksum: true
- $.entries[9].packagedPath: "/DBDUICore/Assets/HUD/Tutorial/T_UI_Tutorial_ImageBG_GenQuest1.T_UI_Tutorial_ImageBG_GenQuest1"
+ $.entries[9].packagedPath: ""
- $.entries[9].schema: "s3verbin://"
+ $.entries[9].schema: "s3ver://"
- $.entries[9].uri: "images/T_UI_Tutorial_ImageBG_GenQuest1.png"
+ $.entries[9].uri: "freetoplay/NA/event.json"
- $.entries[10].contentVersion: "4ae305ae1f966db3228ce77826da57e2ece140b4"
+ $.entries[10].contentVersion: "74f48b08a8ce5d77afc6d69262f66acfb1a38eb8"
- $.entries[10].downloadStrategy: "preferPackaged"
+ $.entries[10].downloadStrategy: "preferRemote"
- $.entries[10].enableChecksum: false
+ $.entries[10].enableChecksum: true
- $.entries[10].packagedPath: "/DBDUICore/Assets/HUD/Tutorial/T_UI_Tutorial_ImageBG_cosmetic.T_UI_Tutorial_ImageBG_cosmetic"
+ $.entries[10].packagedPath: ""
- $.entries[10].schema: "s3verbin://"
+ $.entries[10].schema: "s3ver://"
- $.entries[10].uri: "images/T_UI_Tutorial_ImageBG_cosmetic.png"
+ $.entries[10].uri: "freetoplay/EU/event.json"
- $.entries[11].contentVersion: "f8c74b123d0ba3a66d82d9ba6e26486b88797b88"
+ $.entries[11].contentVersion: "786dbabc120fa1da0c62e201a5a10d00c7b2546d"
- $.entries[11].downloadStrategy: "preferPackaged"
+ $.entries[11].downloadStrategy: "preferRemote"
- $.entries[11].enableChecksum: false
+ $.entries[11].enableChecksum: true
- $.entries[11].packagedPath: "/DBDUICore/Assets/HUD/Tutorial/T_UI_Tutorial_ImageBG_gift.T_UI_Tutorial_ImageBG_gift"
+ $.entries[11].packagedPath: ""
- $.entries[11].schema: "s3verbin://"
+ $.entries[11].schema: "s3ver://"
- $.entries[11].uri: "images/T_UI_Tutorial_ImageBG_gift.png"
+ $.entries[11].uri: "archiveQuests/Anniversary2022.json"
- $.entries[12].contentVersion: "81ad04c29b4173a3ba4c650b08113c21d3568083"
+ $.entries[12].contentVersion: "9d12a6dde3fa6448c59a83aca428d96a28918abb"
- $.entries[12].downloadStrategy: "preferPackaged"
+ $.entries[12].downloadStrategy: "preferRemote"
- $.entries[12].enableChecksum: false
+ $.entries[12].enableChecksum: true
- $.entries[12].packagedPath: "/DBDUICore/Assets/Common/Event/Community/T_UI_icon_Event_Map.T_UI_icon_Event_Map"
+ $.entries[12].packagedPath: ""
- $.entries[12].schema: "s3verbin://"
+ $.entries[12].schema: "s3ver://"
- $.entries[12].uri: "images/T_UI_icon_Event_Map.png"
+ $.entries[12].uri: "archiveQuests/Anniversary2023.json"
- $.entries[13].contentVersion: "ca537f4e3ec0613640f3d87ec12504f6b93b89b8"
+ $.entries[13].contentVersion: "1197d60d2ae4f838eace3c00dbd58c4b4dbbcf49"
- $.entries[13].downloadStrategy: "preferPackaged"
+ $.entries[13].downloadStrategy: "preferRemote"
- $.entries[13].enableChecksum: false
+ $.entries[13].enableChecksum: true
- $.entries[13].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/ChapterBundles/T_UI_ChapterBundle_Terrifier.T_UI_ChapterBundle_Terrifier"
+ $.entries[13].packagedPath: ""
- $.entries[13].schema: "s3verbin://"
+ $.entries[13].schema: "s3ver://"
- $.entries[13].uri: "images/T_UI_ChapterBundle_Terrifier.png"
+ $.entries[13].uri: "archiveQuests/Anniversary2024.json"
- $.entries[14].contentVersion: "2fb6fb0393c84c836203afd6f6788486aec41f67"
+ $.entries[14].contentVersion: "c0393b80b28dd23863c17a91ef3e12b3e038116b"
- $.entries[14].enableChecksum: false
+ $.entries[14].enableChecksum: true
- $.entries[14].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Vanilla/T_UI_CollectionBanner_StrangerThings_Vecna.T_UI_CollectionBanner_StrangerThings_Vecna"
+ $.entries[14].packagedPath: ""
- $.entries[14].schema: "s3verbin://"
+ $.entries[14].schema: "s3ver://"
- $.entries[14].uri: "images/T_UI_CollectionBanner_StrangerThings_Vecna.png"
+ $.entries[14].uri: "archiveQuests/CalamariV1.json"
- $.entries[15].contentVersion: "c5133d5babbfee41cabd6215fc138c3109d8798f"
+ $.entries[15].contentVersion: "7a1d75b2463d14fc1658131ecf055bc092361e35"
- $.entries[15].enableChecksum: false
+ $.entries[15].enableChecksum: true
- $.entries[15].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Vanilla/T_UI_SpecialPack_StrangerThings_Vecna.T_UI_SpecialPack_StrangerThings_Vecna"
+ $.entries[15].packagedPath: ""
- $.entries[15].schema: "s3verbin://"
+ $.entries[15].schema: "s3ver://"
- $.entries[15].uri: "images/T_UI_SpecialPack_StrangerThings_Vecna.png"
+ $.entries[15].uri: "archiveQuests/CalamariV2.json"
- $.entries[16].contentVersion: "07c7263f9b26989d803e43fd6bcec9595a455c73"
+ $.entries[16].contentVersion: "8a0b562b1a1ba70e3755ed2b9f423bad7c3900d8"
- $.entries[16].downloadStrategy: "preferPackaged"
+ $.entries[16].downloadStrategy: "preferRemote"
- $.entries[16].enableChecksum: false
+ $.entries[16].enableChecksum: true
- $.entries[16].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Waffle/T_UI_CollectionBanner_Scooby_Doo.T_UI_CollectionBanner_Scooby_Doo"
+ $.entries[16].packagedPath: ""
- $.entries[16].schema: "s3verbin://"
+ $.entries[16].schema: "s3ver://"
- $.entries[16].uri: "images/T_UI_CollectionBanner_Scooby_Doo.png"
+ $.entries[16].uri: "archiveQuests/CalamariV3.json"
- $.entries[17].contentVersion: "a37de56bbf759acee4e1c8a177d7e64c0d5652e8"
+ $.entries[17].contentVersion: "22352a5016d9229fdb7cb53dd8224c2d2c411b73"
- $.entries[17].downloadStrategy: "preferPackaged"
+ $.entries[17].downloadStrategy: "preferRemote"
- $.entries[17].enableChecksum: false
+ $.entries[17].enableChecksum: true
- $.entries[17].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/BundleBanners/SpecialPack/Waffle/T_UI_SpecialPack_Scooby_Doo.T_UI_SpecialPack_Scooby_Doo"
+ $.entries[17].packagedPath: ""
- $.entries[17].schema: "s3verbin://"
+ $.entries[17].schema: "s3ver://"
- $.entries[17].uri: "images/T_UI_SpecialPack_Scooby_Doo.png"
+ $.entries[17].uri: "archiveQuests/ChocolateBoxGelato.json"
- $.entries[18].contentVersion: "6a844573d4f9d84c37d6694d2118687a044d17cb"
+ $.entries[18].contentVersion: "cbddce4a89f766b7a5a1d37bf82d2be3d6cfe904"
- $.entries[18].downloadStrategy: "preferPackaged"
+ $.entries[18].downloadStrategy: "preferRemote"
- $.entries[18].enableChecksum: false
+ $.entries[18].enableChecksum: true
- $.entries[18].packagedPath: "/Game/UI/UMGAssets/Icons/Banners/CollectionBanners/Waffle/T_UI_CollectionBanner_Terrifier.T_UI_CollectionBanner_Terrifier"
+ $.entries[18].packagedPath: ""
- $.entries[18].schema: "s3verbin://"
+ $.entries[18].schema: "s3ver://"
- $.entries[18].uri: "images/T_UI_CollectionBanner_Terrifier.png"
+ $.entries[18].uri: "archiveQuests/ChocolateBoxV1.json"
- $.entries[19].contentVersion: "87ee7b7298808774a08a92b10c38f3902e8b523b"
+ $.entries[19].contentVersion: "51f2a42cfc9a123a82487740d0f26ec8ed29fec5"
- $.entries[19].downloadStrategy: "preferPackaged"
+ $.entries[19].downloadStrategy: "preferRemote"
- $.entries[19].enableChecksum: false
+ $.entries[19].enableChecksum: true
… 877 more change(s) — see the commit diff for everything
```

### [`gameplayTunables.json`](gameplayTunables.json)

[Full line-by-line diff](diffs/gameplayTunables.json.diff)

```diff
- $.data["MapShowcase:TrackMMRScore"]: true
```

### [`recommendations.json`](recommendations.json)

[Full line-by-line diff](diffs/recommendations.json.diff)

```diff
- $.featuredCustomizationRecommendations[77].id: "Udon_W6"
+ $.featuredCustomizationRecommendations[77].id: "Vanilla_W1"
- $.featuredCustomizationRecommendations[77].recommendations[id=S53_outfit_007]
- $.featuredCustomizationRecommendations[77].recommendations[id=MT_outfit_037]
- $.featuredCustomizationRecommendations[77].recommendations[id=S34_outfit_027]
- $.featuredCustomizationRecommendations[77].recommendations[id=S41_outfit_023]
- $.featuredCustomizationRecommendations[77].recommendations[id=S28_outfit_035]
- $.featuredCustomizationRecommendations[77].recommendations[id=K35_outfit_019]
- $.featuredCustomizationRecommendations[77].recommendations[id=K33_outfit_013]
- $.featuredCustomizationRecommendations[77].recommendations[id=S54_outfit_006]
- $.featuredCustomizationRecommendations[77].recommendations[id=S54_outfit_006_01]
- $.featuredCustomizationRecommendations[77].recommendations[id=K44_outfit_006]
- $.featuredCustomizationRecommendations[77].recommendations[id=FM_Outfit_045].weight: 113
+ $.featuredCustomizationRecommendations[77].recommendations[id=FM_Outfit_045].weight: 50
- $.featuredCustomizationRecommendations[77].recommendations[id=SS_Outfit_034].weight: 112
+ $.featuredCustomizationRecommendations[77].recommendations[id=SS_Outfit_034].weight: 49
- $.featuredCustomizationRecommendations[77].recommendations[id=KK_outfit_042].weight: 111
+ $.featuredCustomizationRecommendations[77].recommendations[id=KK_outfit_042].weight: 48
- $.featuredCustomizationRecommendations[77].recommendations[id=K43_outfit_008].weight: 110
+ $.featuredCustomizationRecommendations[77].recommendations[id=K43_outfit_008].weight: 47
- $.featuredCustomizationRecommendations[77].recommendations[id=K30_outfit_022].weight: 109
+ $.featuredCustomizationRecommendations[77].recommendations[id=K30_outfit_022].weight: 45
- $.featuredCustomizationRecommendations[77].recommendations[id=K38_outfit_011].weight: 108
+ $.featuredCustomizationRecommendations[77].recommendations[id=K38_outfit_011].weight: 46
- $.featuredCustomizationRecommendations[78].id: "Vanilla_W1"
+ $.featuredCustomizationRecommendations[78].id: "Udon_W6"
+ $.featuredCustomizationRecommendations[78].recommendations[id=S53_outfit_007]
+ $.featuredCustomizationRecommendations[78].recommendations[id=MT_outfit_037]
+ $.featuredCustomizationRecommendations[78].recommendations[id=S34_outfit_027]
+ $.featuredCustomizationRecommendations[78].recommendations[id=S41_outfit_023]
+ $.featuredCustomizationRecommendations[78].recommendations[id=S28_outfit_035]
+ $.featuredCustomizationRecommendations[78].recommendations[id=K35_outfit_019]
+ $.featuredCustomizationRecommendations[78].recommendations[id=K33_outfit_013]
+ $.featuredCustomizationRecommendations[78].recommendations[id=S54_outfit_006]
+ $.featuredCustomizationRecommendations[78].recommendations[id=S54_outfit_006_01]
+ $.featuredCustomizationRecommendations[78].recommendations[id=K44_outfit_006]
- $.featuredCustomizationRecommendations[78].recommendations[id=FM_Outfit_045].weight: 50
+ $.featuredCustomizationRecommendations[78].recommendations[id=FM_Outfit_045].weight: 113
- $.featuredCustomizationRecommendations[78].recommendations[id=SS_Outfit_034].weight: 49
+ $.featuredCustomizationRecommendations[78].recommendations[id=SS_Outfit_034].weight: 112
- $.featuredCustomizationRecommendations[78].recommendations[id=KK_outfit_042].weight: 48
+ $.featuredCustomizationRecommendations[78].recommendations[id=KK_outfit_042].weight: 111
- $.featuredCustomizationRecommendations[78].recommendations[id=K43_outfit_008].weight: 47
+ $.featuredCustomizationRecommendations[78].recommendations[id=K43_outfit_008].weight: 110
- $.featuredCustomizationRecommendations[78].recommendations[id=K38_outfit_011].weight: 46
+ $.featuredCustomizationRecommendations[78].recommendations[id=K38_outfit_011].weight: 108
- $.featuredCustomizationRecommendations[78].recommendations[id=K30_outfit_022].weight: 45
+ $.featuredCustomizationRecommendations[78].recommendations[id=K30_outfit_022].weight: 109
```

