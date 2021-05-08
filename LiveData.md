- [LiveData Overview](https://developer.android.com/topic/libraries/architecture/livedata)

登場時に軽くドキュメントを眺めた時は、Bundleに自分で詰める方が良いな、と思って使ってなかったのだが、
[[JetpackCompose]]くらいMVVM色が強くなってくると使ってもいいかな、という気分になってくるので軽く調べる事に。

LiveData自身のfinalizeはどうやって呼ばれるのか？と見ていると、作成の所でactivity-ktxのviewModelsを呼べ、と書いてあるな。

```kotlin
    // Use the 'by viewModels()' Kotlin property delegate
    // from the activity-ktx artifact
    private val model: NameViewModel by viewModels()
```

でもこれでどうやって自分のNameViewModelを作らせる事が出来るんだろう？
`viewModels<NameViewModel>`的な推論が働くんだっけか？

[Delegated properties﻿#Standard delegates﻿](https://kotlinlang.org/docs/delegated-properties.html#standard-delegates)を見ると、
lazyはそもそも

```
fun <T> lazy(...)
```

という定義になっているな。で、

```kotlin
val editText by lazy { findViewById<EditText>(R.id.hogehoge) } 
```

のように書けるのだから、当然NameViewModelは渡されるのか。

viewModelsのコードを読みたいが、リンクが貼ってないのが本当に駄目だよなぁ、この辺のドキュメント。
Code Searchで見るとこれか？

- [https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity-ktx/src/main/java/androidx/activity/ActivityViewModelLazy.kt;l=40?q=fun%20viewModels](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity-ktx/src/main/java/androidx/activity/ActivityViewModelLazy.kt;l=40?q=fun%20viewModels)
- [https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-ktx/src/main/java/androidx/lifecycle/ViewModelProvider.kt;l=41?q=ViewModelLazy&start=51](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-ktx/src/main/java/androidx/lifecycle/ViewModelProvider.kt;l=41?q=ViewModelLazy&start=51)

そもそも普通にgithubにオープンソースのライブラリとして置かない所が駄目だよなぁ。

で、この中ではViewModelProviderにactivityが渡されていて、クラスも渡されている。
この先も見ないとちゃんとした事は分からんが、まぁだいたい想像はつくからこの辺でいいか。

それにしてもやはりセンスが感じられないよなぁ、この辺。複雑な物を下手に隠して「あなたたちは気にしなくていいですよ」という態度、アプリ開発やった事無い素人っぽさを感じる。