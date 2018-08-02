gitブランチ作成とプルリクエスト
ブランチの作成とブランチの切り替え(-b)
---以下コマンド---
git checkout -b add_ssh_key_20180801

・作成した秘密鍵を追記する
cd md-dev/default/sshproxy
vi sshproxy-config-ssh-keys.yml
git add .

変更をコミット
git commit -m "add-ssh-key"

=====初回のみ======
git config --global user.email "mitsuaki0717@gmail.com"
git config --global user.name "mitsuaki0717"
===================

git commit -m "add-ssh-key"

変更をプッシュ
git push origin add_ssh_key_20180801

プルリクエストを承認してもらう