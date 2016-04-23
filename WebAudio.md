## Namespace

Entity of WebAudio module is located in the global.WebModule.WebAudio.
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> WebAudio モジュールの実体は、global.WebModule.WebAudio にあります。
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.WebAudio でもアクセス可能になります。

## API

- [WebAudio.init](#webaudioinit)()
- [WebAudio.ready](#webaudioready)
- [WebAudio.getContext](#webaudiogetcontext)()

## WebAudio.init

`WebAudio.init(readyCallback:Function, target:Node|MouseEvent|TouchEvent = document.body):void` は必要な初期化を行い AudioContext が利用可能な状態になると callback します。


- **readyCallback** を `readyCallback(playableAudioContext:AudioContext|null):void` の形で呼び出します
- **target** は iOS 用です
    - iOS においては、サウンド再生の制限を解除した状態の AudioContext を取得するには、ユーザが画面を一度タッチする必要があります
    - **target** には、これから MouseEvent や TouchEvent が発火する予定の(監視対象の) DOM Node を指定します
    - または既に発火している MouseEvent や TouchEvent を指定する事もできます(この場合すぐに callback します)

iOS では画面がタッチされた後に callback します。iOS 以外の環境ではすぐに callback します。

```js
WebAudio.init(function(playableAudioContext) {
    if (WebAudio.ready) {
        playDemoSound( playableAudioContext );
    }
}, document.body);
```

## WebAudio.ready

`WebAudio.ready:Boolean` は、AudioContext が利用可能な状態で true を返します。

[WebAudio.init](#webaudioinit)() 実行前は false になります。

## WebAudio.getContext

`WebAudio.getContext():AudioContext|null` は、AudioContext または null を返します。

`WebAudio.ready` が false なら null を返します。

```js
WebAudio.init(function() {
    WebAudio.getContext(); // -> playable AudioContext of null
});
```
