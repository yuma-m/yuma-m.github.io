+++
title = "MoQROS: ROS メッセージを Media over QUIC で配信するライブラリ"
date = 2026-12-12T00:00:00+09:00
publishDate = 2026-12-11T00:00:00+09:00
categories = [ "Tech" ]
tags = [ "MoQ", "ROS 2", "Rust", "WebRTC" ]
+++

この記事は [Media over QUIC Advent Calendar 2026](https://qiita.com/advent-calendar/2026/moq) の12日目の記事です。

ロボットのカメラ映像やセンサーデータを Media over QUIC (MoQ) で配信する Rust 製ライブラリ、
[MoQROS](https://github.com/yuma-m/moqros) を紹介します。
ロボットでのストリーミングのユースケースや既存技術との比較、ROS と MoQ のデータ構造をどう対応させたかなど、
作りながら考えたことをまとめてみます。

<!--more-->

![MoQROS Logo](https://github.com/yuma-m/moqros/raw/main/images/logo.png)

ロゴから分かるように「マクロス」から名付けています。

## ロボットにおけるメディア・データストリーミング

ロボットの世界では、映像やデータをネットワーク越しに送りたい場面が結構あります。

- **遠隔監視**: 現場のロボットのカメラ映像を、オフィスなどの遠隔地から見たい
- **遠隔操作**: 映像を見ながら、ブラウザやコントローラからロボットに指令を送りたい
- **フリート管理**: 多数のロボットの状態を、ひとつのダッシュボードでまとめて見たい
- **データ収集**: 映像やセンサーデータをクラウドに送って、トラブルシューティングや学習に使いたい
- **シミュレーション連携**: クラウド上のシミュレーターの映像を手元で確認したい

送りたいのは映像だけではありません。オドメトリや IMU、LiDAR、診断情報といったデータも、映像と一緒に流したくなります。
さらにテレオペでは、ロボットから送るだけでなく、オペレータからロボットへの逆方向の通信も必要です。

一方で、ロボット開発の現場では、認識や制御、ナビゲーションといったロボットのコア機能の開発に多くの時間が取られ、
遠隔監視や遠隔操作の仕組みの開発は後回しにされがちです。
また、ロボットエンジニアは ROS や組込み、制御には詳しくても、
映像のエンコードやストリーミング、ウェブやクラウドには詳しくないことも多く、
遅延や品質、スケーラビリティ、ネットワーク、セキュリティなどで苦労することもよくあります。

## 既存技術とその課題

まず、ロボット畑ではない方向けに簡単に説明しておくと、
ROS (Robot Operating System) は、ロボットソフトウェア開発で広く使われているミドルウェアとツール群で、現在は ROS 2 が主流です。
ROS ではロボットのソフトウェアを「ノード」と呼ばれる単位に分け、ノード同士は「トピック」を介した Pub/Sub でデータをやり取りします。
たとえばカメラのノードが `/camera/image_raw` というトピックに画像を publish し、認識や表示のノードがそれを subscribe する、といった形です。
トピックに流れるデータには「メッセージ型」が決まっていて、画像なら `sensor_msgs/msg/Image`、
オドメトリ (ロボットの位置と速度の推定値) なら `nav_msgs/msg/Odometry` のように、スキーマがあらかじめ定義されています。
多くのメッセージには、データの取得時刻 (`header.stamp`) や座標系の名前 (`header.frame_id`) を持つ `header` も含まれます。

ROS 2 では、ノード間の通信にデフォルトで DDS が使われています。
DDS はロボット内や同じ LAN の中での通信には便利ですが、NAT やインターネット越しの通信はあまり想定されていません。
また、映像を効率よく送るには、エンコードの仕組みを組み合わせる必要もあります。

ロボット映像の遠隔配信でよく使われているのが **WebRTC** です。
ROS のカメラ映像を WebRTC で送る構成は定番で、私も開発に携わってきました。
低遅延でブラウザでもそのまま見られる一方で、次のような大変さもあります。

- ネットワーク環境によって TURN サーバーを用意する必要がある
- ロボット側の帯域が限られていることも多く、複数人で視聴する場合などには SFU が必要になる
- ロボット開発でよく使われる C++ の場合、基本的には libwebrtc を使う必要があり、ビルドやアップデートへの追従が大変

他に使われているプロトコルとしては、**RTSP** や **HLS** などもありますが、
低遅延や双方向通信の実現、センサーデータの取り扱いなどの課題があります。

一方、ROS のエコシステムの中にも、ブラウザやリモートとつなぐ仕組みはあります。

- **Foxglove**: 手軽にブラウザで可視化できるが、基本的には WebSocket ベース (2026年に WebRTC SFU を使った[リモートアクセス](https://foxglove.dev/blog/remote-access-is-generally-available)が GA)
- **Zenoh** (rmw_zenoh や zenoh-bridge-ros2dds): インターネット越しの Pub/Sub は得意だが、映像のエンコードやブラウザでの再生は守備範囲外

**MoQ** (Media over QUIC) は、こうした課題にうまくはまりそうな技術です。
MoQ は、QUIC という UDP ベースの新しいトランスポート (HTTP/3 の土台) の上に作られた、メディアストリーミングのためのプロトコルで、
配信者はリレーにデータを publish し、視聴者はリレーから subscribe します。
上記のような既存の技術の課題をまとめて解決しようとしていて、
WebRTC のような低遅延と、HLS + CDN のようなスケールの両立を目指しています。

- リレーサーバーが Pub/Sub の fan-out をしてくれるので、1台のロボットの映像を多数の視聴者に配れる
- ブラウザは WebTransport でリレーに接続でき、シグナリングや TURN のようなサーバーは不要で、用意するのはリレーだけで済む
- 再生には WebCodecs を使う JavaScript のプレイヤー (`@moq/watch` など) を使う
- 映像も任意のデータも、 track / group / object という同じモデルで扱える

## 自分のバックグラウンドと開発の経緯

詳しくは[前回の記事](/post/2026/10/09/moqros/)に書きましたが、要点だけ。

- もともとはロボット開発のソフトウェアエンジニア
- この6〜7年、仕事で WebRTC をよく扱っている
- 結果として、ロボティクス x クラウド x メディアストリーミングという、ちょっと特殊な専門領域にたどり着いた

特に 2025年、2026年に [RTC.on](https://rtcon.swmansion.com/) というポーランドで開かれたストリーミングのカンファレンスに参加し、
MoQ の標準化やライブラリ開発に携わるエンジニアと直接話して多くの刺激を受けたのが強いモチベーションになりました。

MoQ のエコシステムを眺めていると、配信のデモやライブラリは次々と出てくるものの、
ROS と手軽につなげるものは見当たりませんでした。
一方、ロボティクスの実ユースケースはすでに出てきており、ロボットや船舶などで MoQ が使われているようです。

そこで、目指したのは、ストリーミングやウェブの知識がなくても、
ROS のトピックを指定するだけで映像やデータを MoQ でストリーミングできる仕組みを作ることです。
ロボットエンジニアがコア機能の開発に集中しつつ、
WebRTC の複雑な世界に足を踏み入れずとも遠隔監視・遠隔操作の仕組みを手軽に使えるようにしたい、というのが狙いです。
言語としては、MoQ のライブラリが多いのと、自分の勉強も兼ねて Rust を採用することにしました。

とはいえ、平日夜や週末の限られた時間で、ゼロから実装するのはなかなか大変です。
まずは動くものをと思い、MoQROS はほぼ Vibe Coding で開発しています。
設計の方針を決めて AI に実装させ、2026年10月頃から約1ヶ月で作りたかったものを形にできました。
余談ですが [moq.dev](https://moq.dev/) の Luke も一部のライブラリは Vibe Coding だぜ、なんて話していました。

## 主な機能

MoQROS は、ライブラリの [`moqros`](https://crates.io/crates/moqros) と、
ROS 2 のブリッジノードを提供する [`moqros-cli`](https://crates.io/crates/moqros-cli) の2つの crate で構成されています。

```
 ROS 2 topic ──► moqros-pub ──► moq-relay ──► browser (examples/web: videos + data)
 Image / any msg       hang         QUIC/WebTransport    └──► moqros-sub ──► ROS 2 topic
```

### 映像の配信

`sensor_msgs/Image` や `sensor_msgs/CompressedImage` のトピックを受け取り、
I420 に変換してから VP8 や AV1 などでエンコードし、MoQ のリレーサーバーに配信します。
配信フォーマットには [hang](https://docs.rs/hang) を使っているので、
公式の [`@moq/watch`](https://www.npmjs.com/package/@moq/watch) Web コンポーネントでブラウザ再生できます。
ビルドが必要ですが、GPU がある環境では GStreamer 経由で VA-API (Intel / AMD) や NVENC (NVIDIA) のハードウェアエンコーダを使えます。

そのほか、映像まわりでは次のような機能もあります。

- **サイマルキャスト**: `--rendition 360p@500000` のように、小さい解像度の映像も同時に配信し、受信側が `--max-height` で選べる
- **実行時のビットレート変更**: `ros2 param set /moqros_pub bitrate 500000` で、配信を止めずにビットレートを変えられる

### 任意のメッセージ型の配信

画像以外のトピックは、hang のデータトラックとして配信できます。
`format=json` なら1メッセージが1つの JSON ドキュメントになるので、ブラウザからそのまま読めます。
`format=cdr` なら ROS のシリアライズ形式 (CDR) のまま、変換せずに流します。

以下のようなコマンド1つで複数の ROS メッセージを MoQ で配信できます。

```sh
moqros-pub --url http://localhost:4443/anon \
  --topic /camera/image_raw \
  --topic /odom,format=json \
  --topic /scan,format=cdr
```

### MoQ から ROS へ

逆方向にも対応しています。`moqros-sub` は MoQ のブロードキャストを受信し、映像ならデコードして、ROS 2 のトピックとして配信します。
また、双方向の送受信を1つのノードで行う `moqros-bridge` もあります。

### すぐに試せる

Docker さえあれば、ROS 2 の環境がなくても試せます。

```sh
git clone https://github.com/yuma-m/moqros.git
cd moqros
docker compose -f docker/compose.yml up --build
```

コンテナが立ち上がったら、Chromium 系のブラウザか Firefox で `http://localhost:8080` を開くと、MoQ で配信された2つの映像と2つのデータトピックが表示されます。

![Web ビューア](https://github.com/yuma-m/moqros/raw/main/images/viewer.jpg)

また、ブラウザからシミュレーション上のロボットをカメラ映像を見ながら操作できる、テレオペのデモも用意しています。

{{< video src="/videos/moqros_teleop.mp4" title="ブラウザからシミュレーション上のロボットを操作するテレオペのデモ" >}}

デフォルトでは MoQ リレーはローカルで起動しますが、
[Cloudflare の MoQ リレー (2026年12月現在ベータ)](https://developers.cloudflare.com/moq/) などのサービスを利用すれば、
インターネット越しのストリーミングやスケーラブルなデプロイも手軽に試せます。

## 実装上のポイント

### ROS と MoQ のデータ構造の対応

まずは、MoQ を知らない方向けに、MoQ のデータ構造をざっくり説明します。

- **Namespace (moq-lite[^moq-lite] では Broadcast)**: 配信の単位。名前 (パス) でアナウンスされ、視聴者は名前を指定して購読する
- **Track**: 映像やデータなどの個々のストリーム
- **Group**: track の中の、単独で読み始められるまとまり。映像なら、キーフレームから次のキーフレームの手前まで。moq-lite では group はそれぞれ独立した QUIC ストリームで送られる
- **Object (moq-lite では Frame)**: group の中の個々のデータ。映像なら1フレーム
- **Catalog**: どんな track があるかを記述した JSON。catalog 自体も `catalog.json` という名前の track として配信されるので、解像度が変わったときなども配信中に更新できる

MoQROS では、catalog やサイマルキャストの track をまとめて扱えるよう、ROS の1トピックを1つの broadcast に対応させています。

```
ROS topic /camera/image_raw  ──►  broadcast "camera/image_raw"
                                   ├─ catalog.json  (codec, resolution, bitrate, moqros section)
                                   ├─ track "video"        (full size)
                                   └─ track "video_360p"   (simulcast rendition)

ROS topic /odom              ──►  broadcast "odom"
                                   ├─ catalog.json  (json / binary, rosType, mode)
                                   └─ track "data"
```

データトラックには2つのモードがあります。

- **snapshot** (デフォルト): 1メッセージを1つの group にする。受信側は遅れたら最新の group に飛ぶので、古いメッセージは捨てて最新の値を表示する。オドメトリやバッテリー残量のような、最新の値だけが大事なデータ向け
- **stream**: メッセージを1つの group に順番に詰めていく (上限に達したら次の group に切り替わる)。1つの group の中では順番どおり確実に届くので、ログやコマンドのように、順序が大事なデータ向け。途中から参加した視聴者は、その group の先頭からまとめて受け取る

### Catalog で ROS のメタデータを扱う

受信側で ROS のトピックとして復元するには、メッセージの型やタイムスタンプなど、ROS 固有の情報も必要です。
これらは catalog で運ぶようにしました。

- **メッセージ型**: データトラックの catalog に `rosType` (例: `nav_msgs/msg/Odometry`) を入れておくことで、`moqros-sub` は型を指定しなくても正しい型でトピックを作れる
- **タイムスタンプ**: hang の frame のタイムスタンプはウォールクロックではなく、MoQROS では broadcast ごとに0から始めている。そこで catalog に「タイムスタンプ0が ROS 時間で何時か」を入れておき、映像の受信側が、元の `header.stamp` (シミュレーション時間も含めて) を復元できるようにしている。ウォールクロックの場合は hang の `clock` にも入れている
- **frame_id**: 映像の座標系の名前 (`header.frame_id`) も catalog で運ぶ (データトラックはメッセージ自体に header が含まれている)

### ネットワーク構成

典型的な構成は次のようになります。

```
       robot (ROS 2)                    relay                    viewers

 +--------------------------+        +-------------+        +--------------------+
 | /camera  -->             |--QUIC->|  moq-relay  |--QUIC->| browser            |
 |           moqros-bridge  |        |     or      |        |  (@moq/watch)      |
 | /cmd_vel <--             |<-QUIC--| Cloudflare  |<-QUIC--|  + teleop pad      |
 +--------------------------+        +-------------+        +--------------------+
                                            |
                                            +-----QUIC----> remote ROS 2
                                                            (moqros-sub)
```

ロボットからリレーへは外向きの接続だけなので、ロボット側にポートを開けたり、
WebRTC のように NAT 越えを気にしたりする必要がありません。
ただし QUIC は UDP を使うので、UDP が塞がれているコーポレートファイアウォール等では注意が必要です
(moq.dev の実装には WebSocket へのフォールバックもあります)。

視聴者が何人増えても、ロボットからの送信は1本のままです。
さらに、リレーは誰かが購読している track だけを上流から取得するので、
誰も見ていないサイマルキャストのレンディションがロボットの上り帯域を使うこともありません。

## 今後の展望

MoQ もまだ発展途上で、仕様もライブラリもどんどん変わっていきます。
MoQROS も主要なアップデートには追従しつつ、次のような機能を追加していきたいと考えています。

- **点群・深度画像**: `PointCloud2` や深度画像を、帯域を抑えて配信する
- **ウェブアプリの拡張**: ゲームパッド対応など、ブラウザからの操作をもっと便利に
- **配信品質の向上**: ロボットからリレーまでの QUIC 接続の輻輳状況から、送信ビットレートを自動で調整する

## さいごに

MoQROS は、ロボットの映像やデータを MoQ で配信するためのライブラリです。
WebRTC で苦労してきた部分の多くを、MoQ のリレーと Pub/Sub のモデルがシンプルにしてくれると感じています
(ただし自前で実装すべき点も多いです)。

Docker があればすぐに試せるので、ロボットの映像を MoQ で配信してみたい方は、ぜひ触ってみてください。
フィードバックやリクエストがあれば [GitHub](https://github.com/yuma-m/moqros) での Issue や PR も大歓迎です！

ちなみに、この記事の多くも AI で書いています。なにかと便利ですが、コードと同様にレビュー(校正)に時間がかかりますね。

[^moq-lite]: MoQ のプロトコルには、IETF の MoQ ワーキンググループで標準化が進められている MoQ Transport (MoQT) と、
    moq.dev の Luke が提案している、よりシンプルな [moq-lite](https://datatracker.ietf.org/doc/draft-lcurley-moq-lite/) があります (どちらもまだ draft です)。
    この記事のデータ構造の説明は MoQT の用語をベースに、moq-lite での呼び方を併記しています。
    映像やカタログのフォーマットも同様で、MoQROS が使っている hang は moq.dev のフォーマットです。
    MoQROS は moq.dev の Rust 実装 (moq-net) を使っていて、接続時にリレーとプロトコルを交渉します。
    `moq-relay` とは moq-lite で、Cloudflare のリレーのような MoQT のリレーとは MoQT (Cloudflare では draft-18 でテスト済み) で通信します。
