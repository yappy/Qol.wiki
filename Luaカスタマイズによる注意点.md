ゲーム内に組み込むに当たって変更された要注意点を説明します。

## 数値の範囲
特にいじっていません。現在以下のようになっています。
* lua_Number
  * 64bit浮動小数点数 (double)
  * 内部での数値表現はこれになっています。
  * DirectX に渡す過程で 32bit float にキャストされるので一応注意してください。
* lua_Integer
  * 符号付き64bit (long long)
  * なんか整数が必要になった場合はこれで計算されるみたいです。(適当)
  * C++ 関数で受け取る時に 32bit int に切り捨てているので注意してください。(範囲外ならエラーにしていますが)

## 命令数制限
Lua内の無限ループで応答不能にならないよう(×ボタンも効かなくなります…)、Lua bytecode 命令実行数での命令数制限をつけています。
カウントダウンは C++ から Lua 関数を呼ぶ前にリセットされます。

*!注意!*
命令数制限は debug 機能のフックを使って実装されています。カウントは Lua State ごとに持っており、コルーチン、すなわち新たな Lua State を作成すると max count が親 State からコピーされ、カウントがそこから始まります。そして「カウントダウンは C++ から Lua 関数を呼ぶ前にリセットされます。」はメインスレッド(一番親の State)のみにしか効きません。つまり、*コルーチンを作って yield させながらずっと使い続けると C++ からの関数呼び出しを挟んでいてもそのうち死にます*。
詰んだ場合は相談してください。なんかこれだとまずい気はしています。

## メモリ制限
アロケータをカスタマイズして、メモリ確保は Lua インスタンスごとに別の Windows ヒープを作成使うようにしています。
* これでメモリ使用量の最大値を制限している。Lua デフォルト設定で使われる malloc(), free() ではプロセスのデフォルトヒープを使うため、スクリプトが暴走して C++ コードでメモリ不足エラーが起きたりすると穏やかでない。
* メモリ確保解放に際して同期ロックを取らないように指定している。Lua はシングルスレッドのためそこからしか呼ばないと保証できればロックを切れる。 malloc(), free() のままのプロセスデフォルトヒープだと同期ロックのオーバーヘッドが生じる。

ただし、ヒープの自動拡張を off にしたことにより、Windows ヒープの制約で *0x7FFF8 バイト(500KBくらいです)以上のメモリが確保できなくなっています(それ以上の領域が空いていても確保に失敗します)*。巨大な文字列を作ろうとでもしなければ大丈夫だとは思っていますが、詰んだら教えてください。多分　VirtualAlloc でヒープ外に確保するくらいしか方法がないと思いますが、メモリ制限という意味では大変微妙です。

参考: HeapCreate() https://msdn.microsoft.com/ja-jp/library/cc430112.aspx

## デバッガのオーバーヘッド
デバッガを有効にしていると、ブレークポイント等で停止していない場合でも1行ごとにイベントが発生するのでかなり重いです(多分10倍くらい)。ご了承ください。

## 削除された標準ライブラリ
以下のテーブルはロードしていません。理由は悪さができてしまうためです。
* package
* io
* os
* debug

以下の関数は `trace.write` 関数で置き換えられています。
* print

以下の基本関数は削除しています。理由は抽象化ファイルシステム経由でソースファイルをロードする必要があるのと、デバッガが使う情報を得る必要があるためです。専用の関数をお使いください。
* dofile
* loadfile
* load

```C++
const luaL_Reg loadedlibs[] = {
	{ "_G", luaopen_base },
//	{ LUA_LOADLIBNAME, luaopen_package },
	{ LUA_COLIBNAME, luaopen_coroutine },
	{ LUA_TABLIBNAME, luaopen_table },
//	{ LUA_IOLIBNAME, luaopen_io },
//	{ LUA_OSLIBNAME, luaopen_os },
	{ LUA_STRLIBNAME, luaopen_string },
	{ LUA_MATHLIBNAME, luaopen_math },
	{ LUA_UTF8LIBNAME, luaopen_utf8 },
//	{ LUA_DBLIBNAME, luaopen_debug },
	{ NULL, NULL }
};
```
```C++
	lua_pushnil(L);
	lua_setglobal(L, "dofile");
	lua_pushnil(L);
	lua_setglobal(L, "loadfile");
	lua_pushnil(L);
	lua_setglobal(L, "load");
```
