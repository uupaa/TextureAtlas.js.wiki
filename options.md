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


以下の図は、TextureAtlas.MIN_BLOCK_SIZE = 32; を指定した状態で、options.useCache = true を指定した場合(上の図)と options.useCache = false を指定した場合(下の図) のそれぞれの実行結果です。

![](http://gyazo.com/ed08f59be551257d9bdcb0ee8390121b.png)

options.useCache = true を指定すると、TextureAtlas#updateCache() に 103ms を使っていますが、その後は1フレームの描画速度が 1.6ms になっています。

options.useCache = false の場合は、キャッシュ作成のコストを支払う必要はありませんが、1フレームの描画速度が 5.4ms となっており、ややコスト高です。

まとめるとこうなります。

| options.useCache | TextureAtlas#updateCache() による<br />キャッシュ作成コスト | 1フレームあたりの<br />描画コスト        |
|------------------|--------------------|------------------|
| true             | 103ms              | 1.6ms            |
| false            |   0ms              | 5.4ms            |