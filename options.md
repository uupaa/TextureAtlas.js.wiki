このエントリでは new [TextureAtlas](./TextureAtlas)(options) に与える options について説明します。

options に指定可能な項目は以下のとおりです。

| keyword                          |                     |
|----------------------------------|---------------------|
| options.useCache:Boolean = false | キャッシュを使用します |

## options.useCache

options.useCache に true を指定するとキャッシュが有効になり、以下のメソッドとプロパティの動作が変わります。

1. TextureAtlas#add() を行った後は TextureAtlas#dirty の値が true になります

2. TextureAtlas#dirty が true の状態で、TextureAtlas#updateCache() を実行するとキャッシュの作成または更新を行います
    - キャッシュの作成/更新は非同期に行います
    - 作成/更新終了後は TextureAtlas#dirty の値が false になります

3. TextureAtlas#updateCache() 実行後に TextureAtlas#draw() を実行すると、可能であればキャッシュを使って描画を行います

### options.useCache = true

以下は、扱える最大サイズ(1024 x 1024)のテクスチャの使用を強制した状態(TextureAtlas.MIN_BLOCK_SIZE = 32)で、
キャッシュを使った場合と使わなかった場合の結果を比較した画像です。

![](http://gyazo.com/ed08f59be551257d9bdcb0ee8390121b.png)

- options.useCache = true (上の画面)
    - TextureAtlas#updateCache() に 103ms を使っています
    - fps は 60.1 で、描画コストは 1.6ms です。この数値はキャッシュ作成後の値です

- options.useCache = false (下の画面)
    - TextureAtlas#updateCache() は使っていません
    - fps は 60.1 で、描画コストは 5.4ms です

| options.useCache | TextureAtlas#updateCache() による<br />キャッシュ作成コスト | 1フレームあたりの<br />描画コスト        |
|------------------|--------------------|------------------|
| true             | 103ms              | 1.6ms            |
| false            |   0ms              | 5.4ms            |