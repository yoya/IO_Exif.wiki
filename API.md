[[Home]] > [[機能|API]]

# 機能

クラスごとのプロパティとメソッドの一覧です。IFD とタグの持ち方は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_Exif

| メソッド | 内容 |
|---|---|
| `parse($exifData)` | `Exif\0\0` で始まるデータを読む。ヘッダが違うと例外 |
| `build()` | `IFDs` から `Exif\0\0` で始まるデータを作って返す。書き出せないものがあると例外 ([設計](https://github.com/yoya/IO_Exif/wiki/Design) の「既知の制限」) |
| `dump($opts = array())` | IFD とタグを表示する。`$opts['name']` でタグ名を付ける。`$opts['hexdump']` で、ヘッダの行とその 14 バイト、各 IFD (個数・エントリ・次の IFD の位置)、各タグのエントリ (12 バイト) と IFD の外の値を 16 進ダンプで添える |
| `addIFDRemoveList($ifdName)` | `build()` で書き出さない IFD を足す (`'GPSInfo'` など) |

| プロパティ | 内容 |
|---|---|
| `exifData` | `parse()` に渡したデータ |
| `byteOrder` | 1: MM (ビッグエンディアン), 2: II (リトルエンディアン) |
| `IFDs` | IFD 名 → `IO_Exif_IFD` |
| `IFDRemoveList` | `addIFDRemoveList()` で足した IFD 名 → `true` |
| `IO_Exif::IFD_OFFSET_BASE` | 6 (`Exif\0\0` の長さ) |

## サンプル

| ファイル | 内容 |
|---|---|
| `sample/exifdump.php -f <file> [-n] [-h] [-v]` | `dump()` の出力。`-n` でタグ名、`-h` で 16 進ダンプ。`-v` は受け付けるが出力は変わらない |
| `sample/exifrebuild.php -f <file> > <out>` | parse して `build()` した結果を書き出す。`-f -` で標準入力。例外はメッセージを標準エラーに出して終了コード 1 |

## IO_Exif_IFD

| プロパティ | 内容 |
|---|---|
| `ifdName` | IFD 名 |
| `baseOffset` / `baseSize` | IFD 本体の位置 (データの先頭から) と大きさ |
| `extendOffset` / `extendSize` | IFD の外に置かれた値の範囲 (データの先頭から)。無ければ `null` |
| `tagTable` | タグ番号 → `IO_Exif_Tag` |
| `tagEntryOffsetTable` | タグ番号 → 12 バイトのエントリの位置 (データの先頭から)。`dump()` の 16 進ダンプで使う |

| メソッド | 内容 |
|---|---|
| `dump($opts)` | IFD を表示する。`$opts['indent']` が必要 (`IO_Exif::dump()` が入れる)。16 進ダンプは `$opts['hexdump']` と、`IO_Exif::dump()` が入れる `$opts['hexdumpBit']` (元のデータを入れた `IO_Bit`) があるときだけ出す |
| `IO_Exif_IFD::getIFDNameTable()` | IFD へのポインタのタグ → IFD 名 (`0x8769 => 'Exif'`, `0x8825 => 'GPSInfo'`, `0xA005 => 'Interoperability'`) |
| `IO_Exif_IFD::Factory($bit, $baseOffset, $ifdName, $parentOffsets = [])` | IFD とその先の IFD を読み、IFD 名 → `IO_Exif_IFD` の配列を返す (`parse()` の中で使う) |
| `makeTagTable($bit, $baseOffset, $parentOffsets = [])` | タグの表を読む (`Factory()` の中で使う) |
| `IO_Exif_IFD::sortIFDsByBaseOffset(&$IFDs)` | IFD の配列を `baseOffset` の順に並べる |

## IO_Exif_Tag

| プロパティ | 内容 |
|---|---|
| `type` | 型の番号 (1〜12、129) |
| `count` | 個数 |
| `offset` | 値の位置 (TIFF ヘッダから)、または IFD へのポインタ。無ければ `null` |
| `data` | 値 ([設計](https://github.com/yoya/IO_Exif/wiki/Design) の「IO_Exif_Tag」) |

| メソッド | 内容 |
|---|---|
| `IO_Exif_Tag::getTagName($id)` | タグ名。表に無ければ `(Unknown)` |
| `IO_Exif_Tag::getTagNameTable()` | タグ番号 → タグ名 |
| `IO_Exif_Tag::getTypeNameTable()` | 型の番号 → 型名 (`BYTE` など) |
| `IO_Exif_Tag::getElementSizeTable()` | 型の番号 → 1 個のバイト数 |
| `IO_Exif_Tag::getDataSize($type, $count)` | 値のバイト数。知らない型は例外 (`parse()` は知らない型のタグを `raw` に持つので、ここを通らない) |
| `IO_Exif_Tag::Factory($tagType, $tagCount, $tagOffset, $tagData, $byteOrder)` | タグを作る。`$tagData` (値のバイト列) を `data` に直す |
| `buildData($byteOrder)` | `data` を値のバイト列にする (詰め物なし) |
| `dump($opts)` | 型・個数・位置・値を 1 行で表示する |

## IO_Exif_Bit

`IO_Bit` のメソッドに加えて、次のものがあります。

| メソッド | 内容 |
|---|---|
| `setByteOrder($byteOrder)` / `getByteOrder()` | バイトオーダー (1: MM, 2: II) |
| `getByteOffset()` | バイト単位の位置 |
| `setByteOffset($offset, $writeMode = false)` | 読み込みでは位置を移す。`$writeMode` が `true` なら、足りない分を NUL で埋めて伸ばす (戻る位置は例外) |
| `getBYTE()` `getSHORT()` `getLONG()` `getRATIONAL()` `getSBYTE()` `getSSHORT()` `getSLONG()` `getSRATIONAL()` `getFLOAT()` `getDOUBLE()` | 型ごとの読み込み (RATIONAL は `[分子, 分母]`) |
| `getASCII($len)` `getUNDEFINED($len)` | バイト列の読み込み |
| `putBYTE($v)` `putSHORT($v)` `putLONG($v)` `putRATIONAL($v)` `putSBYTE($v)` `putSSHORT($v)` `putSLONG($v)` `putSRATIONAL($v)` `putFLOAT($v)` `putDOUBLE($v)` | 型ごとの書き込み |
| `putASCII($v, $len)` `putUNDEFINED($v, $len)` | バイト列の書き込み |
| `alignNBytes($nBytes)` | 位置が `$nBytes` の倍数になるまで NUL を書く |
