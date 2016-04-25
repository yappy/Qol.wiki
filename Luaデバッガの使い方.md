## コマンド一覧
(help のコピペ)
```
help [<cmd>...]
        コマンドリスト、コマンド詳細説明表示
conf
        Lua バージョンとコンパイル時設定表示
mem [-gc]
        メモリ使用状況表示
bt
        バックトレース(コールスタック)表示
fr [<frame_no>]
        カレントフレームの変更、カレントフレームの情報表示
eval <lua_script>
        Lua スクリプトの実行
watch [<lua_script> | -d <number>]
        ウォッチ式の登録
src [-f <file>] [<line>] [-n <numlines>] [-all]
        ソースファイルの表示
c
        続行(continue)
s
        ステップイン(step)
n
        ステップオーバー(next)
out
        ステップアウト
bp [-d] [-f <filename>] [<line>...]
        ブレークポイントの設置/削除/表示
```
