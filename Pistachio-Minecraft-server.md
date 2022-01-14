## 限界集落 on Minecraft
ピスタチオゲーム部の自前マイクラサーバー「限界集落」へのご案内です。  
どなたでもご自由に入って遊んでいただければとおもいます。

プラグインが入っており、java版と統合版(BE) のクロスプレイが可能です。  
PC、PS、Switch、スマホと隔たりなく遊ぶことができます。

web上で限界集落を見る >> https://mc.pistachiostudio.net/dynmap/


## Java版の方へのお願い
このサーバーは統合版(BE)の人もいますので、<u>チートはもちろん、個別のMODや拡張は使用しないでください。</u>
平等にみんなで遊びましょう！


## Server login info
```
Version: 1.18.1
Name: なんでもOK
サーバーアドレス: mc.pistachiostudio.net
Port: 19132
```
※Portの設定は統合版(BE)のみです。  
※日本時間の毎朝8時にサーバーを再起動しています。10分程度で再度接続できるようになります。


## 導入済プラグイン
- Spigot >> https://www.spigotmc.org/wiki/buildtools/
- GeyserMC >> https://geysermc.org/
- Floodgate >> https://github.com/GeyserMC/Floodgate/tree/master
- LWC Extended >> https://www.spigotmc.org/resources/lwc-extended.69551/
- Dynmap >> https://github.com/webbukkit/dynmap


### Dynmap
Dynmap は Minecraft のマップをweb上に表示するためのプラグインです。  
以下のリンクから Pistachio Minecraft server のマップをブラウザで確認したりチャットを打つこともできます。

Dynmap を表示する >> https://mc.pistachiostudio.net/dynmap/

※ブラウザ右にカーソルを持っていくとメニューが出ます。  
<a href="https://user-images.githubusercontent.com/4445606/129510965-c43ce3eb-3f29-418e-a50e-3a86a90d4bc3.png"><img src="https://user-images.githubusercontent.com/4445606/129510965-c43ce3eb-3f29-418e-a50e-3a86a90d4bc3.png" width="300px"></a>


#### dynmap よく使うコマンド集
- `/dynmap hide` >> 自分をマップ上から非表示にする
- `/dynmap show` >> 自分をマップ上に表示する

#### embed
Webページなどにこのマップを埋め込みたい場合は下記のコードを使用してください。
```
<iframe src="https://mc.pistachiostudio.net/dynmap/" width="100%" height="好きな高さ"><p>Your browser does not support iframes.</p></iframe>
```
widthとheightは好きな値(100%や500pxなど)に設定してください。

### LWC Extended
このプラグインはチェスト、ドア、かまどなどを保護できるようにするプラグインです。  
参考: https://minecraft.server-memo.net/lwc/#LWC-4

チェストなどのいつくかのブロックはデフォルトで **Public** 保護されます。  
(21/7/30 デフォルトの処理を Private から Public へ変更しました)

#### 保護モードの種類
- `Public` >> 誰でも開けられるが、作成者以外は壊すことはできない。
- `Private` >> 作成者のみが開けたり壊したりできる。
- `Lock(password)` >> Passを設定し、正しいPassを入力したプレイヤーのみ開けることができる。<u>※ただし壊すことができるのは作成者のみ。</u>
- `保護なし` >> 保護一切なし。だれでも開けたり壊したりできる。

保護モードを変更したい場合は `/cremove` を使って一旦保護を解除する必要があります。
その後適用したい保護モードのコマンドを実行すればOKです。

#### よく使うLWC Extendedコマンド集
- `/cremove` >> 保護を外す
- `/cprivate` >> 自分だけが開けられる & 壊されないプライベート状態にする
- `/cpublic` >> 誰でも開けられるが、破壊はされないようにする
- `/cpassword hogehoge` >> Password `hogehoge` を設定する
- `/cunlock hogehoge` >> パスワード保護されたオブジェクトにパスワード `hogehoge` の入力を試みる
- `/cinfo` >> だれの所有物でどのような保護がかかっているかを調べる

#### ホッパーなどを使用する際の注意点
チェストにホッパーなどをつけた場合、チェストがPublicの状態だとうまく作動しなことが確認されています。  
手間ですがホッパーがつながっているチェストを `/cremove` して保護を解除してください。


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


## 同時接続制限
現状は20人で制限をかけておりますので、入れない場合は時間を置いてから再度試してみてください。  
今後建築などが増えてきた場合、サーバーのスペック不足になる可能性があります。  
重くなってきたらDiscordで報告いただけるとありがたいです。  


## 既知の問題
- 動物やゾンビが一箇所に密集すると統合版(BE)から先に重くなり、プレイが厳しくなってくる。  
　⇒節度を持ってお願いします。サーバーに影響が出てきたらすみませんが燃やします。


## TO DO(やるかはわからん)
#### High
- [ ] 権限管理 (`/dmarker`など)
- [ ] BE版のスキン適用
#### Mid
- [ ] ログイン前のチャット表示 ChatReplay導入 (参考: https://seesaawiki.jp/perominecraft/d/ChatReplay)
- [ ] 初期リスでの サーバー説明
- [ ] 再起動10分前くらいにチャットでアナウンスを表示「10分後サーバーが自動再起動されます」のような文言
#### Low
- [ ] 拠点の保護機能
- [ ] Discordでの現在オンラインのプレイヤー数表示 (参考: https://github.com/ZixeSea/ServerStats)

#### Done
- [x] dynmap の https 化
- [x] サーバーアイコンの設定
- [x] サブドメインが可能か確認
- [x] サーバーの定期再起動設定: 毎朝8時
- [x] ~~tkm999からOP権限を剥奪~~
  - [x] 権限レベルを変更 4 -> 3
- [x] ドアやチェストの保護機能
- [x] 全員寝なくても過半数が寝たら朝になるように設定変更

spigot の設定 https://e-craft.io/bukkit/setting/spigot-yml/


## 利用上の注意
- 予告なしにワイプを行う可能性があります。
- 予告なしにcloseする可能性があります。
- どんな責任も負いません。
- 無法地帯です。殺されてもイライラしないようにしましょう。
- 全員が面白くなくなるようなめちゃくちゃな行為を行う方はBANする可能性があります。節度をもってお願いします。

## お願い
金銭的サポート大変ありがたいです。サーバー代として使用させていただきます。  
[https://paypal.me/pools/c/8BxJyDQ987](https://paypal.me/pools/c/8BxJyDQ987)