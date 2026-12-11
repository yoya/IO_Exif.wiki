[[Home]] > [[Exif 形式|Format]]

# Exif 形式

JPEG などに入っている Exif (撮影情報) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_Exif で読みたい人は「レベル 3」から読んでください。
IO_Exif での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

Exif の中は TIFF の形 (ヘッダ、IFD、タグ) です。TIFF そのものの説明は [IO_TIFF の TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format) に任せ、ここでは Exif に固有のところを詳しく書きます。
JPEG の中での置き場所 (APP1) は [IO_JPEG の JPEG 形式](https://github.com/yoya/IO_JPEG/wiki/Format) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | 写真の撮影情報を見たことがある人 | Exif とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダ、バイト順、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | IFD のエントリ、型、IFD の種類、主なタグ |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、版の違い、MakerNote、落とし穴、安全、道具 |

例に使う `photo.jpg` は、ImageMagick で作った 16x16 の灰色の JPEG に、exiftool でリトルエンディアンの Exif (Make, Model, Orientation, DateTimeOriginal, GPS の緯度経度、8x8 のサムネイル) を書き込んだもの (767 バイト) です。
`photo.exif` は、その APP1 の中身 (`Exif\0\0` から、602 バイト) を切り出したものです。

# レベル 1: 入門

## Exif とは

Exif (Exchangeable image file format) は、デジタルカメラが撮った画像に、カメラの機種、撮影日時、露出、向き、位置などを書き込む規格です。
最初の版 1.0 は 1995 年 10 月に出ました。今は CIPA (カメラ映像機器工業会) と JEITA (電子情報技術産業協会) が共同で、CIPA DC-008 / JEITA CP-3451 として改訂しています。

| 版 | 年 | 主な追加 |
|---|---|---|
| 1.0 | 1995 | 最初の版 |
| 2.0 | 1997 | sRGB、GPS、圧縮サムネイル |
| 2.2 | 2002 | 印刷向けのタグ (ExifPrint) |
| 2.3 | 2010 | 感度、レンズ、本体のシリアル番号などのタグ |
| 2.31 | 2016 | 時差 (OffsetTime) のタグなど |
| 2.32 | 2019 | |
| 3.0 | 2023 | UTF-8 の型 |
| 3.1 | 2026 | |

2.32 以降の中身は、このページでは 3.0 の UTF-8 の型のほかは確かめていません。

Exif の情報は JPEG の APP1 に入るのがいちばん多く、ほかに TIFF、HEIF (`Exif` アイテム)、PNG (`eXIf` チャンク)、WebP (`EXIF` チャンク) にも入ります。

## 全体の形

JPEG では、SOI の直後の APP1 に、識別子 `Exif\0\0` と、TIFF と同じ形のデータが入ります。

![JPEG の中の Exif の全体像](https://raw.githubusercontent.com/wiki/yoya/IO_Exif/images/exif-overview.svg)

1. **TIFF ヘッダ**: バイト順と、最初の IFD の位置。
2. **IFD0**: 主画像の情報 (機種、向き、解像度など)。Exif IFD と GPS IFD の位置もここに入る。
3. **Exif IFD**: 撮影の情報 (日時、露出、レンズなど)。
4. **GPS IFD**: 位置の情報。
5. **IFD1**: サムネイルの情報。サムネイルの JPEG もこの APP1 の中に入る。

IFD (Image File Directory) は「タグ番号と値」の表です。

# レベル 2: 基礎

## 位置は TIFF ヘッダから数える

Exif の中の位置 (IFD の位置、値の位置、サムネイルの位置) は、すべて TIFF ヘッダの先頭 (`II` か `MM` の位置) から数えます。
APP1 の中では識別子 `Exif\0\0` の 6 バイトの後ろが 0 です。

## バイト順は 2 通り

TIFF ヘッダの先頭 2 バイトでバイト順が決まり、その後の数はすべてそれに従います。

| 先頭 | バイト順 | 42 の書き方 |
|---|---|---|
| `49 49` (`II`) | リトルエンディアン (下位バイトが先) | `2a 00` |
| `4d 4d` (`MM`) | ビッグエンディアン (上位バイトが先) | `00 2a` |

JPEG のマーカーの長さはビッグエンディアンですが、Exif の中はこのバイト順に従います。機種によってどちらも使われています。

## 実際のバイト列

`photo.exif` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 4578 6966 0000 4949 2a00 0800 0000 0900  Exif..II*.......
00000010: 0f01 0200 0800 0000 7a00 0000 1001 0200  ........z.......
00000020: 0800 0000 8200 0000 1201 0300 0100 0000  ................
00000030: 0600 0000 1a01 0500 0100 0000 8a00 0000  ................
```

- `Exif\0\0` の後の `49 49` が `II` (リトルエンディアン)、`2a 00` が 42、`08 00 00 00` が最初の IFD の位置 8 です。
- 位置 8 (ファイルでは 14 バイト目) の `09 00` が IFD0 のタグの数 9 です。
- その後の 12 バイトずつがタグです。`0f 01` (0x010F, Make) は型 `02 00` (ASCII)、個数 8、値の位置 `7a 00 00 00` (122) です。
- `12 01` (0x0112, Orientation) は型 `03 00` (SHORT)、個数 1 で、値 6 がエントリの中に直接入っています。

## IO_Exif で見る

`sample/exifdump.php` は IFD ごとにタグを表示します。`-n` でタグ名を付けます ([[利用方|Usage]] の「exifdump.php」)。

```
% php sample/exifdump.php -n -f photo.exif
IFD:0th
    BaseOffset:14 BaseSize:110
    ExtendOffset:128 ExtendSize:32
    TagTable:(count=9)
        0x010F(Make): Type:ASCII Count:8 Offset:122 Data:Example
        0x0110(Model): Type:ASCII Count:8 Offset:130 Data:Camera1
        0x0112(Orientation): Type:SHORT Count:1 Data: [0]6
        0x011A(XResolution): Type:RATIONAL Count:1 Offset:138 Data: [0]1/1=1
        0x011B(YResolution): Type:RATIONAL Count:1 Offset:146 Data: [0]1/1=1
        0x0128(ResolutionUnit): Type:SHORT Count:1 Data: [0]1
        0x0213(YCbCrPositioning): Type:SHORT Count:1 Data: [0]1
        0x8769(Exif IFD Pointer): Type:LONG Count:1 Offset:154
        0x8825(GPSInfo IFD Pointer): Type:LONG Count:1 Offset:228
IFD:Exif
    BaseOffset:160 BaseSize:50
(以下略)
```

ASCII の値は末尾の NUL もそのまま出力されます (ここでは表示していません)。
`BaseOffset` と `ExtendOffset` は `Exif\0\0` を含むデータの先頭から、`Offset` は TIFF ヘッダからの位置なので、6 だけずれています ([[設計|Design]] の「位置の基準」)。

# レベル 3: 詳細

## TIFF ヘッダと IFD

![TIFF ヘッダ、IFD、12 バイトのエントリ](https://raw.githubusercontent.com/wiki/yoya/IO_Exif/images/exif-ifd.svg)

TIFF ヘッダ (8 バイト):

| 位置 | 大きさ | 内容 | IO_Exif のキー |
|---|---|---|---|
| 0 | 2 | バイト順 `II` / `MM` | `byteOrder` |
| 2 | 2 | 42 (0x002A) | (確かめるだけ) |
| 4 | 4 | IFD0 の位置 | (IFD0 の `baseOffset` になる) |

IFD:

| 位置 | 大きさ | 内容 | IO_Exif |
|---|---|---|---|
| 0 | 2 | エントリの数 (n) | `tagTable` の要素数 |
| 2 | 12 × n | エントリ (下の表) | `tagTable` (タグ番号 → `IO_Exif_Tag`) |
| 2+12n | 4 | 次の IFD の位置 (無ければ 0) | IFD0 の次だけ `1th` として読む |

エントリは、タグ番号の小さい順に並べることになっています。

## エントリ (12 バイト)

| 位置 | 大きさ | 内容 | IO_Exif_Tag のプロパティ |
|---|---|---|---|
| 0 | 2 | タグ番号 | (`tagTable` のキー) |
| 2 | 2 | 型 (下の表) | `type` |
| 4 | 4 | 個数 (バイト数ではなく値の数) | `count` |
| 8 | 4 | 値 (4 バイト以内のとき、左詰め) か、値の位置 | 値の位置なら `offset`。値は `data` |

値の大きさは「型の大きさ × 個数」です。4 バイト以内ならエントリの中に左詰めで入れ、それを超えるときは IFD の外に置いてその位置を入れます。
たとえば ビッグエンディアンで SHORT の 1 は `00 01 00 00` です。

## 型

| 番号 | 名前 | 大きさ | 内容 | IO_Exif の `data` |
|---|---|---|---|---|
| 1 | BYTE | 1 | 符号なし 8 ビット | 数の配列 |
| 2 | ASCII | 1 | 7 ビット ASCII の文字。NUL で終わる | バイト列 (NUL を含む) |
| 3 | SHORT | 2 | 符号なし 16 ビット | 数の配列 |
| 4 | LONG | 4 | 符号なし 32 ビット | 数の配列 |
| 5 | RATIONAL | 8 | LONG の分子と分母 | `[分子, 分母]` の配列 |
| 7 | UNDEFINED | 1 | 意味はタグごとに決まる | バイト列 |
| 9 | SLONG | 4 | 符号付き 32 ビット | 数の配列 |
| 10 | SRATIONAL | 8 | SLONG の分子と分母 | `[分子, 分母]` の配列 |
| 129 | UTF-8 | 1 | UTF-8 の文字列 (Exif 3.0) | 読めない (例外) |

Exif 2.31 が使う型は上の 1〜10 の 8 種類です。TIFF 6.0 にはほかに 6 (SBYTE), 8 (SSHORT), 11 (FLOAT), 12 (DOUBLE) があり、IO_Exif はこれも読みます。

## IFD の種類とポインタのタグ

| IFD | 指すタグ | 置き場所 | IO_Exif の IFD 名 |
|---|---|---|---|
| IFD0 (0th IFD) | TIFF ヘッダ | | `0th` |
| IFD1 (1st IFD) | IFD0 の「次の IFD の位置」 | | `1th` |
| Exif IFD | 0x8769 (LONG, 1 個) | IFD0 | `Exif` |
| GPS IFD | 0x8825 (LONG, 1 個) | IFD0 | `GPSInfo` |
| Interoperability IFD | 0xA005 (LONG, 1 個) | Exif IFD | `Interoperability` |

IO_Exif は、これらのタグを見つけると指す先の IFD も読み、`IFDs` に IFD 名で入れます。

## 主なタグ

IFD0 (TIFF と同じタグ番号):

| タグ | 名前 | 型 | 内容 |
|---|---|---|---|
| 0x010F | Make | ASCII | メーカー |
| 0x0110 | Model | ASCII | 機種 |
| 0x0112 | Orientation | SHORT | 向き (下の表) |
| 0x011A / 0x011B | XResolution / YResolution | RATIONAL | 解像度 |
| 0x0128 | ResolutionUnit | SHORT | 解像度の単位 (2: インチ, 3: センチ) |
| 0x0131 | Software | ASCII | ソフトウェア |
| 0x0132 | DateTime | ASCII | 更新日時 (`YYYY:MM:DD HH:MM:SS`) |

Exif IFD:

| タグ | 名前 | 型 | 内容 |
|---|---|---|---|
| 0x9000 | ExifVersion | UNDEFINED × 4 | 版 (`0232` なら 2.32) |
| 0x9003 | DateTimeOriginal | ASCII × 20 | 撮影日時 |
| 0x9011 | OffsetTimeOriginal | ASCII × 7 | 撮影日時の UTC からの時差 (`+09:00`) |
| 0x927C | MakerNote | UNDEFINED | メーカー独自のデータ |
| 0x9286 | UserComment | UNDEFINED | コメント。先頭 8 バイトが文字コード (`ASCII\0\0\0`, `JIS\0\0\0\0\0`, `UNICODE\0`, 全部 0 は不定) |
| 0xA001 | ColorSpace | SHORT | 1: sRGB, 0xFFFF: 未較正 |
| 0xA002 / 0xA003 | PixelXDimension / PixelYDimension | SHORT か LONG | 画像の幅・高さ |
| 0xA434 | LensModel | ASCII | レンズの型番 |

GPS IFD:

| タグ | 名前 | 型 | 内容 |
|---|---|---|---|
| 0x0000 | GPSVersionID | BYTE × 4 | GPS タグの版 |
| 0x0001 / 0x0002 | GPSLatitudeRef / GPSLatitude | ASCII × 2 / RATIONAL × 3 | `N` か `S` / 緯度の度・分・秒 |
| 0x0003 / 0x0004 | GPSLongitudeRef / GPSLongitude | ASCII × 2 / RATIONAL × 3 | `E` か `W` / 経度の度・分・秒 |
| 0x0005 / 0x0006 | GPSAltitudeRef / GPSAltitude | BYTE / RATIONAL | 海面より上か下か / 高度 (m) |
| 0x0007 | GPSTimeStamp | RATIONAL × 3 | UTC の時・分・秒 |
| 0x001D | GPSDateStamp | ASCII × 11 | UTC の日付 |

`photo.exif` の緯度は `[0]35/1=35 [1]30/1=30 [2]0/1=0` で、35 度 30 分 0 秒です。

IFD1 (サムネイル):

| タグ | 名前 | 型 | 内容 |
|---|---|---|---|
| 0x0103 | Compression | SHORT | 6 なら JPEG のサムネイル |
| 0x0201 | JPEGInterchangeFormat | LONG | サムネイルの JPEG (SOI) の位置 |
| 0x0202 | JPEGInterchangeFormatLength | LONG | サムネイルの JPEG のバイト数 |

```
IFD:1th
    BaseOffset:348 BaseSize:74
    ExtendOffset:426 ExtendSize:16
    TagTable:(count=6)
        0x0103(Compression): Type:SHORT Count:1 Data: [0]6
        0x011A(XResolution): Type:RATIONAL Count:1 Offset:420 Data: [0]72/1=72
        0x011B(YResolution): Type:RATIONAL Count:1 Offset:428 Data: [0]72/1=72
        0x0128(ResolutionUnit): Type:SHORT Count:1 Data: [0]2
        0x0201(JPEGInterchangeFormat): Type:LONG Count:1 Data: [0]436
        0x0202(JPEGInterchangeFormatLength): Type:LONG Count:1 Data: [0]159
```

サムネイルは TIFF ヘッダから 436 バイト目からの 159 バイトです。取り出す例は [[利用方|Usage]] の「サムネイルを取り出す」にあります。

## Orientation

| 値 | 0 行目 (画像データの上端) | 0 列目 (左端) | 正しく見せるには |
|---|---|---|---|
| 1 | 上 | 左 | そのまま |
| 2 | 上 | 右 | 左右反転 |
| 3 | 下 | 右 | 180 度回す |
| 4 | 下 | 左 | 上下反転 |
| 5 | 左 | 上 | 左上と右下を結ぶ線で反転 |
| 6 | 右 | 上 | 時計回りに 90 度回す |
| 7 | 右 | 下 | 右上と左下を結ぶ線で反転 |
| 8 | 左 | 下 | 反時計回りに 90 度回す |

カメラを縦に構えて撮ると、画素は横長のまま入り、Orientation が 6 や 8 になります。

# レベル 4: 実務

## 仕様どおりの読み方

1. JPEG なら、SOI の直後の APP1 で `Exif\0\0` で始まるものを探す (APP0 の JFIF が先にあるファイルも多いので、APP1 を探して読む)。
2. TIFF ヘッダでバイト順を決め、42 を確かめる。
3. IFD0 を読み、ポインタのタグ (0x8769, 0x8825) をたどる。Exif IFD の 0xA005 もたどる。
4. IFD0 の次の IFD があれば IFD1 として読み、サムネイルの位置を得る。
5. 位置や個数は信用せず、APP1 の範囲に収まるかを確かめる。

IO_Exif は JPEG をそのまま読まないので、APP1 の中身を切り出して渡します ([[利用方|Usage]] の「JPEG から読む」)。

## 大きさの制限

APP1 は JPEG のマーカーセグメントなので、長さは 64 KB (65535 バイト) までです。サムネイルもこの中に収めます。
大きなプレビュー画像は、APP2 の MPF (CIPA DC-007) など、APP1 の外に入れる機種があります。

## MakerNote

MakerNote (0x927C) の中身はメーカーごとに違い、公開されていないものも多くあります。
中が IFD の形で、位置を TIFF ヘッダから数えるもの、MakerNote の先頭から数えるものなどがあります。

Exif を書き直すとき、MakerNote を別の位置に動かすと、TIFF ヘッダから数える形の MakerNote は中の位置が合わなくなります。
IO_Exif の `build()` は配置を詰め直すので、この形の MakerNote は壊れます ([[設計|Design]] の「既知の制限」)。

## よくある落とし穴

- **向き**: Orientation を見ないで表示すると、縦の写真が横に見えます。逆に、画素を回転させたのに Orientation を 1 に戻さないと、二重に回ります。
- **日時**: DateTime などはタイムゾーンを持ちません。Exif 2.31 から OffsetTime 系のタグで時差を書けます。
- **ASCII の型**: 規格では 7 ビット ASCII ですが、UTF-8 や Shift_JIS の文字列が入っていることがあります。Exif 3.0 では UTF-8 の型 (129) ができました。
- **サムネイルの食い違い**: 画像を編集しても、サムネイルは古いまま残ることがあります。
- **Interoperability IFD のタグ番号**: 0x0001 (InteroperabilityIndex, `R98` など) は GPS IFD の 0x0001 (GPSLatitudeRef) と同じ番号です。どの IFD のタグかで意味が変わります。IO_Exif のタグ名の表は 1 つなので、Interoperability IFD のタグにも GPS の名前が付きます。

## 安全

Exif を読み書きするプログラムでは、次の点に気を付けます。

- **位置情報**: GPS IFD には撮影場所が入ります。本体のシリアル番号 (BodySerialNumber) や所有者名が入っていることもあります。公開する前に消すかを考えます。
- **古いサムネイル**: 切り抜いたり塗りつぶしたりした画像でも、サムネイルに元の画像が残っていることがあります。
- **位置と個数の検査**: 値の位置や「型の大きさ × 個数」が APP1 の範囲を越えないか、掛け算があふれないかを確かめます。
- **IFD のループ**: ポインタが自分や親の IFD を指していると、たどり続けてしまいます。たどった IFD を覚えておきます (IO_Exif は例外を投げます)。

## 道具

| 道具 | 使い方 |
|---|---|
| `exiftool -a -G1 -s file.jpg` | すべてのタグを IFD ごとに出す |
| `exiftool -v3 file.jpg` | IFD とエントリを 16 進付きで出す |
| `exiftool -gps:all= file.jpg` | GPS のタグを消す |
| `exiftool -b -ThumbnailImage file.jpg > thumb.jpg` | サムネイルを取り出す |
| `jpegtran -copy none file.jpg > out.jpg` | 画質を変えずに Exif を含むメタデータを消す |
| `php sample/exifdump.php -n -f file.exif` | IO_Exif で IFD とタグを出す (`Exif\0\0` から始まるデータを渡す。`-h` で 16 進付き) |

## IO_Exif でどこまで読めるか

- IFD0, IFD1, Exif, GPS, Interoperability の IFD と、型 1〜12 のタグを読みます。
- 型 13 以上 (Exif 3.0 の UTF-8 など) があると例外になり、全体を読めません。
- IFD1 の後の IFD と、SubIFDs (0x014A) が指す IFD は読みません。MakerNote はバイト列のままです。
- `build()` で書き戻せますが、配置は詰め直されます。

そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## JPEG サムネイルと非圧縮サムネイルで変わる参照先

`all-mm.exif` の IFD1 は JPEG サムネイルを持つ。`JPEGInterchangeFormat` が指す位置から `JPEGInterchangeFormatLength` バイト取り出せば 1 本の符号列になる。もう一つの `strips-mm.exif` は同じビッグエンディアンでも、非圧縮 RGB を 2 本の strip に分けている。こちらは `StripOffsets[i]` と `StripByteCounts[i]` を対にしてたどる。

後者の StripOffsets は SHORT 2 個。classic TIFF の IFD エントリではちょうど 4 バイトに収まり、値欄に 2 個の位置が直接入る。ここを LONG 1 個の「配列へのポインタ」と読むと全く違う場所に飛ぶ。いずれの画像位置も Exif 識別子の後の TIFF ヘッダが基準。

```mermaid
flowchart TD
A["IFD1 の圧縮方式"] -->|JPEG| B["開始位置と長さ"]
A -->|非圧縮| C["StripOffsets の各値"]
C --> D["同じ添字の StripByteCounts"]
D --> E["2 本の RGB strip"]
```

[テストデータ生成コード](https://github.com/yoya/IO_Exif/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_Exif/blob/master/tests/run.php)

## 仕様

- [CIPA DC-008 (Exif)](https://www.cipa.jp/e/std/std-sec.html) (CIPA の規格の一覧。JEITA CP-3451 と同じ内容)
- [TIFF Revision 6.0](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf) (IFD と型の元の定義)
- [IO_TIFF の TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format)
