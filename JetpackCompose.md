Jetpack Composeを学ぶ。

- [公式Doc: SpanStyle](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/SpanStyle) リンク切れが多いのでエントリーポイントとしてSpanStyleのリンクを貼っておく。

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

### Thinking in Compose

- [Thinking in Compose](https://developer.android.com/jetpack/compose/mental-model)

これは背景となる考え方とかが書かれていて良いな。良く考えられてる感じするな、Jetpack Compose。Reactのパクリではあるが。

ViewModelからリンクされていた[Guide to app architecture](https://developer.android.com/jetpack/guide)をちらっと見たが本当にロクでも無いな。こういう何も分かってないただの素人が考えたヤツをベストプラクティスとか呼ぶの本当に良くない。
production qualityなappのためのrecommendationというならまずプロダクション作れと言いたい。

で戻ってThinking in Compose。recompositionはeventに応じてステートが更新された後にUIが再構成される事をrecompositionと呼ぶらしい。ふむふむ。

英語的にわかりにくい所。skip to AはAまで飛ぶ、でAは実行されて、skip AはAが飛ばされる。なかなかややこしい。

### State続き

Thinking in Composeを読み終わって概要を理解したので、Stateの続きを眺める。

[[LiveData]]が例で使われているのでこちらも軽く読む。だいたい理解したので続きを見る。

```kotlin
@Composable
fun HelloScreen(helloViewModel: HelloViewModel = viewModel()) {
    // by default, viewModel() follows the Lifecycle as the Activity or Fragment
    // that calls HelloScreen(). This lifecycle can be modified by callers of HelloScreen.

    // name is the current value of [helloViewModel.name]
    // with an initial value of ""
    val name: String by helloViewModel.name.observeAsState("")
    HelloContent(name = name, onNameChange = { helloViewModel.onNameChange(it) })
}
```

`viewModel()`は[[LiveData]]の方で見た`viewModels()`と同じようなもんだろう。

で、nameはObservableとして作っていて、onNameChangeで更新するんだな。
なんかこの辺はMVVMの迂遠さと同じものがあるね。

overveAsStateってStateと単なるOvservableって別物なのかね。何が違うのかしら？[Stateのドキュメント](https://developer.android.com/reference/kotlin/androidx/compose/runtime/State)を読んでも良く分からんが、まぁComposeが使うためのクラスなんだろう。interfaceと言っているので、実装は特に無くてフックするための場所として使われるのかね。

その後この辺の解説があるがいまいちだな。syntax sugarって単なるdelegateやん。

そのまま読み進めて、ExpandingCardの所でMutableStateの解説があるな。Observableだ、と言い切ってるが、subscribeする口が無いように見えるんだが…
こういうのはちゃんとコード読まないと良く分からないよなぁ。

そのまま`Use other types of state in Jetpack Compose`という所を読むと、ObservableからStateへのadapterの書き方はbuiltinの実装を見てくれ、とか書いてあるがリンクが無い。
読まないといけないって分かってるならリンク貼れよなぁ…

とりあえずLiveDataのadapterでも見てみるか？`observeAsState`で検索すると、これか？

[https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime-livedata/src/main/java/androidx/compose/runtime/livedata/LiveDataAdapter.kt;l=41?q=%20observeAsState](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime-livedata/src/main/java/androidx/compose/runtime/livedata/LiveDataAdapter.kt;l=41?q=%20observeAsState)

ようするに、`mutableStateOf`で作ったオブジェクトをrememberした物をフィールドに持っておいて、
setterを呼び出せば良いのか。
やはりこれにsetするとなにかリスナが実行されるのだろうな。

mutableStateOfの実装にたどり着くのは結構苦労したがこれか？

[https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/commonMain/kotlin/androidx/compose/runtime/SnapshotState.kt;l=63?q=fun%20%3CT%20:%20Any%3F%3E%20mutableStateOf](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/commonMain/kotlin/androidx/compose/runtime/SnapshotState.kt;l=63?q=fun%20%3CT%20:%20Any%3F%3E%20mutableStateOf)

やっぱりローカルにコード持つ方が良さそうだなぁ。
で、createSnapshotMutableStateを見ると以下。

[https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/commonMain/kotlin/androidx/compose/runtime/SnapshotState.kt;l=119?q=createSnapshotMutableState](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/runtime/src/commonMain/kotlin/androidx/compose/runtime/SnapshotState.kt;l=119?q=createSnapshotMutableState)

ちょっとちゃんと追い切るのは大変だが、`SnapshotMutableStateImpl`が作られるのかな。
setterを見ると別段onChange的なのを呼んでないが、どうやって知るんだろう？
なんか変更の履歴を持つようなクラスっぽいが。`SnapshotMutableState`の方はどうなっているのかしら？interfaceだった。
StateObjectの方かしら？こちらもinterfaceだった。

ちょっと深入りしすぎているので一旦撤退しておこう。
setterを呼んだら何が起こるのかは良く分からないが、
とりあえず呼ぶものだ、という事だけ分かれば実装は出来る。
そしてたぶんrecomposeのための賢い差分検出みたいなのが裏で動くのだろう。

### サンプルを眺める

Jetchatを試してみたが、スクロール遅っ！駄目じゃん。

JetNewsも試してみたがスクロールガタガタ。うーん、さすがにこれは使い物にならないのでは？

### 高階関数

Markdownのrendererをどうカスタマイザブルに作るか、と考えていて、Composableの高階関数の扱いってどんなだろう？とググっていて以下を見つける。

[SO: How should a composable higher order function be referenced with Jetpack Compose?](https://stackoverflow.com/questions/62362663/how-should-a-composable-higher-order-function-be-referenced-with-jetpack-compose)

関数を渡すのは動いて無くてlambdaでラップすれば良い、との事で、それ自体は直してほしい制約だがおいといて、
アノテーションをつけたパラメータを取るのはOKっぽいな。

このパラメータをdataオブジェクトに入れるのは平気なのかしら？上のバグのメカニズムがわからないので何ができて何ができないのか良くわからないな。まぁ最悪ずらずらとパラメータで全部渡せば良い訳だが。

余談だが、higher order functionとjetpack composeでググってて見つかった以下の公式ドキュメント、
[Kotlin for Jetpack Compose#Higher-order functions and lambda expressions](https://developer.android.com/jetpack/compose/kotlin#higher-order)

onclickがラムダで渡せるから高階関数です、っていや、知りたいのはそこじゃないだろ…と思ってしまった。実際バグってる訳だが。

### MarkdownComposerを作ってみる

- [https://github.com/karino2/MDTouch](https://github.com/karino2/MDTouch)

[Rendering Markdown with Jetpack Compose](https://www.hellsoft.se/rendering-markdown-with-jetpack-compose/)とだいたい同じようなものだが、jetbrainのヤツで、もうちょっと汎用的に使えるような物を作ってみようと思う。
といっても最初から汎用的にするつもりは無いけど。

- [Rendering Markdown with Jetpack Compose](https://www.hellsoft.se/rendering-markdown-with-jetpack-compose/)
  - [GitHubの実装の部分](https://github.com/ErikHellman/MarkdownComposer/blob/master/app/src/main/java/se/hellsoft/markdowncomposer/MarkdownComposer.kt)
- [JetBrains/markdown](https://github.com/JetBrains/markdown)
- [CommonMark spec](https://spec.commonmark.org/0.29/)

### Testing

[https://developer.android.com/jetpack/compose/testing](https://developer.android.com/jetpack/compose/testing)

動画だけ見た。Unit Testじゃないが、通常のロボット系ツール使うものに比べるとrobustでまぁまぁの落とし所かもしれない。