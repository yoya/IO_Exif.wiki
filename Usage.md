[[Home]] > [[利用方|Usage]]

# 利用方

プロパティとメソッドの一覧は [[機能|API]]、IFD とタグの持ち方は [[設計|Design]] にあります。
例は IO_Exif のディレクトリで、`test/` のファイルを使って動かしたものです。

## exifdump.php

IFD とタグをダンプします。`-n` でタグ名を付けます。

```
% php sample/exifdump.php -n -f test/IMG_0905.exif
IFD:0th
    BaseOffset:14 BaseSize:110
    ExtendOffset:128 ExtendSize:70
    TagTable:(count=9)
        0x010F(Make): Type:ASCII Count:6 Offset:122 Data:Apple 
        0x0110(Model): Type:ASCII Count:14 Offset:128 Data:iPhone 6 Plus 
        0x0112(Orientation): Type:SHORT Count:1 Data: [0]1
        0x011A(XResolution): Type:RATIONAL Count:1 Offset:142 Data: [0]72/1=72
(omit)
        0x8769(Exif IFD Pointer): Type:LONG Count:1 Offset:192
IFD:Exif
    BaseOffset:198 BaseSize:110
    ExtendOffset:312 ExtendSize:40
    TagTable:(count=9)
        0x9000(ExifVersion): Type:UNDEFINED Count:4 Data:0221
(omit)
        0xA002(PixelXDimension): Type:LONG Count:1 Data: [0]640
        0xA003(PixelYDimension): Type:LONG Count:1 Data: [0]480
        0xA406(SceneCaptureType): Type:SHORT Count:1 Data: [0]0
```

`-f` には `Exif\0\0` で始まるファイルを渡します。JPEG は読めません。

## 値を読む

```php
require_once 'IO/Exif.php';

$exif = new IO_Exif();
$exif->parse(file_get_contents('test/IMG_1474.exif'));

$ifd0 = $exif->IFDs['0th'];
echo rtrim($ifd0->tagTable[0x0110]->data, "\0"), PHP_EOL;   // Model (ASCII は NUL 付き)
echo $exif->IFDs['Exif']->tagTable[0xA002]->data[0], PHP_EOL; // PixelXDimension

// GPS の緯度 (度・分・秒の RATIONAL 3 個) を 10 進の度に直す
$gps = $exif->IFDs['GPSInfo']->tagTable;
$deg = 0;
foreach ($gps[0x0002]->data as $i => $r) {   // GPSLatitude
    $deg += ($r[0] / $r[1]) / pow(60, $i);
}
echo rtrim($gps[0x0001]->data, "\0"), " ", round($deg, 6), PHP_EOL;  // GPSLatitudeRef
```

```
iPhone 6 Plus
1600
N 36.756047
```

## タグの一覧

```php
require_once 'IO/Exif.php';

$exif = new IO_Exif();
$exif->parse(file_get_contents('test/IMG_0905.exif'));
foreach ($exif->IFDs as $ifdName => $ifd) {
    foreach ($ifd->tagTable as $tagNo => $tag) {
        if ($tag->data === null) {
            continue;  // IFD へのポインタ
        }
        if ($tag->type === 2) {         // ASCII
            $value = rtrim($tag->data, "\0");
        } else if ($tag->type === 7) {  // UNDEFINED
            $value = bin2hex($tag->data);
        } else {
            $value = json_encode($tag->data);
        }
        echo "$ifdName ", IO_Exif_Tag::getTagName($tagNo), " $value\n";
    }
}
```

```
0th Make Apple
0th Model iPhone 6 Plus
0th Orientation [1]
0th XResolution [[72,1]]
(omit)
Exif ComponentsConfiguration 01020300
Exif FlashpixVersion 30313030
Exif ColorSpace [1]
Exif PixelXDimension [640]
Exif PixelYDimension [480]
Exif SceneCaptureType [0]
```

## JPEG から読む

JPEG の APP1 (FF E1) から `Exif\0\0` で始まる中身を切り出して渡します。

```php
require_once 'IO/Exif.php';

function jpegExifData($jpeg) {
    $offset = 2;  // SOI (FF D8) の後
    while ($offset + 4 <= strlen($jpeg) && $jpeg[$offset] === "\xFF") {
        $marker = ord($jpeg[$offset + 1]);
        if ($marker === 0xDA) {  // SOS: ここから画像データ
            break;
        }
        $len = unpack('n', substr($jpeg, $offset + 2, 2))[1];
        $body = substr($jpeg, $offset + 4, $len - 2);
        if ($marker === 0xE1 && substr($body, 0, 6) === "Exif\0\0") {
            return $body;
        }
        $offset += 2 + $len;
    }
    return null;
}

$exif = new IO_Exif();
$exif->parse(jpegExifData(file_get_contents('test/IMG_0905.jpg')));
echo rtrim($exif->IFDs['0th']->tagTable[0x010F]->data, "\0"), PHP_EOL;  // Make
```

```
Apple
```

## 書き換えて書き出す

`data` を書き換えて `build()` すると、その値で書き出されます。個数は `data` から決まります。
`addIFDRemoveList()` で指定した IFD は、それを指すタグと一緒に書き出しません。

```php
require_once 'IO/Exif.php';

$exif = new IO_Exif();
$exif->parse(file_get_contents('test/IMG_1474.exif'));
$ifd0 = $exif->IFDs['0th'];
$ifd0->tagTable[0x0112]->data = [6];                  // Orientation (SHORT)
$ifd0->tagTable[0x0131]->data = "IO_Exif\0";          // Software (ASCII、個数は build で決まる)
$exif->addIFDRemoveList('GPSInfo');                   // GPS の IFD と 0x8825 を消す
$out = $exif->build();                                // "Exif\0\0" から始まるデータ

$exif2 = new IO_Exif();
$exif2->parse($out);
echo implode(",", array_keys($exif2->IFDs)), PHP_EOL;
$tag = $exif2->IFDs['0th']->tagTable[0x0131];
echo $exif2->IFDs['0th']->tagTable[0x0112]->data[0], " ", $tag->count, " ", rtrim($tag->data, "\0"), PHP_EOL;
```

```
0th,Exif
6 8 IO_Exif
```

元の IFDs は `0th,Exif,GPSInfo` です。`test/` の `IMG_0905.exif` と `IMG_1474.exif` は、何も変えずに `build()` すると元と同じバイト列になります。

## サムネイルを取り出す

IFD1 の JPEGInterchangeFormat (0x0201) と JPEGInterchangeFormatLength (0x0202) がサムネイルの位置と長さです。
位置は TIFF ヘッダからなので、`IO_Exif::IFD_OFFSET_BASE` (6) を足します。

```php
require_once 'IO/Exif.php';

$data = file_get_contents('test/CA3G0035.EXIF');
$exif = new IO_Exif();
$exif->parse($data);
$ifd1 = $exif->IFDs['1th']->tagTable;
$offset = $ifd1[0x0201]->data[0];  // JPEGInterchangeFormat
$length = $ifd1[0x0202]->data[0];  // JPEGInterchangeFormatLength
$thumb = substr($data, IO_Exif::IFD_OFFSET_BASE + $offset, $length);
echo bin2hex(substr($thumb, 0, 2)), " ", strlen($thumb), PHP_EOL;
```

```
ffd8 5854
```
