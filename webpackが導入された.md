### webpackが導入された

* yum をインストール
AWS + Ubuntuで環境構築しているため

```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update && sudo apt install yarn
```

でインストールしました。

* webpackをインストール 
`rails webpacker:install`

Rails6 からwebpackが導入されたためBootstrap4の導入方法が変更になりました。
[webpack 公式](https://webpack.js.org)





