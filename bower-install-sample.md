Welcome to the angularRailsSinglePageSample wiki!

参考資料
=======


bower install
-------------

* npm の場合
```
$ npm install bower
```

* gem の場合
```
gem 'bower-rails', '~> 0.9.1'
gem 'jquery-rails'
```

bower コマンド確認
-----------------

```
$ rake -T bower
```

bower file 作成
---------------

```
# Bowerfile
asset 'angular'
asset 'bootstrap-sass-official'
```

bower install
-------------

```
$ rake bower:install
```

bowerへのパス追加
----------------

```
# config/application.rb
config.assets.paths << Rails.root.join("vendor","assets","bower_components")
config.assets.paths << Rails.root.join("vendor","assets","bower_components","bootstrap-sass-official","assets","fonts")
config.assets.precompile << %r(.*.(?:eot|svg|ttf|woff)$)
```

```
# app/assets/stylesheets/application.css.scss
@import "bootstrap-sass-official/assets/stylesheets/bootstrap-sprockets";
@import "bootstrap-sass-official/assets/stylesheets/bootstrap";
```

