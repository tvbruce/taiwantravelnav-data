# 台灣旅遊導航的離線資料

這裡只放 App 使用的離線資料檔，由程式每週自動產製，檔案在 [Releases](../../releases)。

| 檔案 | 內容 | 來源與授權 |
|---|---|---|
| `basemap.pmtiles` | 離線向量地圖 | © OpenStreetMap contributors，[ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)；圖磚由 [Protomaps](https://protomaps.com) 產生 |
| `valhalla_tiles.tar` | 離線路網 | © OpenStreetMap contributors，ODbL 1.0；以 [Valhalla](https://github.com/valhalla/valhalla) 產生 |
| `places.sqlite` | 景點、美食、住宿、生活設施與執法設備 | 交通部觀光署、內政部警政署與各縣市政府，[政府資料開放授權條款第 1 版](https://data.gov.tw/license)；© OpenStreetMap contributors，ODbL 1.0 |
| `addresses.sqlite` | 門牌與路名 | © OpenStreetMap contributors，ODbL 1.0；南投縣、嘉義市為政府資料開放授權條款第 1 版 |

每一筆地點與執法設備都標示原始來源。各來源的資料日期寫在 `manifest.json` 與資料庫的 `source` 資料表。
