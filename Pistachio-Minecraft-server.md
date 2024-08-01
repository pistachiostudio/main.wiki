## 限界集落 on Minecraft

ピスタチオゲーム部の自前マイクラサーバー「限界集落」へのご案内です。  
どなたでもご自由に入って遊んでいただければとおもいます。  
Java & BE(統合版)どちらでも入れます。

## 🙅‍♂ 禁止事項 (Strictly prohibited)

チートツール、プラグイン (シェーディングなどのアピアランス系を除く) は使用しないで下さい。
建築物の破壊などの荒らし行為も禁止です。

1. Please refrain from using cheat tools and plugins, with the exception of appearance-related plugins such as shaders.
1. Any form of griefing, including the destruction of structures, is strictly prohibited.

要望や意見などがあれば [Discord](https://discord.gg/pistachiogaming) or [GitHub Issue](https://github.com/pistachiostudio/genkai-mc-server/issues) に投稿してください！

## Server login info
```
Version: 1.21
サーバーアドレス: genkai.dev
Port: 19132
```
※PortはBE(統合版)のみで必要です。

## Nintendo Switch

Switchはデフォルトでは特集サーバーやRealmsサーバーにしか入ることができないようになっています。

[こちら](https://napoan.com/minecraft-switch-server-dns-change/)の方法でDNSを設定すれば入ることができます。

## Server News!

- 2024/06/19 Minecraft 1.21 を記念して限界集落を再オープン
- 2023/05/10 オンプレサーバーPC故障。再びワイプしてクラウドへ移行。
- 2022/07/04 BE版のスキン反映
- 2022/06/24 サーバーオンプレ化とアドレス変更
- 2022/05/04 マップをリセット、シーズン2スタート

## Develop & maintenance

- [takumi](https://tsurutatakumi.info/)

## Server Supporter

- 茂林
- ふかころ
- 芋屋
- おせち
- 朝勃ち太郎
- takumi
- あつねこ
- 小泉
- 親方
- 助六弁当
- 日坂
- 矢沢

## TODO

https://github.com/pistachiostudio/genkai-mc-server#todo

***


## 導入済プラグイン

- Spigot >> https://www.spigotmc.org/wiki/buildtools/
- GeyserMC >> https://geysermc.org/
- Floodgate >> https://github.com/GeyserMC/Floodgate/tree/master
- LWC Extended >> https://www.spigotmc.org/resources/lwc-extended.69551/
- Dynmap >> https://github.com/webbukkit/dynmap
- Hidden Armor >> https://www.spigotmc.org/resources/hidden-armor.100374/
- WorldEdit & WorldGuard

### Dynmap

Dynmap は Minecraft のマップをweb上に表示するためのプラグインです。   
以下のリンクから Pistachio Minecraft server のマップをブラウザで確認したりチャットを打つこともできます。

[https://genkai.dev/](https://genkai.dev/)

※ブラウザ右にカーソルを持っていくとメニューが出ます。  
<a href="https://user-images.githubusercontent.com/4445606/129510965-c43ce3eb-3f29-418e-a50e-3a86a90d4bc3.png"><img src="https://user-images.githubusercontent.com/4445606/129510965-c43ce3eb-3f29-418e-a50e-3a86a90d4bc3.png" width="300px"></a>


#### dynmap よく使うコマンド集

- `/dynmap hide` >> 自分をマップ上から非表示にする
- `/dynmap show` >> 自分をマップ上に表示する


### LWC Extended

このプラグインはチェスト、ドア、かまどなどを保護できるようにするプラグインです。  
参考: https://github.com/pop4959/LWCX/wiki/Getting-Started

チェストなどのいつくかのブロックはデフォルトで **Public** 保護されます。  
(21/7/30 デフォルトの処理を Private から Public へ変更しました)

保護モードを変更したい場合は `/cremove` を使って一旦保護を解除する必要があります。
その後適用したい保護モードのコマンドを実行すればOKです。

#### よく使うLWC Extendedコマンド集

| Commands                | Memo                                                                                             | 
| ----------------------- | ------------------------------------------------------------------------------------------------ | 
| `/cremove`              | 保護状態を外す                                                                                   | 
| `/cprivate`             | 自分だけが開けられ出し入れできる & 壊されないプライベート状態にする                              | 
| `/cprivate [username]`  |  自分と特定のユーザーにチェストの権限を与える                                                    | 
| `/cpublic`              | 誰でも開けられ、出し入れができるが破壊はされない状態                                             | 
| `/cpassword [hogehoge]` | パスワード hogehoge を設定し、これを入力しないと開けられない。                                   | 
| `/cdonation`            | 誰でも開けられ、ものを入れることはできるが取り出すことは出来ない。<br>ものを集めたりするのに便利 | 
| `/cdisplay`             | 誰でも開けられるが、ものを入れることも取り出すことも出来ない。<br>展示などに使ってはどうか。     | 

#### ホッパーなどを使用する際の注意点

チェストにホッパーなどをつけた場合、チェストがPublicの状態だとうまく作動しなことが確認されています。  
手間ですがホッパーがつながっているチェストを `/cremove` して保護を解除してください。


### Hidden Armor

自分のアーマーを透明化(見えないように)できる。スキンを自慢しよう！  
コマンド`/togglearmor`でオン・オフ切り替え

### WorldEdit & WorldGuard 
リージョンに設定した範囲を保護するプラグインです。

1. 保護範囲の設定
`//wand`で範囲設定モードに入り木の斧を手にする  
保護範囲は立方体の形で設定可能  
保護範囲の対角の座標をそれぞれ右クリックと左クリック  
<img src="https://github.com/user-attachments/assets/c31e38df-aeb8-484f-a9de-c1b083791f65" width="300px"></a>  
ブロックが無い場合は下記コマンドで指定可能  
`//pos1 xxx,yyy,zzz` >> 始点の設定をする  
`//pos2 xxx,yyy,zzz` >> 終点の設定をする  
  
2. 設定した範囲にリージョンを定義  
`//region define {YOUR_REGION_NAME} {OWNERS (スペース区切りで複数選択可}`  
region は rg という省略が使える  
`//rg define ...  `
  
3. リージョン情報の確認  
`//rg info {YOUR_REGION_NAME}`  
初期設定ではオーナーとメンバー以外のプレイヤーは  
入場できるものの一切の操作が禁止されている  
<img src="https://github.com/user-attachments/assets/cf41a709-b22f-4ea5-8da3-ed436dcae695" width="300px"></a>  
4. オーナーは下記コマンドでオーナー、メンバーの追加・削除が可能  
`//rg addmember {USERNAME}`  
`//rg addowner {USERNAME}`  
`//rg removemember {USERNAME}`  
`//rg removeowner {USERNAME}`  

5. オーナーのみ下記コマンドでオーナーとメンバー以外に一部アクションを許可出来る  
`//rg flags {YOUR_REGION_NAME}`  
ひとまず1ページ目のみ設定権限を付与  
<img src="https://github.com/user-attachments/assets/9754bb02-1cee-478e-8fda-f025f5a6f995" width="300px"></a>  
6. 範囲設定モードの終了  
`/tool none`

7. 自身がオーナーのリージョンを確認  
`/rg list`


***


## 同時接続制限
現状は20人で制限をかけておりますので、入れない場合は時間を置いてから再度試してみてください。

## 利用上の注意
- 予告なしにワイプを行う可能性があります。
- 予告なしにcloseする可能性があります。
- どんな責任も負いません。
- 無法地帯です。殺されてもイライラしないようにしましょう。
- 全員が面白くなくなるようなめちゃくちゃな行為を行う方はBANする可能性があります。節度をもってお願いします。

***

## 限界集落 事件簿 & 活動日誌

### 21/7/27

- 限界集落誕生。
- Arimuri 農業と酪農に注力。鶏を増やしすぎてしまい早速サーバーに高負荷。

### 21/7/28

- mitsushige 多摩市、及び聖蹟桜ヶ丘を制定。さらには多摩市役所も建立。

### 21/7/29

- oimoya及びtkm999で天空都市「千葉県」を制定。芋の栽培などに注力。
- mitsuhige、ベットを快く譲ってくれたolutaveに改めて感謝の意を表明する。
- SUKEROKU_ 多摩市周辺に「鳥貴族調布店」を開店するも、大量の鶏を使用してしまいクレームに発展。自粛営業を強いられる。

### 21/7/30

- 日中、daijindaijinなる好戦的プレイヤーが登場、mitsushigeが犠牲となる。血で血を洗う抗争に発展し、mitsushigeは市民に対して多摩市の治安低下を周知。
- 聖蹟桜が丘はウォータスライダーとなってしまい、一時的に箕面市（スパワールド所在地）になる。
- daijindaijinが多摩市役所の横に要塞の建築を始める。
- daijindaijin、こんなに無慈悲な行いをするものは一体誰なのかという憶測が[discord](https://discord.gg/6XbCyRF)上で議論される。mitsushigeの愛犬が「大臣」という名前であることからdaijindaijinは必ず身内である。
- daijindaijinがこわくてこわくて仕方がなくなったmitsushige、多摩市役所を捨てて行方をくらます。自分の座標は一切誰にも伝えず隠居生活へ。

### 21/7/31

- 未明 mitsushigeというターゲットを見失ったdaijindaijin、中立を保っていたvowwowwowが住むアラバマ州を急襲。天空タワー「かりん塔」に繋がる水流エレベーターを破壊。しかし、vowwowwowと姉妹都市提携を結んでいた千葉県在住、千葉県警勤務のtkm999が報復、daijindaijinから武器を奪うことに成功。
- 武器を奪われたdaijindaijinは腹いせに多摩市近郊の山からにマグマを投下、関係のないTSUNEDAの邸宅「TSUNEDA NICE HOUSE」がマグマの餌食に。
- この火災には実はもうひとりの被害者がいる。TSUNEDAの小学三年生のリアル妹、honokayukaである。hokayukaはTSUNEDA NICE HOUSEの隣に自分の力で住居を構え、兄妹で仲睦まじく暮らしていたが、honokayukaの家までマグマに飲まれてしまった。daijindaijinの暴走はついに純粋な小学三年生にまで及んでしまったと限界集落住民は激しく落胆。
チャットのログには  
<a href="https://user-images.githubusercontent.com/4445606/129149956-5b2ecff5-dd51-43b4-9300-06bc22e95c79.jpg"><img src="https://user-images.githubusercontent.com/4445606/129149956-5b2ecff5-dd51-43b4-9300-06bc22e95c79.jpg" width="500px"></a>  
といういたましいメッセージが残されていたのだった。

- とにかくすべて限界集落住民に平等に優しかったTSUNEDA。「ナイスポイント(NP)」という独自の空想通貨を発行し、限界集落の発展につながる行いをしたものにはナイスポイントを付与し、引き換えに物資を与えていた。ナイスポイント交換所が壊れてしまった今、限界集落ではナイスポイントの価値が暴落してしまった。
- daijindaijinは暴力的で荒らし的ではあるが、すべての建築を破壊するなどの一線を超えることはしないようである。ゲーム自体を壊すことはしない。
- サーバー内ではdaijindaijinの正体が噂されている。もしかしたら安藤つ良しかもしれない...。
- 昼過ぎに緊急速報を受信。安藤つ良しが[自身の配信](https://www.twitch.tv/tsuyoshi_ando/)の中でdaijindaijinの後継者を募っているとの報。
- 同時にdaijindaijinという名前の別のスキンのキャラクターが出現。通称「daijindaijin 2nd」
- mitsushigeが自身の隠居スペースを「マダガスカル」と命名。
- 20時 多摩市のヒルトップに「TAMA CITY」の巨大看板建設完了。多摩市の存在を限界集落にアピール。  
<a href="https://user-images.githubusercontent.com/4445606/129151431-6cd692de-8673-462f-89ad-d243d254d011.png"><img src="https://user-images.githubusercontent.com/4445606/129151431-6cd692de-8673-462f-89ad-d243d254d011.png" width="500px"></a>  
- daijindaijin 2ndが限界集落の視察を完了。本腰を入れて暴れ始める。多摩市周辺はマグマの海に。大変なことになってしまった。

### 21/8/1

- [discord](https://discord.gg/6XbCyRF)にてdaijindaijin 2ndはちょっとやりすぎではないかという議論がなされ、kick or notで議論されるがもうしばらく様子は見ることに。daijindaijin 2ndはおそらくこのやり取りをみており、急に息をひそめる。
- mitsushige 「マダガスカル」を「北海道」に改名。
- daijindaijinは安藤つ良しでは無いことが本人の証言で判明。IPの入力方法がわからず、限界集落へは一度も足を踏み入れたことがないとのこと。
- 安藤つ良し、実の娘にマイクラを買い与え、限界集落で社会勉強をさせようとするも「そんなもんいらない。スマブラがほしい」と拒否される。
- 安藤つ良し(tsuyoshi_ando)、初の限界集落へ踏み入れる。ログイン直後にBT_INDASにダイヤモンド装備一式を与えられ早速最強に。「橋本駅」建立を宣言し、整地に注力。
- Arimuri 引き続き農業と酪農に注力。
- pet_yohin ほぼ毎日ログインするが、依然素っ裸、素手。逆に不思議である。
- mitsushige 北海道開拓にmika_midori_gumiを迎え入れ、湧き潰しを命じる。多摩本土への帰り方がわからないmika_midori_gumiはmitsushigeの奴隷が確定する。
- 千葉県とアラバマ州を結ぶ高速道路の基礎が完成するが、作業中の死亡事故が多発する。

### 21/8/3

- midorigumiの提案で北海道の地下をサーバーにいた数名で探索、廃坑や渓谷を見つけた。参加者からは「初めてまともにマルチプレイをした」など好評が寄せられた。共同での探索はサーバー内初の出来事である。
- 同時接続が増えると重くなることに不満を持った数名(mitsushige, Arimuri, SUKEROKU_, tkm999)による突然の出資によってサーバースペックが向上。午前3時の出来事である。  
<a href="https://user-images.githubusercontent.com/4445606/129151678-f8a95ebb-b3f2-4a86-83df-177567a00d63.png"><img src="https://user-images.githubusercontent.com/4445606/129151678-f8a95ebb-b3f2-4a86-83df-177567a00d63.png" width="300px"></a>  

### 21/8/5

- 高速道路に感動したTSUNEDAが作者のtkm999にダイヤを5個贈呈する。TSUNEDAナイスポイント(NP)の復活である。

### 21/8/16

- SUKEROKU 警察官になる。

### 21/8/20

- 21/8/19にtsuyosi_ando、TSUNEDA、tkm999の三人でスライムチャンクと思われるチャンクを露天掘りするも1つ隣のチャンクがスライムチャンクであることが発覚。露天掘りのやり直しを余儀なくされる。


### 21/8/22

- 万太郎ことqbler53chが長いゲーム人生で初めてマイクラをプレイ。病的とも言える几帳面さでブロック一つの乱れすら我慢できず一帯を視察&整備。15時間ノンストップでプレイ。

### 21/8/28

- HOTEL YAZAWAをTAMA CITYに建設開始。株式会社多摩建設による施工。福利厚生充実。

### 22/5/4

- マップをリセット。シーズン2がスタートした
- 今回のシーズンでは自動化の作業が禁止されている。しかし中には違法で自動化を行うものも現れるかもしれない。いつの世だって、違法な行為は隠れて行われるものなのだ。
