# stg

## 開発時
1. fork
2. git checkout develop
3. developブランチで開発→push
4. DreamHackers/forex-future-forecast developブランチに対してpullreq
5. 他デベロッパーがマージさせる

## リリース時
1. developブランチをmasterにpullreqする
2. masterへのpullreqをマージする
3. 最新になったmasterブランチは、herokuがauto deployする
4. herokuのauto deployが完了したら該当のサイトを開き、変更点をチェックし問題ないか確認する
5. tagを付ける `vX.X.X` 内容にmilestoneのclose分のリンクを貼り付ける

# prod
TODO