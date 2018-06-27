# 作ったゲームの直し
#### [Giri Car is Finish](https://unityroom.com/games/giri_car_f)<br>unityroomに公開しました。
## 海に落ちた時にツイートとランキングにおかしい数字が。
#### ツイートはテキストの変更とランキング機能を切って解決。
## 大文字入力時のランキング機能
#### `if (SceneManager.GetSceneByName("Ranking").IsValid()) return;`<br>で解決。(先生情報)<br>`IsValid(イズヴァリッドゥ)`でランキングシーンが動いてるか見て、`return`で中断して戻ってくる。<br>これを`Update`の先頭においてランキングが起動したら`Update`の他の処理をしないようにする。
## `TextMesh Pro`
#### [TextMesh Pro](https://assetstore.unity.com/packages/essentials/beta-projects/textmesh-pro-84126)の実装。<br><br>[【Unity、TextMeshPro】簡単な使い方＋日本語フォントアセットを作るときの設定値メモ](https://blog.naichilab.com/entry/textmeshpro)<br>日本語使用時の`Font Asset Creater`設定の仕方。<br>[TextMeshProの使い方](https://qiita.com/hinagawa/items/b606c6a2fd56d559a375)<br>コンポーネントの設定の仕方。<br>[【Unity】TextMeshProのMaterial Presetを増やす方法](http://tsubakit1.hateblo.jp/entry/2017/09/19/233349)<br>`Material Preset`を増やす。<br>[謎の歩行生物（仮）【PART53】～スクリプトでTextMeshProのテキスト内容を変更～](http://kurinuki.com/making/game_smartphone_part53)<br>スクリプトからのテキスト変更の仕方。<br><br>[よく飛ばない鳥](https://marusexijaxs.web.fc2.com/)<br>新しいフォント。<br><br>`TextMesh Pro`は先に入れないと全部変えることになり面倒。
# 参考サイト
## [英辞郎 on the WEB](https://eow.alc.co.jp/search?q=valid)
#### 読み方。
# イベント情報
#### [[秋葉原] ゲームデザイン講習会２「ゲームを更に面白くする2つの黄金律」](https://weeyble-game.connpass.com/event/91841/)