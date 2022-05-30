# ゲーミングPCを購入したら必ずやること

ゲーミングPCを購入したら必ずマストで行う設定です。  
この設定を行わないとフレームレートなどの恩恵を受けることができません！

とにかくこれを読んで真似しろ！

## ディスプレイは必ずグラボにつなぐ
- ケーブルはDisplay Portを使用する(HDMIは使用しない)
- モニタはこっち側のグラボとつなぐ。

![sk_gallery_crazyraccoon04](https://user-images.githubusercontent.com/4445606/171007127-98b5c6b4-54bd-44f0-b683-ead34eca883e.png)

## コンセントはタコ足配線しない
- なるべく壁に直差し奨励。

## Windows側のリフレッシュレートの件
- デスクトップで右クリック > ディスプレイ設定

![スクリーンショット 2022-05-30 221947](https://user-images.githubusercontent.com/4445606/171000803-12e341dc-6953-4691-901a-e2f0b19a3d1f.png)

- ディスプレイの詳細設定

![スクリーンショット 2022-05-30 222113](https://user-images.githubusercontent.com/4445606/171001023-5bb0cea9-c09b-472b-a1d9-3e6aaa40eae8.png)

- リフレッシュレートがモニタのリフレッシュレートになっているか確認
  - ここが60になっていると240のモニタでも60FPSしか出ません！(明らかにマウスカーソルがヌルヌルになります)

![image](https://user-images.githubusercontent.com/4445606/171001619-e9224d8d-b9f6-4c6c-b986-c588097110f9.png)

## マウスの加速をオフに

- コントロールパネル > マウス > ポインターオプション から「ポインターの精度を高める」をオフに

![スクリーンショット 2022-05-30 223218](https://user-images.githubusercontent.com/4445606/171003125-a0fd2a9a-c248-443e-beca-58f3f64f501a.png)

## ネットは有線接続で！

- インターネットは有線で接続しましょう。
- 古い何かわからないようなLANケーブルを使用してる場合はCat6のものを買いましょう。

## 省エネ設定を見直そう！

- コントロールパネル > 電源オプション から 「高パフォーマンス」を選ぶ

![スクリーンショット 2022-05-30 223623](https://user-images.githubusercontent.com/4445606/171003652-225c950b-87a7-42f6-93b0-f9e9df4b02fd.png)

## Nvidiaの設定など

- デスクトップで右クリック > NVIDIAコントロールパネル > プレビューによるイメージ設定の調整を下記に

![スクリーンショット 2022-05-30 223820](https://user-images.githubusercontent.com/4445606/171003972-df56360e-9de9-4b2a-93bf-fa41960391a7.png)

- 同じくNVIDIAコントロールパネル > 3D 設定の管理で
  - テクスチャフィルタリングクオリティ → ハイパフォーマンス
  - 優先的に使用するリフレッシュレート → アプリケーションによるコントロール
  - 垂直同期 → オフ
  - 最大フレームレート → オフ
  - 異方性フィルタリング → アプリケーションによるコントロール
  - 電源管理モード → パフォーマンス最大化を優先
  - その他は下記を参考に

    ![0000001](https://user-images.githubusercontent.com/4445606/171005005-50c865ca-8c00-4cdc-8575-c0fa825358e7.png)  

    ![0000002](https://user-images.githubusercontent.com/4445606/171006406-da8f77e4-ddc0-4fab-98bc-f4c8eb0f3894.png)


## マウスやキーボードのドライバを必ず入れよう！
- 自分のマウスのドライバを必ずインストールし、DPIを確認してください。

## PCとMixampとDiscordのおすすめ設定
- [こちら](https://github.com/pistachiostudio/gaming/wiki/Mixamp,-OBS-&-Discord-recommend-settings-&-tips-%5BWIP%5D)を参考にしてください