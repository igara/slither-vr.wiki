# Neta5.マルチプレイ（オンライン）について

![](https://raw.githubusercontent.com/wiki/igara/slither-vr/image/neta5-1.png)

https://github.com/igara/slither-vr-realtime-server
が起動しているサーバの指定とサーバの接続

``` C#
// WebSocketサーバへの接続
web_socket = new WebSocket([https://github.com/igara/slither-vr-realtime-serverが起動しているIP:Port]);
// 接続の開始
web_socket.Connect();
```
https://github.com/igara/slither-vr/blob/ef4c03f4b0009a5a2b5c6b407f05f62f26125554/Assets/Slither/MultiDoom/MultiDoomSceneScript.cs#L185

クライアント側からWebSocketサーバへの接続が行われようとするとサーバ側でOpenイベントのメソッドが呼び出される  
このOpenイベントのタイミングでClientIDがサーバ側で作成される

``` Rust
fn on_open(&mut self, shake: ws::Handshake) -> ws::Result<()> {
    if let Some(addr) = try!(shake.remote_addr()) {
        let mut sha256: Sha256 = Sha256::new();
        sha256.input_str(&addr.to_string());
        let client_id = sha256.result_str();

        println!("client_ip:{}", addr);
        println!("client_id:{}", client_id);
        let _ = self.ws.send(client_id);
    }
    Ok(())
}
```
https://github.com/igara/slither-vr-realtime-server/blob/60e3b76/src/main.rs#L91-L102


クライアントの座標の位置受信などの送信

下記ではクライアントからJSON形式で位置や色の情報を送ろうとしている
https://github.com/igara/slither-vr/blob/ef4c03f4b0009a5a2b5c6b407f05f62f26125554/Assets/Slither/MultiDoom/MultiDoomSceneScript.cs#L250-L262

続いてサーバ側ではクライアントから来たJSONをbroadcastで全ユーザにJSONデータを教えようとする
https://github.com/igara/slither-vr-realtime-server/blob/60e3b76/src/main.rs#L107