# IniScopeReceipt

[配布ZIPをダウンロード](./IniScopeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 比較と検証（配布ZIP内: `verification/README.md`）

**複数の INI 設定ファイルを統合する Python アプリで、設定改訂によって実際の値と供給元がどう変わるかを追跡する無料オフライン CLI。**

DEFAULT の root が zone を参照する式で、North と South に別々の zone があるとします。North から South の root を参照すると、root の宣言自体は DEFAULT にあっても、式中の zone は South を起点に解決されます。別の後勝ちレイヤーが同じ値を供給した際にも、将来の変更で影響を受ける宣言が変わります。本作は実際の ConfigParser の結果を検算し、各照会について宣言のレイヤー・セクション・行、参照時の評価スコープと解決順序を改訂前後で比較します。

## 試す

Python 3.10 以上想定（3.12.16、3.13.5で実測）。本体・テストとも標準ライブラリのみ。インストール・API キー・ネットワーク不要。Windows は python3 の代わりに py -3 を使用できます。

~~~sh
# 同じ値でも供給層が変わる例。終了1は想定どおり
python3 ini_scope_receipt.py examples/scope.json --gate --out review.json
python3 ini_scope_receipt.py examples/layer-order.json --gate
# 未解決・循環・不正な補間
python3 ini_scope_receipt.py examples/errors.json --gate
# rawからextended
python3 ini_scope_receipt.py examples/mode.json --gate
# コメントと行番号だけ変わる例。終了0
python3 ini_scope_receipt.py examples/clean.json --gate
~~~

--out なしは JSON 標準出力。--out は新規ファイルを作り既存パスを上書きしません。通常の監査完了は 0、--gate 付きで参照経路・解決後文字列・状態の変更、改訂後の未解決または予算保留があれば 1、仕様／入出力エラーは 2。出力書き込み失敗時に新規の部分ファイルが残る場合があります。

## 契約を作る

~~~json
{
  "version":1,
  "before":{"mode":"extended","layers":[
    {"id":"base","ini":"[DEFAULT]\nzone=west\nroot=${zone}/stock\n[A]\nzone=east\nview=${B:root}\n[B]\nzone=west\n"}]},
  "after":{"mode":"extended","layers":[
    {"id":"base","ini":"[DEFAULT]\nzone=west\nroot=${zone}/stock\n[A]\nzone=east\nview=${B:root}\n[B]\nzone=west\n"},
    {"id":"local","ini":"[B]\nzone=west\n"}]},
  "queries":[{"id":"view","section":"A","key":"view"}]
}
~~~

ini は架空の INI ファイル内容そのものです。外部パスを受け取らないので実設定のロード・実行はありません。アプリでの読み込み順にレイヤーを指定（後勝ち）。各 id は改訂前後の同じ供給元に同じ ID を明示。mode は basic（%(key)s と %%）、extended（${key}、${Section:key} と $$）、raw（補間なし）。before/after 独立に指定します。

- 1〜8レイヤー、各最大32,768文字・256行、版ごと最大512宣言。1〜128照会。UTF-8 JSON 最大256 KiB。
- セクション・キーは英字始まりの英数字、_、-、.（最大40文字）。ID は . なし。キーは ASCII 小文字化、セクション名は大小文字を区別。DEFAULT のみ特別セクション。
- 一行の key=value、LF/CRLF、空行、全行コメント（# または ;）、値の端の空白除去を許容します。インデント付き宣言・複数行値は拒否。インライン # / ; は値の一部。
- 同一レイヤー内の重複セクション（DEFAULT 含む）・キー、重複レイヤーID、JSON重複キー、未定義フィールド、重複照会、512文字を超える値は拒否。値無し宣言は非対応、key= の空文字は有効。
- 自動検索、環境変数、外部ファイル参照、get の fallback / vars 引数、型変換、追加区切り文字、カスタム正規化・補間クラスは非対応。

## 結果

各照会に status（resolved / missing_section / missing_option / missing_reference / syntax / depth / limit）、最終 value（未解決は null）、trace が付きます。trace の最初の path=[] は照会自体。参照する順に path=[1]、入れ子は path=[1,1] で位置を示します。scope は評価開始セクション、supplier にはレイヤーID、実宣言セクション、正規化済みキー、行、元の式／文字列が入ります。未供給は null。

scope 例ではA.view→B.root→B.zone と解決されます。root の供給は base/DEFAULT/root、scope は B。B.zone が base から local に移動したため値が west/stock のまま経路変更です。

route_changed は path・scope・キー・供給元のレイヤーIDと宣言識別子の連鎖が変わったかを示し、行番号のみの移動は無視。text_changed は両側が解決済みのときだけ比較、status_changed は状態、source_text_changed は経路に現れた宣言の元文字列差分です。source_text_changed のみの差はゲートを単独では失敗させません。equal_value_route_change は最終文字列が同じ供給経路変更。

未解決の trace はエラーまでの途中経路で、全依存関係ではありません。循環などは ConfigParser の補間深度エラーとして扱います。1,024参照ノードまたは65,536累積文字処理量の予算超過は limit。中間文字列も数える保守的な上限です。実際の補間を呼び出さず、native_checked=false、比較値は null で保留。native が必ず失敗する意味ではありません。

## 注意・再現

限定した ConfigParser 読み込み方法・明示した照会だけの監査です。実際の業務アプリの照会・引数・パーサー設定は別途確認してください。実値は標準ライブラリと照合、供給経路は限定文法モデルで追跡します。実環境の設定編集、実アプリ再起動、OS／ネットワーク操作はありません。秘密、認証、個人情報を含まない合成設定を使用してください。レポートに値・式・供給元が入るため共有前に確認。MIT。

~~~sh
python3 tests/oracle.py
python3 tests/guards.py
~~~

新規作業コピー内で examples を別名に退避し、python3 tests/fixtures.py で合成例を再生成できます。検証 JSON は verification/ に同梱。
