# stg

## 開発時
1. fork
2. git checkout develop
3. developブランチで開発→push
4. DreamHackers/forex-future-forecast developブランチに対してpullreq
5. 他デベロッパーがマージさせる

## リリース時
slackに以下のコメントを貼り付けて下さい -> @general でOK

ex.)以下はv0.1.0の時に貼り付けたもの

====お知らせ====
```
0.1.0リリース
2015/11/26 23:00〜予定
内容：READMEのパスバグ修正、Basic認証のIDパスの強化、バックアップファイルの削除→容量節約
チケット：https://github.com/DreamHackers/forex-future-forecast/issues?q=milestone%3Av0.1.0リリース+is%3Aclosed
```
=======0========

1. developブランチをmasterにpullreqする
2. masterへのpullreqをマージする
3. 最新になったmasterブランチは、herokuがauto deployする
4. herokuのauto deployが完了したら該当のサイトを開き、変更点をチェックし問題ないか確認する
5. tagを付ける `vX.X.X` 内容にmilestoneのclose分のリンクを貼り付ける

**※当然masterをdevelopにマージするという手順は存在しないので注意**  

### エラー時
https://github.com/DreamHackers/forex-future-forecast/issues/46

# prod
TODO