Welcome to the D_2105 wiki!

# HABIFY について
〜オンリーワンな Happy Birthday to You をお届けします〜

"HAppy BIrthday For Your ..." 略してHABIFY.
"..."には, アナタが誕生日を祝いたい相手を当てはめてみてください.

* コロナ禍で弱まってしまった友人や家族とのつながりを再び深めたい
* 年に一度の誕生日に新しい祝い方を提案したい
* 日本全国誰に対しても同じバースデーソングはつまらない!
このような思いのもと, 誕生日を祝いたい相手に合わせたオンリーワンな "Happy Birthday to You" を作成します.
入力されたTwitterアカウントの投稿を元に, 独自のアルゴリズムにより趣味趣向や性格などに合った編曲を行います.

# 使用方法
注意: 贈る相手のTwitterアカウントが鍵垢でない(「ツイートを非公開にする」設定をしていない)必要があります.

1. http://habify.herokuapp.com にアクセスする
2. 自分のメールアドレスと相手のTwitterのIDを入力して「作る」ボタンを押す
3. 完成すると届くメールのURLを開く
4. 再生・ダウンロード・Twitterでのシェアなどお好みで相手にお祝いを伝える

# ローカルで動かす時
Dockerがあれば実行はできますが, 結構大変です.
MongoDB Cloud, IBM Watson API, gooラボ, Twitter などのAPIキーを発行して環境変数に設定する必要があるので, オススメしません.
試したい場合は, 下のテンプレートにしたがって各種APIキーなどを記載した.envファイルを作って/docker/に配置してください.
```
WL_key=
WL_url=
WN_key=
WN_url=
G_id=
T_key=
T_keys=
T_token=
T_tokens=
APP_SECRET_KEY=
DB_user=
DB_pass=
DB_name=
from_address=
password=
email_server=
email_port=
```