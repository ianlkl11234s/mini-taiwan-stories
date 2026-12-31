# Mini Taiwan Stories

**用資料和可以移動的地圖，說台灣的故事。**

每篇文章從一個關於土地的問題開始，再用地圖、圖表和資料來源回答。

### [▶ 閱讀故事](https://mini-tw-demo-irrigation.itsmigu.com/)

[English](README.md) · **繁體中文** · [回報錯誤](https://github.com/ianlkl11234s/mini-taiwan-stories/issues)

[![台灣灌溉與排水故事的開頭](docs/images/irrigation.jpg)](https://mini-tw-demo-irrigation.itsmigu.com/)

## 現在可以讀

| 故事 | 在說什麼 |
|---|---|
| [七萬公里的水路](https://mini-tw-demo-irrigation.itsmigu.com/articles/demo-irrigation/) | 灌溉與排水怎麼形塑台灣的平原 |
| [台灣貼著深海的一側](https://mini-tw-demo-irrigation.itsmigu.com/articles/bathymetry/) | 從海底地形看火山島和離岸風場 |

台鐵的故事還在寫。你也可以到 [Mini Taiwan Pulse 部落格](https://mini-taiwan-pulse.itsmigu.com/blog/)讀較短的文章。

## 我們怎麼確認數字

- **數字可以追查。** 我們的規則是：文章裡的每個數字，都要記錄來源、日期和算法。可以看[海底地形故事的資料檔](articles/bathymetry/data.json)。
- **先說清楚定義。** 使用數字前，會先說明它計算的是什麼。
- **說明缺口。** 沒有資料的地方會直說，不用猜的。
- **官方數字優先。** 沒有官方數字時，才自己計算。

這些規則寫在我們的[寫作指南](docs/editorial/ARTICLE_GUIDELINES.md)裡。

## 怎麼製作

文字、圖表和資料紀錄都在這個 repo。地圖來自 [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse)，它可以嵌入任何網頁。

- **地圖是活的，後面還墊著一張圖。** 每張地圖都可以移動。海底地形那篇在地圖後面放了靜態圖片，載入時不會一片空白。見[地圖清單](articles/bathymetry/embeds.json)。
- **地圖不會卡住捲動。** 你啟用之前，它們不會跟著手勢移動。
- **數字可以重新計算。** 台鐵故事用到的查詢都存成 [SQL 檔](articles/01-tra/queries/)，和文章放在一起。

資料夾結構和發布方式，請看[技術文件](docs/TECHNICAL.md)。

## 授權

這個 repo 目前還沒有授權條款。想使用文字、圖表或程式碼，請[先詢問](https://github.com/ianlkl11234s/mini-taiwan-stories/issues)。歡迎直接分享文章連結。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
