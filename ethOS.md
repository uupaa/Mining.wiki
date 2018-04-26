このエントリでは、ethOSの購入と、USBメモリへのインストール方法について説明します。

このエントリを実行するには、以下の環境が必要です。

- ethOS 購入手段 ( Amazon や Paypal アカウント, クレジットカード, メールアドレス )
- USB 3.0, 16GB 以上の USB メモリ ( USB 2.0 な USB メモリ は書き込み/読み込み速度の問題が発生するため使用しないでください )
- USB メモリに書き込むための環境 ( Mac or Windows or Linux )

# ethOS の購入とダウンロード

ethos は Ubuntu ベースの OS です。

ethos は $39 で販売されており、ライセンスを購入した数だけインストールが可能です。

> USBメモリ同梱版やSSD同梱版もあります。こちらは送料が別途1000円ほど必要になります

https://gpushack.com にアクセスし ethOS Digital Download を購入します。
購入方法は幾つか選択できますが、Amazon Pay または PayPal を使用すると良いでしょう。

支払いが終わると、登録したメールアドレスに[ダウンロードリンク](http://ethosdistro.com/download/)と username, password が書かれたメールが届きます。

```
Digital Download Instructions

For your convenience, the ethOS download link is available below.

Click to Download ethOS.

ethOS download username: ethos
ethOS download password: xxxxxxx
```

ethOS License Agreement に同意し、ダウンロードリンクをクリックすると `ethos-{version}.img.xz` のダウンロードが始まります。

> `{version}` の部分はその時の最新版のVersion番号になります。適時読み替えてください。
> 2018/04/22 の時点では ethos-1.3.1.img.xz になります。

# ethOS を USB メモリにインストール

ここでは Mac OS を使って USB メモリに ethos をインストールする方法について説明します。

> Windows ユーザは http://ethosdistro.com/kb/#writing-windows を参照してください。  
> Linux ユーザは http://ethosdistro.com/kb/#writing-linux を参照してください。

最新の ethOS の disk イメージ `ethos-{version}.img.xz` を用意します。

1. USB メモリを Mac に接続し、DiskUtility ツールまたは コマンドラインから `$ diskutil list` コマンドで disk番号を調べます
    - 外付けのHDD等を接続していない場合は disk2 のはずです。以下の説明では disk2 と仮定して説明します。それ以外の場合は適時読み替えてください。
2. disk 番号を調べたら一旦USBデバイスをアンマウントします。
    - DiskUtility ツールからアンマウントするか `$ diskutil unmountdisk /dev/disk2` コマンドでアンマウントできます
3. ディスクイメージを `$ gunzip ethos-{version}.img.xz` で解凍します、解凍が終わると `{ethos-version}.img` が生成されます。
4. `$ sudo dd if=ethos-{version}.img of=/dev/rdisk2 bs=1m` で USB にインストールします。数分待ちます。
    - USB メモリが disk3 の場合は、上記のコマンドの代わりに `$ sudo dd if=ethos-{version}.img of=/dev/rdisk3 bs=1m` を実行します。
    - インストールが終わると「セットしたディスクは、このコンピュータで読み取れないディスクでした。」とエラーがでるので、USB メモリを取り外します。

```
$ diskutil list                                                                                                                                                                              [~]

>  /dev/disk2 (external, physical):
>     #:                       TYPE NAME                    SIZE       IDENTIFIER
>     0:     FDisk_partition_scheme                        *15.7 GB    disk2
>     1:             Windows_FAT_32 Transcend               15.7 GB    disk2s1


$ diskutil unmountdisk /dev/disk2

> Unmount of all volumes on disk2 was successful


$ gunzip ethos-1.3.1.img.xz
$ ls ethos-*

> ethos-1.3.1.img

$ sudo dd if=ethos-1.3.1.img of=/dev/rdisk2 bs=1m

> 5001+0 records in
> 5001+0 records out
> 5243928576 bytes transferred in 194.012041 secs (27028882 bytes/sec)

> セットしたディスクは、このコンピュータで読み取れないディスクでした。
```



