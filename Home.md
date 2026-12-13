# 紹介

IO_Exif は、Exif (JPEG の APP1 に入る `Exif\0\0` + TIFF 構造) を解釈・ダンプ・書き出しする PHP ライブラリです。
IFD0 (0th)、IFD1 (1th) と、そこから指される Exif・GPS・Interoperability の IFD を読み、タグごとの型・個数・値を取り出します。
値を書き換えたり IFD を消したりして、Exif を作り直せます。
バイナリの読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_exif
```

`vendor/autoload.php` を読み込めば使えます。PHP 5.4 以上と IO_Bit (`~3.0 || ^4.0`) が必要です。

Composer を使わない場合は、IO_Exif と IO_Bit のディレクトリを include_path に入れます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_Exif.git
% php -d include_path=.:IO_Exif:IO_Bit IO_Exif/sample/exifdump.php -f IO_Exif/test/IMG_0905.exif
```

## できること

- `Exif\0\0` で始まるデータを読み、IFD (0th, 1th, Exif, GPSInfo, Interoperability) とタグを取り出す
- TIFF 6.0 の型 (BYTE, ASCII, SHORT, LONG, RATIONAL, SBYTE, UNDEFINED, SSHORT, SLONG, SRATIONAL, FLOAT, DOUBLE) を値に直す。Exif 3.0 の UTF-8 (129) はバイト列のまま扱う。バイトオーダーは MM (ビッグエンディアン) と II (リトルエンディアン)
- タグ名の表 (TIFF・Exif・GPS)
- 構造のダンプ (`sample/exifdump.php`。`-h` でヘッダ、IFD、タグのエントリと値のバイト列の 16 進ダンプ付き)
- 書き出し (`build()`): 値の書き換え、IFD の削除、サムネイルとストリップの引き継ぎ (`sample/exifrebuild.php`)

JPEG ファイルはそのまま渡せません。APP1 の中身を切り出して渡します ([[利用方|Usage]] に例があります)。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_Exif/wiki/Design) | クラスの構成、IFD とタグの持ち方、parse / build の流れ、位置の基準、既知の制限 |
| [利用方](https://github.com/yoya/IO_Exif/wiki/Usage) | exifdump.php (`-h` の 16 進ダンプ)、exifrebuild.php、値を読む・JPEG から読む・書き換えて書き出す・サムネイルを取り出すコード例 |
| [機能](https://github.com/yoya/IO_Exif/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [Exif 形式](https://github.com/yoya/IO_Exif/wiki/Format) | Exif の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki) | Exif は TIFF と同じ IFD の構造 |
| [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki) | JPEG の APP1 に Exif が入る |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_WebP](https://github.com/yoya/IO_WebP/wiki), [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki), [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki), [IO_ICC](https://github.com/yoya/IO_ICC/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

依存の無い回帰テストです。IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
