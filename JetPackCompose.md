Jetpack Composeを学ぶ。WikiNameはJetPackとしてしまったが、Jetpackが正解か。

### 公式チュートリアル

- [公式tutorial](https://developer.android.com/jetpack/compose/tutorial)

なんとなく眺める。

## Foundation

### State

次にState周辺を見てみる。

- [State and Jetpack Compose](https://developer.android.com/jetpack/compose/state)

冒頭の動画は英語の発音が英系で聞き取りが難しいが、その後の文章の解説と同じ内容なので動画見た後に解説をさらさら見れば良い。

MutableStateとdata bindするものらしい。
recompositionというのがどういうものかをもうちょっと理解したいな。

これはFoundationというカテゴリの下のドキュメントらしい。

state hoistあたりまで読んで、Thinking in Composeの方を読む事にする。

[[LiveData]]が例で使われているのでこちらも軽く読む。

### Thinking in Compose

- [Thinking in Compose](https://developer.android.com/jetpack/compose/mental-model)

これは背景となる考え方とかが書かれていて良いな。良く考えられてる感じするな、Jetpack Compose。Reactのパクリではあるが。

ViewModelからリンクされていた[Guide to app architecture](https://developer.android.com/jetpack/guide)をちらっと見たが本当にロクでも無いな。こういう何も分かってないただの素人が考えたヤツをベストプラクティスとか呼ぶの本当に良くない。
production qualityなappのためのrecommendationというならまずプロダクション作れと言いたい。

で戻ってThinking in Compose。recompositionはeventに応じてステートが更新された後にUIが再構成される事をrecompositionと呼ぶらしい。ふむふむ。

英語的にわかりにくい所。skip to AはAまで飛ぶ、でAは実行されて、skip AはAが飛ばされる。なかなかややこしい。