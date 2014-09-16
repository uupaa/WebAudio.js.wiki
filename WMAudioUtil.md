WMAudioUtil.js は、Audio/WebAudio Utility 関数を提供します。

## WMAudioUtil.getAutoPlayFunction

WMAudioUtil.getAutoPlayFunction(ctx:AudioContext):Function は、iOSデバイスのタッチ/クリックイベントハンドラ内で呼び出す関数を返します。

iOS で WebAudio を利用する際は、ユーザのタッチ/クリックイベント起因の処理内で start() を行わなければ音が鳴らないというiOSの制限がありますが、getAutoPlayFunction が返す関数を使用すると、この制限を緩和し、iOSとAndroid デバイスの差を縮めることができます。

```js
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



```js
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