# Lua とは
分かってる言語の一つです。
ここは Lua 言語自体についての情報なので、ゲームシステムとの連係固有の情報については[[Luaプログラミングガイド]]を見てください。

## エディタ
味気ない表示だと士気に関わるので vscode なるものを試してみました。

* Microsoft 製ですが、github のオープンソースで開発されており、Windows/Mac/Linux 対応
* 統合開発環境ではなくエディタらしいので変な機能がなくインストール、起動が早い、気がする
  * git とかデバッグとかはあるらしい
* フォントが見やすい(個人差があります)
* 対応してる言語が多い(多そう)
* 正規表現検索あり
* grep 機能あり
* 分割表示あり
* 空白文字の表示可

![vscode](https://cloud.githubusercontent.com/assets/610994/14768325/24c694b4-0a7a-11e6-972f-c1d6cbef1b5e.png)

## おすすめリンク
* Lua 5.3 Reference Manual  
http://www.lua.org/manual/5.3/manual.html  
http://milkpot.sakura.ne.jp/lua/lua53_manual_ja.html (非公式日本語訳)  
公式のマニュアルはリポジトリの lua/doc/ 以下にも置いてあります。
実際のコーディングのコツのようなものに乏しいですが、結構重要なことがさらっと書かれていたりするので眺めておくといいことがあるかも。

* lua-users wiki  
http://lua-users.org/wiki/  
言語機能は必要十分に抑えてあとはそれを使って何でも作れるっていうスタンスなので、よく考えられたパターンはここの SampleCode を参考にするとよいかも。

# 簡易文法解説

## コメント
ハイフン2本で行コメントです。
角かっこを使うと複数行コメントができます。
```Lua
-- コメント
--[[長い
コメント]]
```


## 型
Luaは動的型付け言語です。
変数は型を持ちませんが、値は型を持ちます。
JavaScript とか Ruby とかよくあるスクリプト言語と一緒です。

Luaの型は8種類です。
* nil
* boolean
* number
* string
* function
* userdata
* thread
* table

### nil
nil型にはただ1つの値nil(予約語)しかありません。
他の言語のnullっぽいやつと大体一緒です。
主に値が存在しないことを示します。
```Lua
x = nil;
```

### boolean
trueかfalseを取ります。どちらも予約語です。
```Lua
x1 = true;
x2 = false;
```

### number
数値を表します。整数と実数(浮動小数点数)のどちらもこれに属します。
実数をNumber、整数をIntegerと呼ぶことが多々あります。
(元々は数値は内部ではすべて浮動小数点数として扱われてきた過去があり、
整数がサポートされたのはごく最近なので名前がちょっと不自然です。
察してください。)
今のところどちらも64bitとしてコンパイルしています。
[[Luaカスタマイズによる注意点]]も見てください。
```Lua
x1 = 3;
x2 = 3.14;
```

### string
文字列です。8bit値の配列です。char配列が至高だそうです。
```Lua
x = "takenoko";
```

### function
関数です。
関数も含めてどの型の値もすべてファーストクラスです。
つまり、変数への代入、関数の引数への受け渡し、関数の返り値として
返すことができます。
```Lua
x = function(t)
	print(t);
end
x(3);
```

### userdata
Cの任意の値です。
Cとの連携力の高さを示しています。
Luaコードから直接この中身を書き換えることはできません。

フルユーザーデータは任意のサイズのオブジェクトで、
Luaにメモリ管理されます(つまりGCされます)。
ライトユーザーデータはただのポインタ1つ分です。

### thread
要はいわゆるコルーチンです。
今どきのOSが管理しているようなプリエンプティブな
(任意の場所で外部から中断され、その後再開可能な)
"スレッド"ではありません。
勝手に適当なタイミングで他のスレッドに処理が移るのではなく、
処理の中断を自分から申告します(協調的マルチタスク)。

コルーチンはゲームプログラミングでの有用性が評価されています。
調べてみてください。

### table
テーブルはいわゆる連想配列を表します。
配列の添え字(キー)に数値だけでなく文字列その他任意の型の値を使用可能です
(ただし nil と NaN を除く)。
実用上は整数か文字列をキーとして使うことが多いでしょう。
Luaのデータ構造はほとんどすべてこのテーブルを使って表現しますので、
最重要機能と言っても過言ではないです。

valueがnilのkeyは存在しないものと扱われます。
つまり存在しないkeyを指定して読み出すとnilが読み出されます。
また、あるkeyのvalueにnilを設定するとそのkeyごとエントリを消せます。

特にキーが 1, 2, 3, ..., n の正の整数のみでかつ間に抜けが無いものは
シーケンスと呼ばれます。他の言語で言うと普通の配列です。
配列もテーブルで表すということです。
添え字が1から始まることに注意してください。
長さは前置の長さ演算子を用いて `#x` で得られます。

```Lua
-- 空のテーブルを作る
local x1 = {};

-- tbl[key] で読み書き可能
-- key, value に型の制限はない
x1[1] = "alice";

-- 文字列をキーに、関数を値に
x1["takenoko"] = function()
	...
end

-- 文字列をキーにする場合はドットを使って簡易表記が使える
x1.takenoko = function()
	...
end

-- さらに関数定義の簡易表現も使ってみる
function x1.takenoko()
	...
end

-- 呼び出し
x1.takenoko();

-- シーケンス(配列)の簡単構築
x2 = { 1, 1, 2, 3, 5, 8 };

-- 文字列をキーにする場合の簡単構築
x3 = { hokuto = 1, basuke = 2 };
```

### 注意
テーブル、関数、スレッド、フルユーザーデータの値は参照(ポインタ)なので
コピーしても中身はコピーされません。
同じものを指すようになるだけです。

### 型の取得
標準ライブラリ関数 `type(x)` で型を文字列で取得できます。


## 変数
ローカル変数とグローバル変数があります。

ローカル変数は、予約語 `local` を用いて宣言します。
可視性のルールは、レキシカルスコープです。
つまりコンパイル時に一番内側のブロックからローカル変数を探し、
無ければ順に外側に探していきます。
Cとか含めてかなり多くの言語で採用されていますので、
慣れている人は多いと思います。

最後まで見つからなければグローバル変数として扱います。
グローバル変数は _ENV という名前のテーブルをアクセスするものとして
コンパイルされます。
存在しない変数を読むと nil が返ります(`_ENV["unknown_name"]`)。
誤ってタイプミス等で local 宣言されているものと違う変数名に
代入すると、グローバル変数に書き込んでしまいます。
メタテーブルで禁止する等の対策はありますが、注意してください。

Luaではファイル全体のことをチャンクと呼び、チャンクも関数であるので
ローカル変数を定義できます。つまり、ファイル全体からアクセスできるが
他のファイルからは隔離された変数を定義可能です。

関数の外側にある関数のローカル変数のことを上位値(upvalue)と呼びます。
グローバル変数はチャンクに上位値 _ENV (テーブル)を持たせることによって
実現されています。

```Lua
-- グローバル変数 _ENV.x = 1;
x = 1;
-- チャンクのローカル変数
local x = 1;
local y = 5;

function f()
	-- チャンク内のf内のローカル変数
	local x = 2;
	-- 2
	print(x);

	local f = function()
		-- 上位値(upvalue)の例
		-- 2
		print(x);
	end
	f();

	-- 上位値(upvalue)の例2
	-- 5
	print(y);
end
f();
```


## 代入
多重代入が可能です。地味に便利です。

```Lua
-- 同時初期化可能
local a, b = 1, 2;
local x, y = a, b;
-- 値の交換はこう書ける
x, y = y, x;

local function f()
	-- 値リストを返す
	return 1, 2, 3;
end
-- vにはnilが入る
local s, t, u, v = f();
```


## 演算
数値が必要な箇所では文字列も自動で数値に変換されます。

### 算術演算子
累乗は便利かもしれません(内部では浮動小数点 pow() 関数を使います)。
```Lua
-- 加算
a + b
-- 減算
a - b
-- 乗算
a * b
-- 浮動小数点除算
a / b
-- 整数除算(切り捨て)
a // b
-- 剰余
a % b
-- 累乗
a ^ b
-- 単項マイナス
-a
```

### ビット演算子
整数のサポートと共に追加されたみたいです。
```Lua
-- and
a & b
-- or
a | b
-- xor
a ~ b
-- 右シフト
a >> b
-- 左シフト
a << b
-- not
~a
```

### 関係演算子
返り値は false または true です。
等しくないはC系と違うので気をつけてください。
```Lua
-- 等しい
a == b
-- 等しくない
a ~= b
-- 大小比較
a < b
a > b
a <=b
a >=b
```

### 論理演算子
nil と false が偽、それ以外はすべて真です。
記号ではなく単語なので読みづらい場合はカッコをつかいましょう。

* not は false または true を返します。
* and は左辺が偽ならその値を返し、真なら右辺を返します。
* or は左辺が真ならその値を返し、偽なら右辺を返します。

and とor はショートサーキットで、左辺を返す場合は右辺を評価しません。

特に or はデフォルト値やエラーチェックに使う文化が存在します。
一応イディオムとして知っておいた方がよいです。

```Lua
-- xがnilかfalseなら右辺"alice"が返る
-- そうでないならxが返る
-- 「xが空なら"alice"を代入、そうでないならそのまま」
x = x or "alice";

-- xがnilかfalseならerror()関数を読んでエラーを発生させる
-- assert()を使えばよいという説もある
-- 1. 変数xが空なのは許さない
-- 2. 何らかの処理が失敗して関数がfalseを返したらエラー
x or error("x is nil or false");
```


### 文字列の連結
ドット2つで(両辺を文字列に自動変換してから)文字列を連結できます。
```Lua
local str = "value is "..x;
```


### 長さ
単項前置のシャープで文字列の長さを得られます。
また、テーブルに使うとシーケンス(キーが 1, 2, 3, ..., n でないとだめ)
の長さを得られます。
シーケンスでないテーブルに使うとめちゃくちゃな値が出てくるので
注意してください。
```Lua
local str = "test";
local strlen = #str;
local arr = { 10, 20, 30 };
local arrlen = #arr;
```


## 制御構造
nil と false が偽で、それ以外はすべて真です。
C とかとは何となく違うので慣れていない人は慣れてください。

### if
```Lua
if a then
	...
end

if a then
	...
elseif b then
	...
else
	...
end
```

### while
```Lua
while x do
	...
end
```

### repeat
一度は必ず実行し、終わりのところで条件式が真なら抜けます。
C の do-while と違って until の条件の中までローカル変数の
スコープ内になります。
```Lua
repeat
	local x = ...;
until x
```

### for
数値用バージョンは a から始めて最大 b まで、c ずつ増やしながら
(デフォルトは1)繰り返します。
```Lua
-- 1 2 3 4 5 6 7 8 9 10
for i = 1, 10 do
	print(i);
end

-- 1 3 5 7 9
for i = 1, 10, 2 do
	print(i);
end
```

汎用バージョンは主にテーブルを巡回するのに使います。

通常のテーブルを巡回するには `pairs` を使います。
順番はめちゃくちゃになります。
```Lua
local t = { hokuto = 1, basuke = 2 };
for key, value in pairs(t) do
	print(key.."="..value);
end
```

配列(シーケンス)を順番に巡りたい場合は `ipairs` を使います。
```Lua
local a = { 1, 1, 2, 3, 5, 8 };
for i, value in ipairs(a) do
	print(i..": "..value);
end
```

### break
while, repeat, for を抜けます。

### goto
ラベルへジャンプします。
ラベルは名前をコロン2つで囲んで書けます。
```Lua
goto SKIP;
print("takenoko");
::SKIP::
```


## 関数
関数は関数型の値として変数に代入、関数の引数と返り値として
受け渡しができます。
可変長引数を扱うことも可能です(詳細略)。
値を返す時は return 文を使います。
複数の値をカンマで区切って返すことが可能です。

```Lua
-- グローバル変数に関数を代入
f = function(v)
	print(v);
end

-- 変数へ代入したいことはよくあるので以下でも同じ
function f(v)
	print(v);
end

-- ローカル変数へ代入
local function f(v)
	print(v);
end
```

```Lua
-- 関数の引数に関数を受け取る
local function times(f, num)
	-- num回
	for i = 1, num do
		-- f を呼ぶ
		f();
	end
end

-- 関数の引数に関数を渡す
times(function() print("takenoko"); end, 5);
```

```Lua
-- 2つの関数を返す
local function make_counter()
	local count = 0;
	return
		function()
			count = count + 1;
			return count;
		end,
		function()
			count = count - 1;
			return count;
		end;
end

-- 2つの関数を受け取る
local inc, dec = make_counter();
-- 呼んでみる
-- 1 2 1 2 3
print(inc());
print(inc());
print(dec());
print(inc());
print(inc());

-- クロージャで初心者を狩る
local inc2, dec2 = make_counter();
-- -1 -2 -1 -2 -3
print(dec());
print(dec());
print(inc());
print(dec());
print(dec());
```

### メソッドを作る
そもそも関数の引数に自分自身のオブジェクトを渡すことによって
オブジェクト指向っぽいことができます。
Lua では self という引数名を使います。
他の言語では this と呼ばれることも多いです。

```Lua
-- クラステーブルにコンストラクタやstaticメンバを入れる
local MyClass = {};
-- コンストラクタ関数はオブジェクトを表すテーブルを返す
function MyClass.new(field)
	local obj = {};
	-- フィールドの追加
	obj.field = field;
	-- メソッドの追加
	function obj.getField(self)
		return self.field;
	end
	return obj;
end

local obj = MyClass.new(5);
-- 第1引数に自分自身を渡す
print(obj.getField(obj));
```

コロン構文を使うと少し簡単に書けます。
self という名前の引数が暗黙に追加されます。
```Lua
-- クラステーブルにコンストラクタやstaticメンバを入れる
local MyClass = {};
-- コンストラクタ関数はオブジェクトを表すテーブルを返す
function MyClass.new(field)
	local obj = {};
	-- フィールドの追加
	obj.field = field;
	-- コロンを使うと第1引数にselfが追加される
	function obj:getField()
		return self.field;
	end
	return obj;
end

local obj = MyClass.new(5);
-- x:func()  は
-- x.func(x) の省略形
print(obj:getField());
```


## 覚えておくと便利な標準ライブラリ

### assert(v [,message])
v が偽ならエラーを発生させます。
メッセージに文字列を指定するとよいです。

### error(message [,level])
エラーを発生させます。

### pairs(t), ipairs(t)
for 文でテーブルを巡回するために使う関数です。
pairs は汎用(順番はめちゃくちゃ)、ipairs はシーケンスを
1から順番にたどっていきます。

### print(...)
普通の Lua では値を標準出力に出力しますが、
trace.write を使ってください。
(print グローバル変数を trace.write で上書きするかもしれません)

### tonumber(v [,base]), tostring(v)
値を数値や文字列に変換します。
数値への変換には基数(n進数)を指定できます。
数値に変換できなかった場合は nil が返ります。

### type(v)
値の型を文字列で返します。


### string.find(s, pattern [, init [, plain]])
### string.match(s, pattern [, init])
### string.gmatch(s, pattern)
### string.gsub(s, pattern, repl [, n])
正規表現による検索置換が行えます。

### string.rep(s, n [, sep])
文字列 s を文字列 sep で区切って n 個連結した文字列を返します。

### string.reverse(s)
文字列を反転します。

### string.sub(s, i [, j])
部分文字列を抜き出します。


### table.concat(list [, sep [, i [, j]]])
リストの要素を文字列として連結します。

### table.insert(list, [pos,] value)
list[pos] の位置に value を代入します。
元の list[pos] 以降の要素は1つずつ後ろにずれます。
pos のデフォルトは #list なので省略するとリストの一番後ろに
値を追加します(push操作)。

### table.remove(list [, pos])
list[pos] を消去してその値を返します。
それより右にあった要素はそれぞれ左に移動します。
pos のデフォルトは #list なので省略するとリストの一番後ろの値を
削除して返します(pop操作)。

### table.sort(list [, comp])
リストを比較関数 comp を用いてソートします。
デフォルトの比較関数は `<` です。

### table.unpack(list [, i [, j]])
リスト(テーブル)を値リストに変換します。
```Lua
return list[i], list[i+1], ・・・, list[j];
```
デフォルトは list[1] から list[#list] です。

### math
各種数学関数が含まれています。
乱数は質が残当なのでテスト以外では使わないでください。

