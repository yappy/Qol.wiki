Lua　とのやり取りについては C++ アプリケーションの裁量に任せていますが、サンプルでの動作を例に説明します。

## C++ -> Lua へエクスポートされている関数
ドキュメントを参照してください。yappy::lua::export に Lua 関数仕様を(無理やり)書いてあります。

[[ドキュメントのビルド方法]]

公式サイト(更新頻度に難あり)
http://yappy.github.io/Qol/doc/html/index.html

## ファイルのロードとチャンクの実行
C++ Lua クラスの初期化後、"test.lua" をロードします。
コンパイルが成功すれば、そのコンパイル単位(ファイル全体)が1つの関数(チャンク)となるので、それをそのまま実行します。
「地の文」のような感じです。

```Lua
-- 他のファイルのロードは多分この時点で行うことになるでしょう。
sys.include("../sampledata/sub.lua");

-- チャンクも関数なので、ローカル変数が定義できます。
-- このファイル内からのみ見えるので、グローバル変数ではなくなるべくこれを使うとよいでしょう。
local frame = 0;

-- 同様に、このファイルからのみ使う関数は local にするとよいでしょう。
-- 正確にはローカル変数に関数を代入します。
-- local my_local_func; my_local_func = function() ... end と等価です。
local function my_local_func()
  ...
end

-- C++ から呼ばれる関数はグローバル変数に設定します。
function load()
  ...
end

-- 関数を他のファイルに公開する場合はテーブルにまとめて、テーブルをグローバル変数として公開するとよいと思います。
mylib = {};
-- mylib.myfunc = function() ... end と同じ
function mylib.myfunc()
  ...
end
```

## リソースロードフェイズ
C++ 側でリソースマネージャのロックを解き、リソースの登録ができる状態で `load()` 関数が呼ばれます。
ここ以外で resource テーブルの関数を呼ぶとエラーになります。
リソースは数値の Resource-Set ID と文字列の Resource ID で管理されています。
setId が異なれば resId は被っても大丈夫です。
load と言っていますがここはリソースの登録をしているだけで、この後 C++ 側で setId 毎に実際のロードを行います。
他の関数が呼ばれる頃にはロードは完了し、利用可能な状態になっています。
```Lua
function load()
  resource.addTexture(1, "unyo", "../sampledata/test_400_300.png");
end
```
