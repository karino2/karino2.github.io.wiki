[[Android]]のArchitecture ComponentはViewModelとViewMoldeProviderというクラスを提供している。

- [ViewModel Overview](https://developer.android.com/topic/libraries/architecture/viewmodel)

このクラスが何をするか、というと、後述のコード読みの感じでは、以下。

- Activityのrecrate時にも生き続けるが終了時には後始末されるデータを提供
- Activityからシングルトン的に同じViewModelを取得出来る(Fragmentとかから取得するケースで、CompontentActivityの実装がそのまま使われるので自分でなにか実装しなくても通信が出来る）

わかってない事。メンバ変数はActivityが裏に行った時に保存されるのか？
リンクされてる以下のブログ [ViewModels: Persistence, onSaveInstanceState(), Restoring UI State and Loaders](https://medium.com/androiddevelopers/viewmodels-persistence-onsaveinstancestate-restoring-ui-state-and-loaders-fc7cc4a6c090) を読むと、されないらしい。

中途半端だな。[Saved State module](https://developer.android.com/topic/libraries/architecture/viewmodel-savedstate)というのを使うらしい。微妙…

公式ドキュメントからこういう重要な情報がブログにリンクが貼られていて、それがすでに古くなっているってダメじゃないかね。
ブログじゃなくて公式ドキュメントに書いてよ。

### コード読み

ViewModelとViewModelProviderのソースコードはこの辺。
[https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/main/java/androidx/lifecycle/ViewModel.java](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel/src/main/java/androidx/lifecycle/ViewModel.java)

ComponentActivityで使う、`val viewModel: MyViewModel by viewModels()`というコードのviewModelsは以下か。
[https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity-ktx/src/main/java/androidx/activity/ActivityViewModelLazy.kt;l=40?q=viewModels&ss=androidx%2Fplatform%2Fframeworks%2Fsupport](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity-ktx/src/main/java/androidx/activity/ActivityViewModelLazy.kt;l=40?q=viewModels&ss=androidx%2Fplatform%2Fframeworks%2Fsupport)

defaultViewModelProviderFactoryというのが呼ばれているが、これは以下のファイルか。[https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity/src/main/java/androidx/activity/ComponentActivity.java;l=505?q=defaultViewModelProviderFactory&ss=androidx%2Fplatform%2Fframeworks%2Fsupport](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:activity/activity/src/main/java/androidx/activity/ComponentActivity.java;l=505?q=defaultViewModelProviderFactory&ss=androidx%2Fplatform%2Fframeworks%2Fsupport)

`SavedStateViewModelFactory`というのが正体らしい。以下か。[https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-savedstate/src/main/java/androidx/lifecycle/SavedStateViewModelFactory.java;l=47?q=SavedStateViewModelFactory&ss=androidx%2Fplatform%2Fframeworks%2Fsupport](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:lifecycle/lifecycle-viewmodel-savedstate/src/main/java/androidx/lifecycle/SavedStateViewModelFactory.java;l=47?q=SavedStateViewModelFactory&ss=androidx%2Fplatform%2Fframeworks%2Fsupport)

ここでsetTagとかを使っているんだな。これでViewModelクラスが何をしているかがなんとなくわかった。
ようするに、Activityからシングルトン的に取得出来るようになっているんだな。