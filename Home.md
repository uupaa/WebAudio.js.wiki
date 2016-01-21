WebAudio.js を使うと、iOS デバイスの [WebAudio の制限](#ios-sound-limit)を緩和し、PC, Mobile (iOS / Android) でサウンドの再生部分を共通化できます。

```js
var audioContext = WebAudio.getContext();

console.log( audioContext.currentTime ); // -> 77.00607709750567
console.log( audioContext.state ); // -> "running"

audioContext.suspend();

console.log( audioContext.state ); // -> "suspended"
```

## iOS Sound limit

iOS デバイスにはサウンド再生に関する制限があり、ユーザの行動を起点にサウンドファイルのダウンロードや、WebAudioの再生を開始する必要があります。

この制限は一度クリアしてしまえば無くなりますが。この制限が機能している状態では、サウンドファイルのダウンロードは始まらず、音もなりません。

- `<audio>` の制限
    - audio.src = `sound-url` に指定したファイルは、touchstart, touchend, click などの DOMEvent ハンドラ内で
      audio.load() や audio.play() メソッドを実行しないとダウンロードが始まりません(つまり音が鳴りません)
    - `setTimeout(...)` などの Timer API を途中に挟んでしまうと、この制限はクリアされません。

- WebAudio の制限
    - touchstart, touchend, click などの DOMEvent ハンドラ内で `AudioBufferSourceNode#start()` を実行しないと音がでません
    - 音源ファイルのダウンロードや `AudioContext.decodeAudioData()` は可能です
    - `setTimeout(...)` などの Timer API を途中に挟んでしまうと、この制限はクリアされません。

[iOS デバイスにおける WebAudio の制限](https://gist.github.com/uupaa/f3ecf8c50412641b4f43#ios-%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B-webaudio-%E3%81%AE%E5%88%B6%E9%99%90) も参照してください。
