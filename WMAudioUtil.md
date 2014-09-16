WMAudioUtil.js は、Audio と WebAudio に関係した便利な機能を提供します。

## WMAudioUtil.getAutoPlayFunction

WMAudioUtil.getAutoPlayFunction(ctx:AudioContext):Function は、引数を取らず、戻り値も返さない関数を返します。  
この関数をアプリのタイトル画面の「進む」ボタンなどの、適当なタッチ(クリック)イベントハンドラ内で実行しておくことで、以後は好きなタイミングでサウンドが再生可能になります。

この関数は iOS デバイスの [Audio/WebAudio の制限](#ios-sound-limit)を緩和し、iOS デバイスでも他の環境と同様にサウンドを再生できるようになります。




```js
// source code
var SILENT_M4A = [
    0,0,0,24,102,116,121,112,77,52,65,32,0,0,2,0,105,115,111,109,105,115,111, ... ];

function WMAudioUtil_getAutoPlayFunction(ctx) { // @arg AudioContext
                                                // @ret Function
//{@dev
    $valid($type(ctx, "AudioContext|webkitAudioContext"), WMAudioUtil_getAutoPlayFunction, "ctx");
//}@dev

    var source = ctx["createBufferSource"]();

    ctx["decodeAudioData"](new Uint8Array(SILENT_M4A).buffer, function(buffer) {
        source.buffer = buffer;
    });
    return function() {
        if (source) {
            source["start"](0);
            source["stop"](0);
          //source.buffer = null; -> throw
            source = null;
        }
    };
}
```


```js
// demo
var ctx = window.AudioContext       ? new window.AudioContext()
        : window.webkitAudioContext ? new window.webkitAudioContext() : null;
var autoPlay = WMAudioUtil.getAutoPlayFunction(ctx);


var buffer = {}; // decodedBuffer. { url: buffer, ... }
var source = {}; // AudioBufferSourceNode. { url: node ... }

function _loadAndAutoPlay(url, play) {
  var xhr = new XMLHttpRequest();
  xhr.onload = function() {
    ctx.decodeAudioData(xhr.response, function(buffer) {
      buffer[url] = buffer;
      source[url] = ctx.createBufferSource();
      source[url].buffer = buffer;
      source[url].connect(ctx.destination);
      if (play) {
        source[url].start(0);
      }
    });
  };
  xhr.responseType = "arraybuffer";
  xhr.open("GET", url);
  xhr.send();
}

_loadAndAutoPlay("demo.m4a", true); // Auto play, supports iOS Devices.

<input type="button" value="enable auto play" onclick="autoPlay()"></input>
```

## iOS Sound limit
iOS デバイスにはサウンド再生に関する以下の制限があります

- Audio では、ユーザのタッチ(クリック)イベントハンドラ内で audio.load を実行しないとダウンロードが開始しない
- WebAudio でも同様に、イベントハンドラ内で start() を実行しないと再生が始まらない(音源のダウンロードやデコードは事前に可能)

[iOS デバイスにおける WebAudio の制限](https://gist.github.com/uupaa/f3ecf8c50412641b4f43#ios-%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B-webaudio-%E3%81%AE%E5%88%B6%E9%99%90)も参照してください