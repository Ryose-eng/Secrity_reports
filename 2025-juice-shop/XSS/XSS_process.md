# XSS 調査メモ：JuiceShop 反射型・DOM型・持続型の検証

## 1️⃣ 初期調査

① 商品検索フォームに対し、HTMLタグがレンダリングされるか確認するため、`<u>test</u>` を入力し送信する。

<div align="center">
  <img src="..\image/XSS_Item_HTML.png" alt="" width="80%">
</div>

② 結果：画面上の「test」に下線が表示された。

結論：HTMLエスケープ処理が行われていない。XSSの脆弱性が存在する可能性が極めて高い。

---

## 2️⃣ スクリプト実行の試行とバリデーションの検知

① `<script>alert(1)</script>` を入力し送信する。

結果：画面上には空白文字が表示され、スクリプトは実行されなかった。

考察：サーバー側またはクライアント側で、特定の `<script>` という文字列を狙い撃ちで消去する「サニタイジング」が行われている。

<div align="center">
  <img src="..\image/XSS_Item_script.png" alt="" width="80%">
</div>

---

## 3️⃣ DOM-based XSS の特定

① 戦略：`script` タグ以外のベクトル（要素）でスクリプトを動かす。

実行：`<iframe src="javascript:alert('XSS')">` を入力。

結果：アラート表示に成功。

<div align="center">
  <img src="..\image/XSS_Item_iframe.png" alt="" width="80%">
</div>

② 分析：実行時のURLが `http://localhost:3000/#/search?q=...` であることに注目。

・「ページのソースを表示 (Ctrl + U)」を確認：注入した文字列が存在しない（サーバーは関知していない）。
・「検証ツール (F12)」を確認：DOMツリー内に `<u>` や `<iframe>` が動的に挿入されている。

結論：URLの #（ハッシュフラグメント）以降はサーバーに送信されない特性があるため、ブラウザ内のJavaScriptがURLから値を読み取り、不適切に描画したことによる 「DOM-based XSS」 であると特定。

補足：検索窓のiframeが実行されればReflected XSSだと勘違いしていたが、Dom-basedとの違いはサーバーを介するかであり、今回はDom-based XSSであることを確認した。

Reflected XSS：ユーザー→サーバー→ユーザー

DOM-based XSS：ユーザー→ブラウザ→ユーザー

---

## 4️⃣ 持続型（Stored XSS）

次に、データが保存される場所を狙い、他ユーザーに影響を与える箇所を検証する。

① フィードバック機能：
ペイロード `<iframe src="javascript:alert(document.cookie)">` を送信。

結果：管理画面（/administration）で閲覧しても実行されず。

原因：検証ツールで確認すると、保存されたデータから `<iframe>` タグ自体が消滅していた。入力時にタグを強制除去する強力なサニタイズを確認。
<div align="center">
  <table>
    <tr>
      <td align="center"><b>Before</b></td>
      <td align="center"><b>After</b></td>
    </tr>
    <tr>
      <td><img src="..\image/XSS_send_feedback.png" width="500" height="250"></td>
      <td><img src="..\image/XSS_administration.png" width="500" height="250"></td>
    </tr>
  </table>
</div>

② ユーザープロフィール：
Usernameを変更し、BurpSuite でリクエストをキャプチャ。値を `<iframe...>` 等に書き換えて送信。

<div align="center">
  <img src="..\image/XSS_profile-burp.png" alt="" width="80%">
</div>

結果：保存に失敗、または無効化された。

---

## 5️⃣ バイパス手法の試行錯誤

プロフィール編集におけるバリデーションの挙動を詳細に調査し、攻撃パターンによるフィルターの癖を特定。

・大文字小文字： `<sCrIpT>` → 拒否。

・代替タグ： `<img>`, `<svg>`, `<details>` → すべて拒否。

・再帰的削除（ネスト）： `<scr<script>ipt>` を試行。

結果： `\ipt>` と出力された。

考察：
単に `<script>` を空文字に置換するだけでなく、残った文字列に対してエスケープ記号（\）を自動挿入する処理が組み合わされている。
かつて有効であった「置換後にタグを復活させる手法`（<<script>script>）`」は、現在のバージョンでは高度な正規表現や再帰チェックにより対策済みであると推測。

<div align="center">
  <img src="..\image/XSS_profile.png" alt="" width="80%">
</div>

---

## 6️⃣ その他の保存機能の調査

① 商品レビュー：
`<iframe>` の注入・保存に成功。自身のブラウザでは実行されるが、別ユーザー（シークレット窓等）で参照しても実行されず。


② アドレス帳：
`<iframe>`の保存を確認したが、参照時に実行されなかった。
結論：出力時のコンテキストに応じたエスケープ、あるいはブラウザ側でのCSPによる実行制限が働いているものと推測され、他者への攻撃（Stored XSS）としては成立しなかった。

<div align="center">
  <img src="..\image/XSS_create-address.png" alt="" width="80%">
</div>


---

## 💡 まとめ

成功項目：商品検索における DOM-based XSS

判明した防御仕様：
最新バージョンの Juice Shop は、入力時のサニタイズ（特に script や onerror 属性の除去）が非常に厳格である。
単純な文字列置換のみならず、バックスラッシュ挿入等のエスケープ処理を併用した多層防御を確認。

補足：

・JuiceShop は SPA（Single Page Application）構成であり、Reflected XSS（反射型）の再現は構造上難しい。

・バージョンの防御差分により、既存のバイパス手法を用いた Stored XSS の実証も難易度が高いため、本調査では保留とする
。
・「成功」だけでなく「なぜ対策を突破できなかったか」を挙動から解析することで、システムの具体的な防御レベルを正しく評価することができた。