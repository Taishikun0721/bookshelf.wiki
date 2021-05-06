まずHanamiのgemをインストールします。

```
gem install hanami
```

そのあとは、プロジェクトを作成します。

```
hanami new bookshelf --database=postgresql
```

これで新規プロジェクトができます。（Railsとほぼ一緒）

とりあえず`bundle install`して `bundle exec hanami server`したデフォルトポートの `localhost:2300`にアクセスするとトップページが出る！