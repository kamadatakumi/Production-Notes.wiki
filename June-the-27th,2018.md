# 作ったゲームの直し
#### [Giri Car is Finish](https://unityroom.com/games/giri_car_f)<br>unityroomに公開しました。
## 海に落ちた時にツイートとランキングにおかしい数字が。
#### ツイートはテキストの変更とランキング機能を切って解決。
## 大文字入力時のランキング機能
#### if (SceneManager.GetSceneByName("Ranking").IsValid()) return;<br>で解決。(先生情報)<br>IsValid(イズヴァリッドゥ)でランキングシーンが動いてるか見て、returnで中断して戻ってくる。<br>これをUpdateの先頭においてランキングが起動したらUpdateの他の処理をしないようにする。
## TextMesh Pro
#### https://qiita.com/hinagawa/items/b606c6a2fd56d559a375<br><br>https://blog.naichilab.com/entry/textmeshpro
<br>日本語使用時のFont Asset Creater設定の仕方。<br>https://qiita.com/hinagawa/items/b606c6a2fd56d559a375<br>コンポーネントの設定の仕方。
