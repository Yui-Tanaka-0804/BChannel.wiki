Welcome to the BChannel wiki!

# 環境構築の手順
MySQL, PHP, composerをインストールしておく
``` bash
git clone https://github.com/Yui-Tanaka-0804/BChannel.git
cd BChannel
composer install
```

# 起動手順
コマンドプロンプトが２つ必要（コマンドの最後に`&`をつけてバックで動かしても可）
``` bash
sudo service mysql start 
php artisan queue:work
```
``` bash
php artisan serve
```