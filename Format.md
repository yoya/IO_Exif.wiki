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
| 3. 詳細 | パーサを書く・直す人 | IFD のエントリ、型、IFD の種類、主なタグ、タグの全一覧 (IFD0・IFD1 30 件、Exif IFD 88 件、GPS 32 件、Interoperability 1 件)、列挙値とビット、特別な値と決まり |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、版の違い、MakerNote、落とし穴、仕様書と実装の癖、脆弱性の例、安全、道具、うんちく |

例に使う `photo.jpg` は、ImageMagick で作った 16x16 の灰色の JPEG に、exiftool でリトルエンディアンの Exif (Make, Model, Orientation, DateTimeOriginal, GPS の緯度経度、8x8 のサムネイル) を書き込んだもの (767 バイト) です。
`photo.exif` は、その APP1 の中身 (`Exif\0\0` から、602 バイト) を切り出したものです。

# レベル 1: 入門

## Exif とは

Exif (Exchangeable image file format) は、デジタルカメラが撮った画像に、カメラの機種、撮影日時、露出、向き、位置などを書き込む規格です。
最初の版 1.0 は 1995 年 10 月に出ました。今は CIPA (カメラ映像機器工業会) と JEITA (電子情報技術産業協会) が共同で、CIPA DC-008 / JEITA CP-3451 として改訂しています。

| 版 | 年 | 主な追加 |
|---|---|---|
| 1.0 | 1995 年 10 月 | 最初の版 |
| 1.1 | 1997 年 5 月 | タグと運用の決まりの追加 |
| 2.0 | 1997 年 11 月 | sRGB、GPS、圧縮サムネイル、音声ファイル |
| 2.1 | 1998 年 12 月 | DCF の Interoperability のタグ |
| 2.2 | 2002 年 4 月 | 印刷向けのタグ (ExifPrint)、GPS のタグの追加 |
| 2.21 | 2003 年 9 月 | DCF 2.0 に合わせた修正 (Gamma、ColorSpace、Flash など) |
| 2.3 | 2010 年 4 月 | 感度、レンズ、本体のシリアル番号などのタグ |
| 2.31 | 2016 年 7 月 | 時差 (OffsetTime) のタグ、気温・湿度・気圧・水深・加速度・仰角のタグ |
| 2.32 | 2019 | 合成画像の 3 つのタグ (CompositeImage など) |
| 3.0 | 2023 | UTF-8 の型 (129)、題・撮影者・編集者・ソフトのタグ、APP11 の注釈 (annotation)、オリジナル保存画像 |
| 3.1 | 2026 | |

3.1 の中身は、このページでは確かめていません。

![Exif の版の年表](https://raw.githubusercontent.com/wiki/yoya/IO_Exif/images/exif-history.svg)

Exif の情報は JPEG の APP1 に入るのがいちばん多く、ほかに TIFF、HEIF (`Exif` アイテム)、PNG (`eXIf` チャンク)、WebP (`EXIF` チャンク) にも入ります。

## 全体の形

JPEG では、SOI の直後の APP1 に、識別子 `Exif\0\0` と、TIFF と同じ形のデータが入ります。

![JPEG の中の Exif の全体像](https://raw.githubusercontent.com/wiki/yoya/IO_Exif/images/exif-overview.svg)

1. TIFF ヘッダ: バイト順と、最初の IFD の位置。
2. IFD0: 主画像の情報 (機種、向き、解像度など)。Exif IFD と GPS IFD の位置もここに入る。
3. Exif IFD: 撮影の情報 (日時、露出、レンズなど)。
4. GPS IFD: 位置の情報。
5. IFD1: サムネイルの情報。サムネイルの JPEG もこの APP1 の中に入る。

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
| 129 | UTF-8 | 1 | UTF-8 の文字列 (Exif 3.0) | バイト列 (NUL を含む。文字コードは確かめない) |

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

## タグの全一覧

![IFD ごとのタグ番号の空間](https://raw.githubusercontent.com/wiki/yoya/IO_Exif/images/exif-ifd-numbers.svg)

「IO_Exif」の列は、IO_Exif のタグ名の表にあるか (`-n` で名前が出るか) です。名前の無いタグも値は読みます。

IFD0 と IFD1 に置く TIFF のタグ (Exif 2.32 の表 4。番号は TIFF と同じ):

| 分類 | 番号 | 名前 | 型 | 個数 | IO_Exif |
|---|---|---|---|---|---|
| A. 画像の構造 | 0x0100 | ImageWidth | SHORT か LONG | 1 | 名前あり |
| A. 画像の構造 | 0x0101 | ImageLength | SHORT か LONG | 1 | 名前あり |
| A. 画像の構造 | 0x0102 | BitsPerSample | SHORT | 3 | 名前あり |
| A. 画像の構造 | 0x0103 | Compression | SHORT | 1 | 名前あり |
| A. 画像の構造 | 0x0106 | PhotometricInterpretation | SHORT | 1 | 名前あり |
| A. 画像の構造 | 0x0112 | Orientation | SHORT | 1 | 名前あり |
| A. 画像の構造 | 0x0115 | SamplesPerPixel | SHORT | 1 | 名前あり |
| A. 画像の構造 | 0x011C | PlanarConfiguration | SHORT | 1 | 名前あり |
| A. 画像の構造 | 0x0212 | YCbCrSubSampling | SHORT | 2 | 名前あり |
| A. 画像の構造 | 0x0213 | YCbCrPositioning | SHORT | 1 | 名前あり |
| A. 画像の構造 | 0x011A | XResolution | RATIONAL | 1 | 名前あり |
| A. 画像の構造 | 0x011B | YResolution | RATIONAL | 1 | 名前あり |
| A. 画像の構造 | 0x0128 | ResolutionUnit | SHORT | 1 | 名前あり |
| B. 記録の位置 | 0x0111 | StripOffsets | SHORT か LONG | ストリップの数 | 名前あり |
| B. 記録の位置 | 0x0116 | RowsPerStrip | SHORT か LONG | 1 | 名前あり |
| B. 記録の位置 | 0x0117 | StripByteCounts | SHORT か LONG | ストリップの数 | 名前あり |
| B. 記録の位置 | 0x0201 | JPEGInterchangeFormat | LONG | 1 | 名前あり |
| B. 記録の位置 | 0x0202 | JPEGInterchangeFormatLength | LONG | 1 | 名前あり |
| C. 画像の特性 | 0x012D | TransferFunction | SHORT | 3 × 256 | 名前あり |
| C. 画像の特性 | 0x013E | WhitePoint | RATIONAL | 2 | 名前あり |
| C. 画像の特性 | 0x013F | PrimaryChromaticities | RATIONAL | 6 | 名前あり |
| C. 画像の特性 | 0x0211 | YCbCrCoefficients | RATIONAL | 3 | 名前あり |
| C. 画像の特性 | 0x0214 | ReferenceBlackWhite | RATIONAL | 6 | 名前あり |
| D. その他 | 0x0132 | DateTime | ASCII | 20 | 名前あり |
| D. その他 | 0x010E | ImageDescription | ASCII | 任意 | 名前あり |
| D. その他 | 0x010F | Make | ASCII | 任意 | 名前あり |
| D. その他 | 0x0110 | Model | ASCII | 任意 | 名前あり |
| D. その他 | 0x0131 | Software | ASCII | 任意 | 名前あり |
| D. その他 | 0x013B | Artist | ASCII | 任意 | 名前あり |
| D. その他 | 0x8298 | Copyright | ASCII | 任意 | 名前あり |

JPEG で圧縮した主画像では、幅・高さ・ビット数・圧縮方式・色の種類は JPEG のマーカーが持つので、これらのタグを書きません。IFD1 の Compression は、無圧縮なら 1、JPEG のサムネイルなら 6 です。

ポインタのタグ: 0x8769 (Exif IFD)、0x8825 (GPS IFD) は IFD0 に、0xA005 (Interoperability IFD) は Exif IFD に置きます。どれも LONG 1 個です。

Exif IFD (2.32 の表 7、表 8 と、3.0 で足されたタグ):

| 分類 | 番号 | 10 進 | 名前 | 型 | 個数 | 内容 | IO_Exif |
|---|---|---|---|---|---|---|---|
| A. 版 | 0x9000 | 36864 | ExifVersion | UNDEFINED | 4 | `0232` のような 4 バイトの ASCII。NUL で終えない | 名前あり |
|  | 0xA000 | 40960 | FlashpixVersion | UNDEFINED | 4 | `0100` (Flashpix 1.0) | 名前あり |
| B. 色 | 0xA001 | 40961 | ColorSpace | SHORT | 1 | 1: sRGB、0xFFFF: Uncalibrated | 名前あり |
|  | 0xA500 | 42240 | Gamma | RATIONAL | 1 | ガンマの係数 | 名前あり |
| C. 画像の構成 | 0x9101 | 37121 | ComponentsConfiguration | UNDEFINED | 4 | 成分の並び。0 無し、1 Y、2 Cb、3 Cr、4 R、5 G、6 B | 名前あり |
|  | 0x9102 | 37122 | CompressedBitsPerPixel | RATIONAL | 1 | 圧縮後の 1 画素あたりのビット数 | 名前あり |
|  | 0xA002 | 40962 | PixelXDimension | SHORT か LONG | 1 | 有効な画像の幅 | 名前あり |
|  | 0xA003 | 40963 | PixelYDimension | SHORT か LONG | 1 | 有効な画像の高さ | 名前あり |
| D. 利用者の情報 | 0x927C | 37500 | MakerNote | UNDEFINED | 任意 | メーカー独自のデータ | 名前あり |
|  | 0x9286 | 37510 | UserComment | UNDEFINED | 任意 | 先頭 8 バイトが文字コード、その後に本文 | 名前あり |
| E. 関連ファイル | 0xA004 | 40964 | RelatedSoundFile | ASCII | 13 | 音声ファイルの名前 (8 文字 + `.` + 3 文字) | 名前あり |
| F. 日時 | 0x9003 | 36867 | DateTimeOriginal | ASCII | 20 | 撮影日時 | 名前あり |
|  | 0x9004 | 36868 | DateTimeDigitized | ASCII | 20 | デジタル化した日時 | 名前あり |
|  | 0x9010 | 36880 | OffsetTime | ASCII | 7 | DateTime の UTC からの時差 (2.31) | `(Unknown)` |
|  | 0x9011 | 36881 | OffsetTimeOriginal | ASCII | 7 | DateTimeOriginal の時差 (2.31) | `(Unknown)` |
|  | 0x9012 | 36882 | OffsetTimeDigitized | ASCII | 7 | DateTimeDigitized の時差 (2.31) | `(Unknown)` |
|  | 0x9290 | 37520 | SubSecTime | ASCII | 任意 | DateTime の秒未満 | 名前あり |
|  | 0x9291 | 37521 | SubSecTimeOriginal | ASCII | 任意 | DateTimeOriginal の秒未満 | 名前あり |
|  | 0x9292 | 37522 | SubSecTimeDigitized | ASCII | 任意 | DateTimeDigitized の秒未満 | 名前あり |
| G. 撮影条件 | 0x829A | 33434 | ExposureTime | RATIONAL | 1 | 露出時間 (秒) | 名前あり |
|  | 0x829D | 33437 | FNumber | RATIONAL | 1 | F 値 | 名前あり |
|  | 0x8822 | 34850 | ExposureProgram | SHORT | 1 | 露出プログラム | 名前あり |
|  | 0x8824 | 34852 | SpectralSensitivity | ASCII | 任意 | 分光感度 | 名前あり |
|  | 0x8827 | 34855 | PhotographicSensitivity | SHORT | 任意 | 感度 (2.21 までの名前は ISOSpeedRatings) | 名前あり |
|  | 0x8828 | 34856 | OECF | UNDEFINED | 任意 | 光電変換関数 | 名前あり |
|  | 0x8830 | 34864 | SensitivityType | SHORT | 1 | 次の 6 タグのどれを使うか | 名前あり |
|  | 0x8831 | 34865 | StandardOutputSensitivity | LONG | 1 | 標準出力感度 | 名前あり |
|  | 0x8832 | 34866 | RecommendedExposureIndex | LONG | 1 | 推奨露光指数 | 名前あり |
|  | 0x8833 | 34867 | ISOSpeed | LONG | 1 | ISO スピード | 名前あり |
|  | 0x8834 | 34868 | ISOSpeedLatitudeyyy | LONG | 1 | ISO スピードラチチュード yyy | 名前あり |
|  | 0x8835 | 34869 | ISOSpeedLatitudezzz | LONG | 1 | ISO スピードラチチュード zzz | 名前あり |
|  | 0x9201 | 37377 | ShutterSpeedValue | SRATIONAL | 1 | シャッター速度 (APEX) | 名前あり |
|  | 0x9202 | 37378 | ApertureValue | RATIONAL | 1 | 絞り (APEX) | 名前あり |
|  | 0x9203 | 37379 | BrightnessValue | SRATIONAL | 1 | 輝度 (APEX)。分子 0xFFFFFFFF は不明 | 名前あり |
|  | 0x9204 | 37380 | ExposureBiasValue | SRATIONAL | 1 | 露出補正 (APEX) | 名前あり |
|  | 0x9205 | 37381 | MaxApertureValue | RATIONAL | 1 | レンズの最小 F 値 (APEX) | 名前あり |
|  | 0x9206 | 37382 | SubjectDistance | RATIONAL | 1 | 被写体距離 (m)。分子 0xFFFFFFFF は無限遠、0 は不明 | 名前あり |
|  | 0x9207 | 37383 | MeteringMode | SHORT | 1 | 測光方式 | 名前あり |
|  | 0x9208 | 37384 | LightSource | SHORT | 1 | 光源 | 名前あり |
|  | 0x9209 | 37385 | Flash | SHORT | 1 | フラッシュの状態のビット (下の図) | 名前あり |
|  | 0x920A | 37386 | FocalLength | RATIONAL | 1 | 焦点距離 (mm) | 名前あり |
|  | 0x9214 | 37396 | SubjectArea | SHORT | 2, 3, 4 | 主要被写体の位置と範囲 | 名前あり |
|  | 0xA20B | 41483 | FlashEnergy | RATIONAL | 1 | フラッシュの強さ | 名前あり |
|  | 0xA20C | 41484 | SpatialFrequencyResponse | UNDEFINED | 任意 | 空間周波数特性 | 名前あり |
|  | 0xA20E | 41486 | FocalPlaneXResolution | RATIONAL | 1 | 焦点面の横の解像度 | 名前あり |
|  | 0xA20F | 41487 | FocalPlaneYResolution | RATIONAL | 1 | 焦点面の縦の解像度 | 名前あり |
|  | 0xA210 | 41488 | FocalPlaneResolutionUnit | SHORT | 1 | その単位 | 名前あり |
|  | 0xA214 | 41492 | SubjectLocation | SHORT | 2 | 主要被写体の位置 | 名前あり |
|  | 0xA215 | 41493 | ExposureIndex | RATIONAL | 1 | 露光指数 | 名前あり |
|  | 0xA217 | 41495 | SensingMethod | SHORT | 1 | センサの方式 | 名前あり |
|  | 0xA300 | 41728 | FileSource | UNDEFINED | 1 | 画像の入力元 | 名前あり |
|  | 0xA301 | 41729 | SceneType | UNDEFINED | 1 | シーンの種類 | 名前あり |
|  | 0xA302 | 41730 | CFAPattern | UNDEFINED | 任意 | カラーフィルタ配列の並び | 名前あり |
|  | 0xA401 | 41985 | CustomRendered | SHORT | 1 | 特殊な画像処理 | 名前あり |
|  | 0xA402 | 41986 | ExposureMode | SHORT | 1 | 露出モード | 名前あり |
|  | 0xA403 | 41987 | WhiteBalance | SHORT | 1 | ホワイトバランス | 名前あり |
|  | 0xA404 | 41988 | DigitalZoomRatio | RATIONAL | 1 | デジタルズームの倍率 | 名前あり |
|  | 0xA405 | 41989 | FocalLengthIn35mmFilm | SHORT | 1 | 35 mm 換算の焦点距離 | 名前あり |
|  | 0xA406 | 41990 | SceneCaptureType | SHORT | 1 | 撮影シーンの種類 | 名前あり |
|  | 0xA407 | 41991 | GainControl | SHORT | 1 | ゲイン制御 (2.32 の表 8 は RATIONAL と誤記) | 名前あり |
|  | 0xA408 | 41992 | Contrast | SHORT | 1 | コントラスト | 名前あり |
|  | 0xA409 | 41993 | Saturation | SHORT | 1 | 彩度 | 名前あり |
|  | 0xA40A | 41994 | Sharpness | SHORT | 1 | シャープネス | 名前あり |
|  | 0xA40B | 41995 | DeviceSettingDescription | UNDEFINED | 任意 | 機器の設定 | 名前あり |
|  | 0xA40C | 41996 | SubjectDistanceRange | SHORT | 1 | 被写体距離の範囲 | 名前あり |
|  | 0xA460 | 42080 | CompositeImage | SHORT | 1 | 合成画像かどうか (2.32) | `(Unknown)` |
|  | 0xA461 | 42081 | SourceImageNumberOfCompositeImage | SHORT | 2 | 合成に使った画像の数 (2.32) | `(Unknown)` |
|  | 0xA462 | 42082 | SourceExposureTimesOfCompositeImage | UNDEFINED | 任意 | 合成に使った画像の露出時間 (2.32) | `(Unknown)` |
| G2. 撮影時の状況 | 0x9400 | 37888 | Temperature | SRATIONAL | 1 | 気温 (℃)。分母 0xFFFFFFFF は不明 (2.31) | `(Unknown)` |
|  | 0x9401 | 37889 | Humidity | RATIONAL | 1 | 湿度 (%) (2.31) | `(Unknown)` |
|  | 0x9402 | 37890 | Pressure | RATIONAL | 1 | 気圧・水圧 (hPa) (2.31) | `(Unknown)` |
|  | 0x9403 | 37891 | WaterDepth | SRATIONAL | 1 | 水深 (m)。負なら水面からの高さ (2.31) | `(Unknown)` |
|  | 0x9404 | 37892 | Acceleration | RATIONAL | 1 | 加速度 (2.31) | `(Unknown)` |
|  | 0x9405 | 37893 | CameraElevationAngle | SRATIONAL | 1 | カメラの仰角 (2.31) | `(Unknown)` |
| H. その他 | 0xA420 | 42016 | ImageUniqueID | ASCII | 33 | 画像の一意な ID (128 ビットを 16 進の 32 文字で) | 名前あり |
|  | 0xA430 | 42032 | CameraOwnerName | ASCII | 任意 | カメラの持ち主 | 名前あり |
|  | 0xA431 | 42033 | BodySerialNumber | ASCII | 任意 | 本体のシリアル番号 | 名前あり |
|  | 0xA432 | 42034 | LensSpecification | RATIONAL | 4 | 焦点距離の最小・最大と、それぞれの最小 F 値 | 名前あり |
|  | 0xA433 | 42035 | LensMake | ASCII | 任意 | レンズのメーカー | 名前あり |
|  | 0xA434 | 42036 | LensModel | ASCII | 任意 | レンズの型番 | 名前あり |
|  | 0xA435 | 42037 | LensSerialNumber | ASCII | 任意 | レンズのシリアル番号 | 名前あり |
| 3.0 で追加 | 0xA436 | 42038 | ImageTitle | — | — | 画像の題 | `(Unknown)` |
|  | 0xA437 | 42039 | Photographer | — | — | 撮影者 | `(Unknown)` |
|  | 0xA438 | 42040 | ImageEditor | — | — | 編集者 | `(Unknown)` |
|  | 0xA439 | 42041 | CameraFirmware | — | — | カメラのファームウェア | `(Unknown)` |
|  | 0xA43A | 42042 | RAWDevelopingSoftware | — | — | RAW 現像のソフト | `(Unknown)` |
|  | 0xA43B | 42043 | ImageEditingSoftware | — | — | 画像編集のソフト | `(Unknown)` |
|  | 0xA43C | 42044 | MetadataEditingSoftware | — | — | メタデータ編集のソフト | `(Unknown)` |

2.32 の合成画像の 3 タグと 3.0 のタグは、手元の 2.32 の英訳 (CIPA の配布物) では番号が `xxxxx` のままで、3.0 の本文は確かめていません。番号は exiftool 13.55 の `Exif.pm` によります。3.0 のタグの型と個数は確かめていません。

GPS IFD (2.32 の表 15):

| 番号 | 名前 | 型 | 個数 | 内容 | IO_Exif |
|---|---|---|---|---|---|
| 0x0000 | GPSVersionID | BYTE | 4 | 版。2.3.0.0 なら `02 03 00 00` | 名前あり |
| 0x0001 | GPSLatitudeRef | ASCII | 2 | `N` か `S` | 名前あり |
| 0x0002 | GPSLatitude | RATIONAL | 3 | 緯度の度・分・秒 | 名前あり |
| 0x0003 | GPSLongitudeRef | ASCII | 2 | `E` か `W` | 名前あり |
| 0x0004 | GPSLongitude | RATIONAL | 3 | 経度の度・分・秒 | 名前あり |
| 0x0005 | GPSAltitudeRef | BYTE | 1 | 0: 海面より上、1: 海面より下。ほかの Ref と違い BYTE | 名前あり |
| 0x0006 | GPSAltitude | RATIONAL | 1 | 高度 (m) | 名前あり |
| 0x0007 | GPSTimeStamp | RATIONAL | 3 | UTC の時・分・秒 | 名前あり |
| 0x0008 | GPSSatellites | ASCII | 任意 | 測位に使った衛星 | 名前あり |
| 0x0009 | GPSStatus | ASCII | 2 | `A` 測位中、`V` 中断 | 名前あり |
| 0x000A | GPSMeasureMode | ASCII | 2 | `2` 2 次元、`3` 3 次元 | 名前あり |
| 0x000B | GPSDOP | RATIONAL | 1 | 精度 (DOP) | 名前あり |
| 0x000C | GPSSpeedRef | ASCII | 2 | 速度の単位 (`K`, `M`, `N`) | 名前あり |
| 0x000D | GPSSpeed | RATIONAL | 1 | 速度 | 名前あり |
| 0x000E | GPSTrackRef | ASCII | 2 | 進行方向の基準 (`T` 真北、`M` 磁北) | 名前あり |
| 0x000F | GPSTrack | RATIONAL | 1 | 進行方向 | 名前あり |
| 0x0010 | GPSImgDirectionRef | ASCII | 2 | 撮影方向の基準 | 名前あり |
| 0x0011 | GPSImgDirection | RATIONAL | 1 | 撮影方向 | 名前あり |
| 0x0012 | GPSMapDatum | ASCII | 任意 | 測地系 | 名前あり |
| 0x0013 | GPSDestLatitudeRef | ASCII | 2 | 目的地の緯度の南北 | 名前あり |
| 0x0014 | GPSDestLatitude | RATIONAL | 3 | 目的地の緯度 | 名前あり |
| 0x0015 | GPSDestLongitudeRef | ASCII | 2 | 目的地の経度の東西 | `(Unknown)` |
| 0x0016 | GPSDestLongitude | RATIONAL | 3 | 目的地の経度 | `(Unknown)` |
| 0x0017 | GPSDestBearingRef | ASCII | 2 | 目的地の方位の基準 | 名前あり |
| 0x0018 | GPSDestBearing | RATIONAL | 1 | 目的地の方位 | 名前あり |
| 0x0019 | GPSDestDistanceRef | ASCII | 2 | 目的地までの距離の単位 | 名前あり |
| 0x001A | GPSDestDistance | RATIONAL | 1 | 目的地までの距離 | 名前あり |
| 0x001B | GPSProcessingMethod | UNDEFINED | 任意 | 測位の方式の名前 (`GPS`, `CELLID`, `WLAN`, `MANUAL` など)。先頭が文字コード | 名前あり |
| 0x001C | GPSAreaInformation | UNDEFINED | 任意 | 測位した地域の名前。先頭が文字コード | 名前あり |
| 0x001D | GPSDateStamp | ASCII | 11 | UTC の日付 `YYYY:MM:DD` | 名前あり |
| 0x001E | GPSDifferential | SHORT | 1 | 0: 補正なし、1: ディファレンシャル補正 | 名前あり |
| 0x001F | GPSHPositioningError | RATIONAL | 1 | 水平方向の誤差 (m) | 名前あり |

Interoperability IFD (2.32 の表 16):

| 番号 | 名前 | 型 | 個数 | 内容 | IO_Exif |
|---|---|---|---|---|---|
| 0x0001 | InteroperabilityIndex | ASCII | 任意 (普通は 4) | `R98`: DCF の基本ファイル (ExifR98)、`THM`: DCF のサムネイルファイル、`R03`: DCF のオプションファイル | GPS の名前 (GPSLatitudeRef) が付く |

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

## 列挙値とビット

Flash (0x9209) はビットごとに意味を持ちます。

![Flash のビット](https://raw.githubusercontent.com/wiki/yoya/IO_Exif/images/exif-flash-bits.svg)

| タグ | 値 |
|---|---|
| ColorSpace | 1: sRGB、0xFFFF: Uncalibrated (sRGB 以外)。ほかは予約 |
| ComponentsConfiguration | 4 バイトで成分の並びを書く。0: 無し、1: Y、2: Cb、3: Cr、4: R、5: G、6: B。既定は RGB の無圧縮なら `4 5 6 0`、それ以外は `1 2 3 0` |
| UserComment の先頭 8 バイト | `ASCII\0\0\0`、`JIS\0\0\0\0\0`、`UNICODE\0`、全部 0 は未定義 |
| FlashpixVersion | `0100` (Flashpix 1.0) |
| GPSVersionID | `02 03 00 00` (2.3.0.0)。ExifVersion と違い ASCII ではなくバイト |
| InteroperabilityIndex | `R98`、`THM`、`R03` |
| Compression (IFD1) | 1: 無圧縮、6: JPEG (サムネイルのみ) |
| PhotometricInterpretation | 2: RGB、6: YCbCr |

## 特別な値と決まり

| 項目 | 決まり |
|---|---|
| APP1 の大きさ | マーカーを含めて 64 KB まで。IFD は IFD0 と IFD1 の 2 つまで |
| Value Offset | TIFF ヘッダの先頭からの位置。4 バイト以下なら左詰めで欄に入る |
| 並び順 | タグ番号の小さい順。値の順と位置は自由 |
| 版のタグ | ExifVersion・FlashpixVersion は UNDEFINED の 4 バイトの ASCII で、NUL で終えない。ExifVersion が無ければ Exif に準拠していないとみなす |
| 日時が不明 | コロン以外を空白 (0x20) で埋めるか、全部を空白にする |
| BrightnessValue | 分子が 0xFFFFFFFF なら不明 |
| SubjectDistance | 分子が 0xFFFFFFFF なら無限遠、0 なら不明 |
| Temperature など 2.31 の 6 タグ | 分母が 0xFFFFFFFF なら不明 |
| LensSpecification | F 値が不明なら 0/0 |
| ImageUniqueID | 128 ビットを 16 進の 32 文字で書き、NUL を足して 33 バイト |
| Copyright | 撮影者の権利表示、NUL、編集者の権利表示、NUL の順。撮影者が無いときは空白 1 文字と NUL を先に置く |
| APEX | ApertureValue Av = 2 log2(F 値)、ShutterSpeedValue Tv = −log2(露出時間)、Ev = Av + Tv = Bv + Sv |

`all-ii.exif` (リトルエンディアン) で、版のタグ、ComponentsConfiguration、UserComment を見ます。

```
% xxd -s 460 -l 12 tests/data/all-ii.exif
000001cc: 0090 0700 0400 0000 3032 3332            ........0232
% xxd -s 484 -l 12 tests/data/all-ii.exif
000001e4: 0191 0700 0400 0000 0102 0300            ............
% xxd -s 648 -l 15 tests/data/all-ii.exif
00000288: 4153 4349 4900 0000 636f 6d6d 656e 74    ASCII...comment
% xxd -s 696 -l 12 tests/data/all-ii.exif
000002b8: 0000 0100 0400 0000 0203 0000            ............
```

- ExifVersion (`00 90`) は型 7 (UNDEFINED)、個数 4 で、値の欄に `0232` が NUL なしで入ります。
- ComponentsConfiguration (`01 91`) は `01 02 03 00` で、Y・Cb・Cr・無しです。
- UserComment の値は TIFF ヘッダから 642 バイト目 (ファイルでは 648) にあり、`ASCII\0\0\0` の後に本文が続きます。個数の 15 は 8 + 7 で、NUL はありません。
- GPSVersionID (`00 00`) は型 1 (BYTE)、個数 4 で `02 03 00 00` です。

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

- 向き: Orientation を見ないで表示すると、縦の写真が横に見えます。逆に、画素を回転させたのに Orientation を 1 に戻さないと、二重に回ります。
- 日時: DateTime などはタイムゾーンを持ちません。Exif 2.31 から OffsetTime 系のタグで時差を書けます。
- ASCII の型: 規格では 7 ビット ASCII ですが、UTF-8 や Shift_JIS の文字列が入っていることがあります。Exif 3.0 では UTF-8 の型 (129) ができました。
- サムネイルの食い違い: 画像を編集しても、サムネイルは古いまま残ることがあります。
- Interoperability IFD のタグ番号: 0x0001 (InteroperabilityIndex, `R98` など) は GPS IFD の 0x0001 (GPSLatitudeRef) と同じ番号です。どの IFD のタグかで意味が変わります。IO_Exif のタグ名の表は 1 つなので、Interoperability IFD のタグにも GPS の名前が付きます。

## 仕様書と実装の癖

- Exif 2.32 の表 8 は GainControl (0xA407) の型を RATIONAL と書いていますが、同じ文書の本文の定義は SHORT です。2.3 (2012) の表も RATIONAL です。
- CIPA が配る 2.32 の英訳 (DC-X008-Translation-2019) は、改訂日が `x-month, 2019`、合成画像の 3 タグの番号が `xxxxx` のままです。
- CIPA の「About Exif 3.0」は 2.31 を 2018 年としていますが、2.32 の Revision History では 2016 年 7 月です。このページは後者に従っています。
- 2.2 で GPS のタグが増え、3.0 では GPSAltitudeRef の定義の誤りを直し、GPSMeasureMode を GPS 以外の GNSS にも使えるようにしました (CIPA の 3.0 の概要)。
- exiftool は型 129 を `utf8` として読み書きします。IO_Exif は 129 をバイト列のまま読み書きし、文字コードの検証や変換はしません。
- IO_Exif のタグ名の表には、2.31 の OffsetTime 系 (0x9010〜0x9012) と気温などの 6 タグ、GPS の 0x0015 (GPSDestLongitudeRef) と 0x0016 (GPSDestLongitude)、2.32 と 3.0 のタグが入っていません。`-n` では `(Unknown)` と出ますが、値は読めます。

## 脆弱性の例

| CVE | 中身 |
|---|---|
| CVE-2020-0452 | libexif の `exif-entry.c` の `exif_entry_get_value` で、整数のあふれから範囲外への書き込みが起こる。Android 8.0〜11 が影響を受け、画像を処理するアプリ経由でリモートからのコード実行につながる恐れがあった |

## 安全

Exif を読み書きするプログラムでは、次の点に気を付けます。

- 位置情報: GPS IFD には撮影場所が入ります。本体のシリアル番号 (BodySerialNumber) や所有者名が入っていることもあります。公開する前に消すかを考えます。
- 古いサムネイル: 切り抜いたり塗りつぶしたりした画像でも、サムネイルに元の画像が残っていることがあります。
- 位置と個数の検査: 値の位置や「型の大きさ × 個数」が APP1 の範囲を越えないか、掛け算があふれないかを確かめます。
- IFD のループ: ポインタが自分や親の IFD を指していると、たどり続けてしまいます。たどった IFD を覚えておきます (IO_Exif は例外を投げます)。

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

- IFD0, IFD1, Exif, GPS, Interoperability の IFD と、型 1〜12 と 129 (Exif 3.0 の UTF-8) のタグを読みます。
- それ以外の型 (IFD 型 13 など) があると例外になり、全体を読めません。
- IFD1 の後の IFD と、SubIFDs (0x014A) が指す IFD は読みません。MakerNote はバイト列のままです。
- `build()` で書き戻せますが、配置は詰め直されます。

そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## JPEG サムネイルと非圧縮サムネイルで変わる参照先

`all-mm.exif` の IFD1 は JPEG サムネイルを持ちます。`JPEGInterchangeFormat` が指す位置から `JPEGInterchangeFormatLength` バイト取り出すと、1 本の JPEG のビットストリームになります。もう一つの `strips-mm.exif` は同じビッグエンディアンで、非圧縮 RGB を 2 本のストリップに分けています。こちらは `StripOffsets[i]` と `StripByteCounts[i]` を対にしてたどります。

後者の StripOffsets は SHORT 2 個です。ちょうど 4 バイトに収まるので、値欄に 2 個の位置が直接入ります。ここを LONG 1 個の「配列へのオフセット」と読むと、まったく違う場所へ飛びます。どちらの画像の位置も、Exif 識別子の後の TIFF ヘッダから数えます。

```mermaid
flowchart TD
A["IFD1 の圧縮方式"] -->|JPEG| B["開始位置と長さ"]
A -->|非圧縮| C["StripOffsets の各値"]
C --> D["同じ添字の StripByteCounts"]
D --> E["2 本の RGB strip"]
```

[テストデータ生成コード](https://github.com/yoya/IO_Exif/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_Exif/blob/master/tests/run.php)

## うんちく

- APEX (Additive System of Photographic Exposure): 露出の量を 2 を底とする対数で表し、足し算で露出を計算する単位系です。Exif は ShutterSpeedValue などをこの単位で書きます。F 値 1.4 は Av 1、1/125 秒は Tv 7 で、Ev = Av + Tv です。ExposureTime と FNumber を別に持つので、同じ情報が 2 通りに書かれます。
- Flashpix: FlashpixVersion は、Flashpix 形式への変換 (APP2 の FPXR) のためのタグです。Exif 2.32 でも必須のタグとして残っています。
- R98: InteroperabilityIndex の `R98` は「Recommended Exif Interoperability Rules (ExifR98)」の略で、DCF の基本ファイルを表します。
- 名前: Exif は Exchangeable image file format の略で、規格の題は「Exchangeable image file format for digital still cameras」です。
- 64 KB の壁: APP1 の長さの欄は 2 バイトなので、Exif と JPEG のサムネイルは合わせて 64 KB に収めます。2.32 は、FPXR の APP2 なら複数のセグメントに分けて 64 KB を超えられると書いています。

## 仕様

- [CIPA DC-008 (Exif)](https://www.cipa.jp/e/std/std-sec.html) (CIPA の規格の一覧。JEITA CP-3451 と同じ内容)
- [CIPA DC-008-Translation-2012 (Exif 2.3)](https://www.cipa.jp/std/documents/e/DC-008-2012_E.pdf)
- [CIPA DC-X008-Translation-2019 (Exif 2.32)](https://www.cipa.jp/std/documents/e/DC-X008-Translation-2019-E.pdf) (Revision History、表 4・7・8・15・16、Flash、APEX)
- [About Exif 3.0 (CIPA, 2023 年 12 月)](https://www.cipa.jp/std/documents/e/Exif3.0-Overview_E.pdf) (3.0 の追加と変更)
- [exiftool の Exif.pm](https://github.com/exiftool/exiftool/blob/master/lib/Image/ExifTool/Exif.pm) (2.32 と 3.0 のタグの番号、型 129)
- [CVE-2020-0452](https://www.cve.org/CVERecord?id=CVE-2020-0452)
- [TIFF Revision 6.0](https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf) (IFD と型の元の定義)
- [IO_TIFF の TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format)
