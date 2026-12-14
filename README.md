# CMH_PGY_Video

下一站．奇美｜PGY 招生影片 12/15（二）拍攝時程網頁。

- `index.html`：網頁本體（版面與功能）。
- `schedule.json`：時程資料。要改時間、地點、場次、演員、道具，只要改這個檔案。

## 怎麼改資料

1. 在 GitHub 打開 `schedule.json`，按右上角鉛筆圖示編輯。
2. 改完按 **Commit changes** 存檔。
3. 有開 GitHub Pages 的話，網頁約 1 分鐘內就會更新。

欄位說明：

| 欄位 | 意思 |
|---|---|
| `start`／`end` | 時段開始／結束，格式 `08:00` |
| `title` | 地點名稱或事項 |
| `building` | 大樓代號（對應 `buildings`：f5 第五、f1 第一、f2 第二、f3 第三、br 二五空橋、te 教學大樓） |
| `floor` | 樓層 |
| `nonShoot` | `true` 表示集合／午餐／轉場等非拍攝時段 |
| `scenes` | 這個時段要拍的場次：`no` 場次、`title` 短標題、`description` 拍攝內容、`cast` 演員／造型、`props` 道具 |
| `people` | 「看誰的通告」選單的名單；`match` 是在演員欄裡比對的字（沒填就用名字） |

注意：JSON 的文字要用雙引號，項目之間要有逗號，最後一項後面不能有逗號。
