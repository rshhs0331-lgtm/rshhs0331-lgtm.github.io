# rshhs0331-lgtm.github.io

Pic Saver（Android / `com.local.igpic.ads`）の公開用ページを置くリポジトリ。

## app-ads.txt

AdMob の広告枠を販売する権限を持つのが正規のパブリッシャーであることを証明するファイル。
IAB Tech Lab の app-ads.txt 仕様により、**ドメインのルート直下**に置く必要がある。

- 公開URL: https://rshhs0331-lgtm.github.io/app-ads.txt
- Play Console のストア掲載情報「開発者ウェブサイト」に
  `https://rshhs0331-lgtm.github.io/` を登録することで、AdMob がこの場所をクロールする

**このリポジトリ名を変更しないこと。** `<ユーザー名>.github.io` という名前のときだけ
GitHub Pages がドメインのルートとして配信するため、名前を変えると `app-ads.txt` が
サブディレクトリに落ちて認識されなくなる。
