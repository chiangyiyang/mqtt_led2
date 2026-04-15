# MQTT LED Web Controller

這個頁面可對 `ccit/iot/led` 發送 `on` / `off`，並會監聽同一個 topic 來顯示燈泡亮/暗。

## 連線資訊
- Broker (WebSocket): `wss://broker.hivemq.com:8884/mqtt`
- Topic: `ccit/iot/led`

> 瀏覽器不支援直接使用 `mqtt://`，因此網頁採用等效的 `wss://` 連線。

## 執行方式
1. 在專案目錄啟動靜態伺服器：
   ```bash
   d:/Projects/CCIT/mqtt_test/.venv/Scripts/python.exe -m http.server 8000
   ```
2. 開啟：`http://localhost:8000`
   - 控制頁：`http://localhost:8000/index.html`
   - 燈泡監聽頁：`http://localhost:8000/led.html`
3. 等待狀態變成「已連線」，點擊「發送 ON」或「發送 OFF」。
4. 當收到 topic 訊息：
   - `on`：頁面燈泡顯示亮
   - `off`：頁面燈泡顯示暗

## 驗證訊息
可用另一個終端訂閱 topic：

```bash
mosquitto_sub -h test.mosquitto.org -t "ccit/iot/led" -v
```

點按網頁按鈕後，應看到：
- `ccit/iot/led on`
- `ccit/iot/led off`
