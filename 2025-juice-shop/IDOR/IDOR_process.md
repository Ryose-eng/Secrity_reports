# IDOR 調査メモ：JuiceShop バスケット情報の窃取および改ざん

## 1️⃣ 初期調査

① アカウントを作成後、ログインして商品をカートに入れ、「買い物かご（Basket）」を確認する。

② BurpSuite の Proxy から、バスケット取得時のリクエスト（/rest/basket/{id}）を Repeater と Intruder に送信。

<div align="center">
  <img src="..\image/IDOR_target.png" alt="" width="80%">
</div>

---

## 2️⃣ 脆弱性の検知（参照系の認可不備）

① 自身のバスケットID（例：8）を管理者（ID: 1）に変更してリクエストを送信。

結果：Status 200 OK。管理者（id:1）のバスケット内にある商品（id:1〜3）が閲覧可能であることを確認。

<div align="center">
  <img src="..\image/IDOR_Repeater_others.png" alt="" width="80%">
</div>

結論：サーバー側で「ログインユーザー」と「要求されたBasketID」の所有権チェックが行われていない。

---

## 3️⃣ データの改ざん（更新系のバリデーション回避）

① 商品（id:30）をバスケットに追加するリクエストをキャプチャ。
エンドポイント：`/api/BasketItems/`

② リクエストボディの `BasketId` を自身の「8」から管理者の「1」に書き換えて送信。
```
{
    "ProductId":30,
    "BasketId":"1",
    "quantity":1
}
```

結果：Status 401 Unauthorized。
`{"error" : "Invalid BasketId"}` が返却され、単純な書き換えでは対策されていることを確認（現在ログインしているアカウントではないエラー）

③ パラメータを現在ログインしているユーザーIDと対象ユーザーIDで重複させて送信。
実行：
```
{
    "ProductId":30,
    "BasketId":"8",
    "BasketId":"1",
    "quantity":1
}
```

結果：Status 200 OK。再度管理者のバスケット（ID: 1）を参照したところ、商品ID: 30 が追加されていることを確認。

補足：サーバー側のバリデーションロジックは1つ目のID（自身の8）で認可を通し、データベース処理ロジックが2つ目のID（管理者の1）を採用したことでバイパスが成功したと推測される。

<div align="center">
  <table>
    <tr>
      <td align="center"><b>Before</b></td>
      <td align="center"><b>After</b></td>
    </tr>
    <tr>
      <td><img src="..\image/IDOR_admin_basket_before.png" width="500" height="400"></td>
      <td><img src="..\image/IDOR_admin_basket_after.png" width="500" height="400"></td>
    </tr>
  </table>
</div>
---

## 4️⃣ スケーラビリティの検証（情報の列挙）

① Intruder を使用し、自身の BasketId 部分を 1 〜 50 まで列挙（Numbers）して実行。

<div align="center">
  <img src="..\image/IDOR_Intruder.png" alt="" width="80%">
</div>

結果：
・ID 1 〜 8 まですべて Status 200 が返却された。
・レスポンスの Length を確認したところ、ID 9 以降はすべて同じサイズ（416）であり、現時点でシステム内に存在する全ユーザー（8名）のデータを特定。

結論：IDが連番であるため、スクリプトを用いることで全ユーザーのバスケットデータを短時間で一括窃取することが可能。

---

メモ

今回の検証では、単なる情報の参照（GET）だけでなく、更新処理（POST）におけるバリデーションの隙を突いた「改ざん」まで成功した点が深刻である。特に HPP（HTTPパラメータ汚染）を用いたバイパスは、一部のチェック機能だけでは防げない実装の甘さを示している。