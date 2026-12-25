# rmagick_tidy

[![CI](https://github.com/jksy/rmagick_tidy/actions/workflows/ci.yml/badge.svg)](https://github.com/jksy/rmagick_tidy/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/jksy/rmagick_tidy/branch/main/graph/badge.svg)](https://codecov.io/gh/jksy/rmagick_tidy)

`rmagick_tidy` は RMagick (`Magick::Image`) のメモリ管理を**スコープベース**で自動化する Ruby gem です。

RMagick が確保するメモリの実体は ImageMagick の C レイヤー側にあります。Ruby の GC は Ruby が確保したメモリしか把握しないため、ImageMagick 側の使用量を過小評価し、GC が適時に発火しません。Ruby ラッパが回収されるタイミングで C 側のメモリも最終的には解放されますが、それまではプロセスの RSS が膨らみ続けます。これを避けるため、`ensure + destroy!` を各所に手書きして即時解放しているプロジェクトが多いのが現状です。本 gem はその定型処理を 1 ブロックに集約します。

English: [README.md](README.md)

## インストール

```ruby
# Gemfile
gem "rmagick_tidy"
```

```ruby
require "rmagick_tidy"
```

`require` した時点で `Magick::Image` / `Magick::ImageList` のフックがインストールされます。

## 基本的な使い方

```ruby
RmagickTidy.scope do
  img = Magick::Image.read("input.jpg").first
  resized = img.resize(800, 600)
  resized.write("output.jpg")
end
# ブロックを抜けたタイミングで img, resized が destroy! 済み
```

### ブロックの戻り値は解放されない（keep）

呼び出し元に画像を返したい場合は、その画像をブロックの戻り値にします。

```ruby
result = RmagickTidy.scope do
  img = Magick::Image.read("input.jpg").first
  img.resize(800, 600)   # ← この戻り値だけは keep
end
# result は生きている。元の img は destroy! 済み

result.write("out.jpg")
result.destroy!
```

戻り値は `Magick::Image` 単体だけでなく、`Array<Image>`、`Hash` の値、`Magick::ImageList` 内の要素も再帰的に keep されます。

### ネスト

```ruby
RmagickTidy.scope do        # 外側
  outer = Magick::Image.read("a.jpg").first
  RmagickTidy.scope do      # 内側
    inner = outer.resize(100, 100)
    # inner はここで destroy!
  end
  # outer はまだ生きている
end
```

内側のスコープから返した画像は外側のスコープに引き継がれる。そのため、ヘルパーメソッドが自分のスコープを持って結果を返しても、呼び出し側のスコープで解放される:

```ruby
def thumbnail(path)
  RmagickTidy.scope { Magick::Image.read(path).first.resize(100, 100) }
end

RmagickTidy.scope do
  thumb = thumbnail("a.jpg")   # 元画像はヘルパーの中で destroy!
  thumb.write("thumb.jpg")
end
# thumb はここで destroy!
```

すべてのスコープから返した画像は、スコープが 1 つのときと同じく呼び出し元に残る。

### 長く保持する画像は `detach` する

作ったスコープより長く画像を保持したい場合（定数やインスタンス変数にキャッシュするなど）は、`RmagickTidy.detach` に渡す。`detach` した画像は、どのスコープでも破棄も外側への引き継ぎもされず、GC（または自分で呼ぶ `destroy!`）で解放される。`detach` は引数をそのまま返し、keep と同じく `Array`・`Hash`・`Magick::ImageList` の中まで見る。

```ruby
RmagickTidy.scope do
  watermark = RmagickTidy.detach(RmagickTidy.scope { Magick::Image.read("wm.png").first })
  # watermark はこのスコープを抜けても残る
end
```

現在のスコープで直接作った画像にも効き、スコープの外で呼んでも害はない。

### 例外時も解放される

```ruby
RmagickTidy.scope do
  img = Magick::Image.read("x.jpg").first
  raise "boom"
end
# img は destroy! されてから例外が再送出される
```

### bang メソッドは二重登録されない

`resize!` などの bang メソッドは `self` を返すため、`equal?` で判定して再登録しません。

## Rails で使う

`require "rmagick_tidy"` を済ませると Railtie が `ActionController::Base` に `within_rmagick_tidy_scope` を mixin します。

```ruby
class ImagesController < ApplicationController
  around_action :within_rmagick_tidy_scope

  def show
    img = Magick::Image.read(@source).first
    @blob = img.resize(800, 600).to_blob { |info| info.format = "JPEG" }
    send_data @blob, type: "image/jpeg"
  end
end
```

`to_blob` は `String` を返すのでスコープの解放対象になりません。Image オブジェクトのみがクリーンアップされます。

アクション中に作った画像は、内側のスコープから返したものも含めて、リクエストの終わりにすべて解放されます。リクエストをまたいで画像をキャッシュする場合は `detach` してください:

```ruby
class ImagesController < ApplicationController
  around_action :within_rmagick_tidy_scope

  def show
    @@watermark ||= RmagickTidy.detach(Magick::Image.read("wm.png").first)
    img = Magick::Image.read(@source).first
    send_data img.composite(@@watermark, Magick::SouthEastGravity, Magick::OverCompositeOp).to_blob
  end
end
```

`detach` しないと、キャッシュした画像は 1 回目のリクエストの終わりに破棄され、次のリクエストで使うと `Magick::DestroyedImageError` になります。

## Rails 以外・ジョブで使う

gem 自体が組み込むのは Rails のコントローラだけです。それ以外の場所では、処理の単位を自分で `RmagickTidy.scope` で包んでください。数行で書けます。アプリ側に置いておけば、各ライブラリのバージョンアップにも自分のペースで合わせられます。

### Rack ミドルウェア（Sinatra / Hanami / 素の Rack など）

```ruby
class RmagickTidyMiddleware
  def initialize(app)
    @app = app
  end

  def call(env)
    RmagickTidy.scope { @app.call(env) }
  end
end

use RmagickTidyMiddleware
```

スコープはアプリから戻った時点で終わります。サーバがボディを送るより前です。`String` の `Array` や Rails・Sinatra の通常のレスポンスのように、中身ができあがっているボディなら問題ありません。streaming body や `Enumerator` のように送信中に画像を作ったり使ったりする場合は、その画像処理をボディの中に書き、ボディの中で `RmagickTidy.scope` を張ってください。アプリ側で作ってボディが後から使う画像は、その時点で解放済みです。

### ActiveJob

```ruby
class ApplicationJob < ActiveJob::Base
  around_perform do |_job, block|
    RmagickTidy.scope do
      block.call
      nil
    end
  end
end
```

`nil` を返すのは、`perform` の戻り値を keep しないためです。`perform` の最後が `img.write(path)` だと戻り値は `img` 自身になり、そのままだと GC まで残ってしまいます。

### Sidekiq

```ruby
class RmagickTidySidekiqMiddleware
  def call(_job, _payload, _queue)
    RmagickTidy.scope do
      yield
      nil
    end
  end
end

Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    chain.add RmagickTidySidekiqMiddleware
  end
end
```

Sidekiq 上で動かす ActiveJob のジョブでは、上の `around_perform` とこのミドルウェアのどちらか一方で足ります。両方入れてもスコープが入れ子になるだけです。

## strict モード

開発・テスト環境で「スコープ外で作られた Image」を検知したいときに使います。

```ruby
RmagickTidy.configure do |c|
  c.strict_mode = :warn   # or :raise / :off (default)
end
```

- `:off` — 何もしない（本番デフォルト）
- `:warn` — `warn` で標準エラー出力に通知（`logger` 設定時はそちらへ出力）
- `:raise` — `RmagickTidy::OutOfScopeError` を発生

`:warn` の出力先を標準エラー出力以外にしたい場合は、`warn(message)` に応答するオブジェクト（例: `Rails.logger`）を `logger` に設定します。`logger` が `nil`（デフォルト）のときは従来通り `Kernel#warn` にフォールバックします。Railtie は自動では設定しないため、Rails アプリでは initializer で明示的に指定してください。

```ruby
RmagickTidy.configure do |c|
  c.strict_mode = :warn
  c.logger = Rails.logger
end
```

> **Configuration はスレッドセーフではありません。** `strict_mode`・`logger`（および将来追加されるオプション）は **起動時に 1 回だけ**設定してください（例: Rails の initializer）。ワーカースレッドが `Magick::Image` を使い始めたあとに別スレッドから書き換える挙動は未定義です。

## メモリ使用量のベンチマーク

[`benchmark/memory.rb`](benchmark/memory.rb) は、生成した画像の read / resize をループで繰り返し、`RmagickTidy.scope` なし・ありの 2 パターンでプロセスの RSS を記録します。

```bash
bundle exec ruby benchmark/memory.rb
ITERATIONS=100 SIZE=4000 bundle exec ruby benchmark/memory.rb
```

デフォルト設定（50 回、3000x3000 の画像。Linux 上の Ruby 3.4 / RMagick 7.2 / ImageMagick 7.1 Q16-HDRI）では、scope なしで RSS が約 340 MB まで増え、scope ありでは約 57 MB で安定しました。具体的な数値は環境や ImageMagick のビルドによって変わります。

## 仕組み

- `Magick::Image` / `Magick::ImageList` に対し、`Module#prepend` で全ての public instance method（および `new`, `read`, `from_blob`, ...のクラスメソッド）をラップ
- **戻り値の型をチェック**して `Magick::Image` であれば現在のスコープに登録（ホワイトリストを持たないので RMagick のバージョン差異を吸収）
- 戻り値が `self` と `equal?` なら bang メソッドとみなして登録しない。同様に、Image を登録するのは初めて見たときだけ（`ObjectSpace::WeakMap` で同一性を記録）。`ImageList#[]`・`#first`・`#pop`・`#delete` が返す要素や、浅いコピーである `ImageList#dup` の中身は再登録しないので、スコープ外で作ったリストを操作しても元の画像は破棄されない
- `dup` / `clone` もラップする。`Magick::Image#dup` / `#clone` は新しい画像を確保するので、他のメソッドと同様に登録される
- スコープスタックは `Thread.current` 配下なのでマルチスレッド環境でも安全
- 二重 `destroy!` は `destroyed?` 判定 + rescue で防止

## 対応バージョン

- Ruby 3.3 以上
- RMagick 5.x 〜 7.x（CI では 6.x / 7.x でテスト）

## ライセンス

MIT
