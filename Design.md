[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_Exif` | 入口。ヘッダを確かめ、IFD を読んで `IFDs` を作る。`parse()`, `dump()`, `build()` |
| `IO_Exif_IFD` | IFD 1 個。タグの表 (`tagTable`) と、IFD の位置・大きさを持つ |
| `IO_Exif_Tag` | タグ 1 個。型・個数・値の位置・値を持つ。タグ名と型名の表もここ |
| `IO_Exif_Bit` | `IO_Bit` の拡張。バイトオーダーに従って TIFF 6.0 の型を読み書きする |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き |

## IFDs

`IO_Exif::parse()` は、IFD 名 → `IO_Exif_IFD` の配列を `IFDs` に作ります。

| IFD 名 | 内容 |
|---|---|
| `0th` | IFD0 (主画像の情報) |
| `1th` | IFD1 (サムネイルの情報)。IFD0 の次の IFD が 0 でなければ読む |
| `Exif` | 0x8769 (Exif IFD Pointer) が指す IFD |
| `GPSInfo` | 0x8825 (GPSInfo IFD Pointer) が指す IFD |
| `Interoperability` | 0xA005 (Interoperability IFD Pointer) が指す IFD |

`IFDs` は IFD の位置 (`baseOffset`) の順に並べ直されます。

## IO_Exif_IFD

| プロパティ | 内容 |
|---|---|
| `ifdName` | IFD 名 |
| `baseOffset` / `baseSize` | IFD 本体 (個数、12 バイトのエントリの列) の位置と大きさ。次の IFD へのポインタ (4 バイト) は含まない |
| `extendOffset` / `extendSize` | IFD の外に置かれた値の範囲 (最小の位置から最大の終わりまで)。外の値が無ければ `null` |
| `tagTable` | タグ番号 → `IO_Exif_Tag` |

## IO_Exif_Tag

| プロパティ | 内容 |
|---|---|
| `type` | 型の番号 (1〜12、129) |
| `count` | 個数 |
| `offset` | 値が 4 バイトを超えるときの値の位置。IFD へのポインタのタグでは指す先の位置。それ以外は `null` |
| `data` | 値。IFD へのポインタのタグでは `null` |

`data` の形は型で決まります。

| 型 | `data` |
|---|---|
| ASCII (2), UNDEFINED (7), UTF-8 (129) | バイト列のまま。ASCII と UTF-8 は末尾の NUL を含む。UTF-8 の文字コードは確かめず、変換もしない |
| RATIONAL (5), SRATIONAL (10) | `[分子, 分母]` の配列 |
| それ以外 (BYTE, SHORT, LONG, SBYTE, SSHORT, SLONG, FLOAT, DOUBLE) | 数値の配列 (個数が 1 でも配列) |

## parse の流れ

1. 先頭 6 バイトが `Exif\0\0`、次の 2 バイトが `MM` か `II`、TIFF のバージョンが 0x2A であることを確かめる (違えば例外)。
2. IFD0 を読む。各エントリの値が 4 バイト以内ならエントリの中から、超えれば `offset` の位置から読む。
3. IFD の中に 0x8769 / 0x8825 / 0xA005 があれば、その先の IFD も読む。IFD1 から指される IFD も同じように読む。
4. IFD0 の次の IFD が 0 でなければ IFD1 として読む。その先 (IFD1 の次) は読まない。

## build の流れ

`build()` は元のバイト列を写すのではなく、`IFDs` から書き直します。

1. IFD0 (と IFD1) から、ポインタでたどれる IFD を集める。`addIFDRemoveList()` で指定した IFD と、それからしか指されない IFD は外す。消した IFD を指すタグも書かない。
2. 各 IFD のタグを番号順に並べ、個数は `data` から決める (ASCII・UNDEFINED はバイト数、それ以外は配列の要素数)。
3. TIFF ヘッダの後に、`IFDs` の並び順で、IFD 本体とその外の値を詰めて置く。IFD と値は 2 バイト境界に揃える。
4. 最後に、IFD から指される画像データ (JPEGInterchangeFormat のサムネイル、StripOffsets のストリップ、TileOffsets のタイル) を写し、オフセットを付け直す。SHORT のオフセットが 0xFFFF を超えると LONG にする。
5. `Exif\0\0` を前に付けて返す。

# 実装詳細

## 位置の基準

- `baseOffset` と `extendOffset` は、データの先頭 (`Exif\0\0` を含む) からの位置です。
- タグの `offset` と、StripOffsets・JPEGInterchangeFormat などの値は、TIFF ヘッダ (`MM`/`II`) からの位置です。`IO_Exif::IFD_OFFSET_BASE` (6) を足すとデータの先頭からの位置になります。

ダンプでも両方がそのまま出るので、`ExtendOffset:128` と同じ場所の値が `Offset:122` と表示されます。

## IFD のループ

IFD へのポインタが自分か祖先の IFD を指していると、`IFD loop: ...` の例外を投げます。

## ダンプ

`dump()` は IFD ごとに位置と大きさ、タグの一覧を表示します。`['name' => true]` でタグ名を付けます。
ASCII と UNDEFINED はバイト列をそのまま出し (NUL や制御文字も含む)、RATIONAL は `分子/分母=値` (分母が 0 なら `=値` は出さない) と表示します。

`['hexdump' => true]` (exifdump.php の `-h`) では、元のデータのバイト列を IO_TIFF と同じ形の 16 進ダンプで添えます。

- 先頭に `Header: Exif ByteOrder:... TIFFVersion:... 0thIFDOffset:...` の行と、その 14 バイト (`Exif\0\0` と TIFF ヘッダ)
- 各 IFD の `TagTable:` の行の後に、IFD 本体 (個数 2 バイト、エントリ 12 バイト × 個数、次の IFD の位置 4 バイト)
- 各タグの行の後に、そのエントリの 12 バイト (位置は `tagEntryOffsetTable`)。値が IFD の外にあれば、その値のバイト列も (IFD へのポインタは除く。指す先は IFD として出る)

# 既知の制限

- JPEG ファイルはそのまま渡せない。APP1 の中身 (`Exif\0\0` から) を切り出して渡す。
- 型は 1〜12 と Exif 3.0 の UTF-8 (129)。UTF-8 は終端の NUL を含むバイト列のまま読み書きし、文字コードの検証や変換はしない。それ以外の型のタグは、大きさが分からないので値の欄 (4 バイト) を `raw` にそのまま持ち、`dump()` は `Type:(Unknown:型番号)` と表示する。そのタグがあると `build()` は例外になる。
- IFD1 の後に続く IFD と、SubIFDs (0x014A) が指す IFD は読まない。
- タグ名の表は TIFF・Exif・GPS で 1 つなので、Interoperability の IFD のタグ (0x0001, 0x0002) には GPS の名前 (`GPSLatitudeRef` など) が付く。
- `build()` は元のバイト列をそのまま再現するのではなく、配置を詰め直す (隙間は無くなり、オフセットは変わる)。build と同じ並べ方 (各 IFD のタグは番号順で、その直後に IFD の外の値。最後に画像データ。2 バイト境界で隙間無し) の入力なら、手を加えない build は入力と同じバイト列になる (`tests/data` の合成データはどれもそう)。
  - MakerNote はバイト列のまま別の位置へ移るので、TIFF ヘッダからのオフセットを中に持つ形式の MakerNote は、中のオフセットが合わなくなる。
  - 次のものは書き出せず例外になる: 読んでいない IFD を指すポインタ (SubIFDs など)、IFD1 の後に続く IFD、FreeOffsets、旧 JPEG の表 (JPEGQTables など)、ExtraCameraProfiles、データの外を指すオフセット。
  - IFD0 は消せない (`addIFDRemoveList('0th')` は build で例外)。
- `exifdump.php` の `-v` は受け付けるが、出力は変わらない。
