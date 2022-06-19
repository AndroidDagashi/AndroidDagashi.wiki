## 運用手順

### 1. 週はじめにその週のマイルストーンを作成
  - `[連番] [発行日YYYY-MM-DD]` 例: `93 2019-11-10`
  - これは自動化済み

### 2. 気になった記事でissueを作成
  - その週のマイルストーンに紐づけておく
  - 最低要件はリンク
  - 該当するラベルがあったらつける(新規追加も可)
  - 他に簡単な解説や意見があれば◎
  - 削除する際は close & マイルストーンとの紐付けも解除する
  - bookmarklet

```javascript
javascript:(function(o){var n=encodeURIComponent(o.document.title),t=encodeURIComponent(o.location.href);o.open("https://github.com/AndroidDagashi/AndroidDagashi/issues/new?body="+n+encodeURIComponent("  \n")+t,"_blank")})(window)
```

### 3. 週末にマイルストーンから適当にサマリを作成、マイルストーンの本文に貼る
  - ツイートでも使うから文字数注意
  - https://androiddagashi.github.io/tweetcomposer/ 使いましょう

### 4. 日曜の20時までにマイルストーンをクローズする
  - 偶数時の0分にビルドジョブが走る。クローズ済みのマイルストーンがビルド対象
  - クローズすると次週用のマイルストーンが自動で作成される

## 何かあったとき

### マイルストーンクローズし忘れた

- 思い出したタイミングでクローズしたらよいです。次の定期ビルドでデプロイされます
- [ワークフローを手動実行してもよいです](https://github.com/AndroidDagashi/androiddagashi.github.io/actions/workflows/update_api.yml)

## リリース済みのissueに間違いを見つけた

- 修正して定期ビルドを待ちましょう
- [ワークフローを手動実行してもよいです](https://github.com/AndroidDagashi/androiddagashi.github.io/actions/workflows/update_api.yml)

## ツイートテンプレート

```
一週間の #AndroidDev 開発関連ニュースをお届けする #AndroidDagashi、第{COUNT}回を公開しました！ #Androidjp {URL}
```

https://androiddagashi.github.io/tweetcomposer/
これで文字数カウントしながらサマリ作れる

## 参考
- [AndroidDagashiを支える技術](https://www.yslibrary.net/2020/06/05/tech-stack-of-androiddagashi/)