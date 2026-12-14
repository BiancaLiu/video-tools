# 我的影片工具箱

一個入口頁，集中常用的影片工具：螢幕錄影＋逐字稿、影片剪輯、影片轉字幕、MP4 壓縮。

**網址：https://biancaliu.github.io/video-tools/**

## 工具

| 工具 | 形式 | 位置 |
| --- | --- | --- |
| 螢幕錄影＋逐字稿 | 網頁 | https://biancaliu.github.io/lecture-transcriber/ |
| 影片剪輯 | 網頁 | https://biancaliu.github.io/video-cutter/ |
| 影片轉字幕 | 網頁（剪輯工具裡的「自動產生字幕」） | https://biancaliu.github.io/video-cutter/ |
| MP4 壓縮 | 網頁版（瀏覽器內用 WebCodecs 壓縮，影片不上傳） | https://biancaliu.github.io/video-tools/compress/ |
| MP4 壓縮 | Windows 程式（PowerShell＋FFmpeg） | 本專案 `downloads/mp4-compressor.zip` |

## MP4 壓縮工具怎麼用

1. 在入口頁按「下載」，把壓縮檔整個解壓縮。
2. 雙擊「啟動 MP4 壓縮工具.bat」。出現「Windows 已保護您的電腦」時按「其他資訊」→「仍要執行」。
3. 第一次使用會問要不要下載免費的 FFmpeg（約 160 MB），按「是」。
4. 把影片拖進視窗，選用途，按「開始轉檔」。轉好的檔案放在原影片旁邊，檔名多了「_壓縮」。

## 授權

MIT License。網頁版壓縮使用 [Mediabunny](https://github.com/Vanilagy/mediabunny)（MPL-2.0，授權全文在 `compress/vendor/mediabunny-LICENSE.txt`）。FFmpeg 由使用者第一次執行時從 FFmpeg 官方建置來源下載，依其各自授權。
