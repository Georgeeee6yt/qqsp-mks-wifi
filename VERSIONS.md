# QQ-S Pro MKS Wi-Fi 韌體 — 版本對照

這個 repo 的版本標籤無法從推送環境建立，各版對應的 commit 列在這裡。

| 版本 | commit | 說明 |
|---|---|---|
| QQS1.12（261223e） | [`6cab95d`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/6cab95da0b1902b609760dcb5cd3191d0aeaf6ee) | 4 Mbps 傳檔（需主板 v3.4.5 以上）；上傳時手機螢幕保持亮；上傳中斷時主板一起結束；主板確認存好才顯示成功（需主板 v3.4.6）；網頁可以刪除 G-code 檔、SD 卡滿了會說明（需主板 v3.4.7 以上） |
| QQS1.11 | [`5e085ef`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/5e085ef44a5c60a6ed00ada091d8c70dfc7e0293) | QQS1.11: language switch also relabels scanned open networks and clears one-off messages; a bad stored language value falls back to the browser language (GPT review W01) |
| QQS1.10 | [`cd8c4a4`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/cd8c4a4d52906137cb293d87ae363eee5210bd67) | QQS1.10: English web page (🌍 Language at the top right, remembered per browser, first visit follows the browser language) |
| QQS1.9 | [`5eb37a1`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/5eb37a11ad633629b1d18a9429d40b0cfb18e69c) | QQS1.9: uploads work again (no M2016 before the file-start packet); 上傳 / 上傳後列印 buttons; print-after-upload waits for the list refresh |
| QQS1.8 | [`fb8a807`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/fb8a807833d560332440275d2f10b276d311fea5) | QQS1.8: NTP time for the board's files (M2016); web upload offers .gcode for G-code with another extension |
| QQS1.7 | [`3dea424`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/3dea4244f8f9a32c231179df556042a9f98798aa) | QQS1.7: pause / resume / stop buttons on the web page (/ctl -> M2015) |
| QQS1.6 | [`c7f65f1`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/c7f65f1f68c32c77ed2aadd518bfd44f4a63bdb3) | QQS1.6: lwIP MSS 1240 instead of 536 (upload speed) |
| QQS1.5 | [`17b8927`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/17b8927fcb051cea3ca0006d9ab1d9184cb90e0f) | QQS1.5: lwIP with MSS 536; drop clients that stop acknowledging; page polls one request at a time |
| QQS1.4 | [`a7ab8c6`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/a7ab8c6cd503f4500ae8705466732e61b4aeb273) | QQS1.4: DHCP host name QQS-Pro (routers showed ESP_xxxxxx) |
| QQS1.3 | [`270f574`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/270f574c7e8f4196b04b31979fd7645c29bd34c2) | QQS1.3: free the SD list after /files hands it out; heap low-water mark |
| QQS1.2 | [`35874c0`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/35874c07c2c7127f3fdea868d395bbf799761abd) | QQS1.2: SD card list and starting a print from the web page |
| QQS1.1 | [`1502186`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/15021862eb740ed0e4045b4de1a4a279aabd3784) | QQS1.1: printer card on the web page (M2012 status, animations) |
| QQS1.0 | [`c7e9f4d`](https://github.com/Georgeeee6yt/qqsp-mks-wifi/commit/c7e9f4d4b663a014365ee9ddd9acce3a8349402a) | QQS-Pro web page (upload, Wi-Fi scan / connect / hotspot), README, mock server for testing |

## 在本機補上標籤

```sh
git tag QQS1.0 c7e9f4d4b663a014365ee9ddd9acce3a8349402a
git tag QQS1.1 15021862eb740ed0e4045b4de1a4a279aabd3784
git tag QQS1.2 35874c07c2c7127f3fdea868d395bbf799761abd
git tag QQS1.3 270f574c7e8f4196b04b31979fd7645c29bd34c2
git tag QQS1.4 a7ab8c6cd503f4500ae8705466732e61b4aeb273
git tag QQS1.5 17b8927fcb051cea3ca0006d9ab1d9184cb90e0f
git tag QQS1.6 c7f65f1f68c32c77ed2aadd518bfd44f4a63bdb3
git tag QQS1.7 3dea4244f8f9a32c231179df556042a9f98798aa
git push origin --tags
```
