## 文字コード
1.9系以降からは文字列(String)自体にエンコード情報を持つことになったため、他の文字コード同士での文字列連結を行うと例外が発生するようになっている。  
その問題を回避するため、マジックコメントと呼ばれるコメントを先頭に記述することがほぼ必須といえる。  
ちなみに、2.0以降ではデフォルトでUTF-8として認識されるようになっている。

### マジックコメント
記述の形式は以下のいずれかを使用可能

```ruby
# coding: utf-8
# encoding: utf-8
# -*- coding: utf-8 -*-
# vim:set fileencoding=utf-8:
```

## コーディングスタイル
- [shugo.net](http://shugo.net/ruby-codeconv/codeconv.html)
- [RubyCodingStyle](http://www.loveruby.net/w/RubyCodingStyle.html)
- [github](https://github.com/styleguide/ruby)

## クラス/モジュール定義
クラス/モジュール名はキャメルケースで

```ruby
class Test1
  #ここに処理を記述
end

module ModuleTest
end
```

## メソッド定義
メソッド名はスネークケースで

```ruby
class Test1
  def test2
    #ここに処理を記述
  end

  def sub_test
  end
end
```

### 真偽値を表すメソッド名
多言語でis_null等isで表現されるような真偽値を表すメソッド名はrubyでは末尾に?をつけたメソッド名にする

```
def happy?
  true
end
```

## 変数名
スネークケースで

```ruby
sample_variable = 'sample'
```

## ライブラリ読込

```ruby
require 'rubygems'
```

## コメント
コメントの記述は#を使用するのと=begin,=endでくくる2通りがあります

```ruby
puts "表示される"
#puts "表示されない"
=begin
ここにコメントを記述
=end
```