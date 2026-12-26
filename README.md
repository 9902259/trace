# trace

日本少女時尚商品雜誌的靜態網站。目前版本：0.1 beta（2026.12.05 這一期）。

- `index.html` 和 `fonts/`：網頁和字型。
- `assets/copyrighted` 分支：商品照和封面。這些圖片不放在 `main`，發布時才由 GitHub Actions 合在一起。
- 推送到 `main` 就會重新發布。只換圖片時，到 Actions 手動執行一次。

商品照片的版權屬於各品牌，封面由商品照製作。字型採用 SIL Open Font License，授權在 `fonts/licenses/`。
