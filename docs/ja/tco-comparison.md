# ストレージ費用の比較 — EBS のみ構成と EBS + FSx for ONTAP 構成

移行後のデータ領域を Amazon EBS に置くか Amazon FSx for NetApp ONTAP に置くかで、月額が
どう変わるかを定価で並べます。

> **これはサンプル構成の定価計算であって、本番の見積りではありません。**
> 単価は AWS Price List API から 2026-09-13 に取得して固定した値です（ap-northeast-1）。
> 割引、既存のコミットメント、Savings Plans、EDP を含みません。
> **判断の前に AWS Pricing Calculator で確認してください。**

## 先に結論

**容量が小さいと EBS が安く、大きいと FSx for ONTAP が安くなります。** 分かれ目は
スループットキャパシティでほぼ決まり、Multi-AZ（第一世代）・512 MB/s では**論理 14.0 TiB**、
Single-AZ（第一世代）・512 MB/s では**論理 6.5 TiB**でした。

> **この逆転は階層化が効くこと（`auto` ポリシー）を前提にしています。**
> **ブロック（iSCSI / NVMe の LUN）では前提が成立しないことが多く、その場合は逆転点が
> 存在しません。** 先に
> [ブロックストレージにおける階層化前提の不成立](#ブロックストレージにおける階層化前提の不成立)
> を読んでください。

| シナリオ（論理容量 / 5,000 IOPS / 512 MB/s） | EBS のみ | EBS + FSx for ONTAP | 差 |
|---|---|---|---|
| 1,024 GB、階層化なし（Multi-AZ） | $133.68 | $1,164.29 | +771% |
| 20,480 GB、hot 20%（Multi-AZ） | $2,001.46 | **$1,657.52** | **−17.2%** |
| 20,480 GB、hot 20%（Single-AZ） | $2,001.46 | **$908.21** | **−54.6%** |
| 51,200 GB、hot 20%（Multi-AZ） | $4,950.58 | **$2,976.14** | **−39.9%** |

月額 USD、OS ディスク（EBS gp3 50 GB）を両側に含みます。**EBS 側は gp3 です。**
gp2 / io1 / io2 / st1 / sc1 を含む全タイプは[全ボリュームタイプとの横並び](#全ボリュームタイプとの横並び)にあります。
耐久性を要件にする場合の比較対象は io2 で、[SLA と耐久性](#可用性の前提の不一致)を先に読んでください。

**小さい構成で高いのは、最小 SSD 1,024 GiB とスループットキャパシティが固定費として乗るためです。**
容量が増えると効率化と階層化で 1 論理 GB あたりの単価が下がり、どこかで逆転します。

## 全ボリュームタイプとの横並び

**gp3 と io2 だけを並べると比較になりません。** HDD の GB 単価は SSD より 1 桁安く、
**sc1 の $0.018/GB は FSx for ONTAP の容量プール $0.0476/GB より安い**です。
それでも選定の答えにならないのは、性能の形が違うためです。

同じ要件（5,000 IOPS / 512 MB/s、hot 20%、効率化 70%）で全タイプを並べます。

### 論理 2 TiB での順位

| 構成 | 月額 | 論理 1 GB あたり | 要件を満たすか |
|---|---|---|---|
| コールド HDD sc1 | $36.86 | $0.0180 | **満たさない** |
| スループット最適化 HDD st1 | $110.59 | $0.0540 | **満たさない** |
| 汎用 SSD gp3 | $214.90 | $0.1049 | 満たす |
| 汎用 SSD gp2 | $245.76 | $0.1200 | **満たさない** |
| プロビジョンド IOPS SSD io1 | $660.82 | $0.3227 | 満たす |
| プロビジョンド IOPS SSD io2 | $660.82 | $0.3227 | 満たす |
| **FSx for ONTAP（Multi-AZ）** | **$796.07** | $0.3887 | 満たす |

### 論理 50 TiB での順位

| 構成 | 月額 | 論理 1 GB あたり | 要件を満たすか |
|---|---|---|---|
| コールド HDD sc1 | $921.60 | $0.0180 | **満たさない** |
| スループット最適化 HDD st1 | $2,764.80 | $0.0540 | **満たさない** |
| **FSx for ONTAP（Multi-AZ）** | **$2,971.34** | **$0.0580** | 満たす |
| 汎用 SSD gp3 | $4,945.78 | $0.0966 | 満たす |
| 汎用 SSD gp2 | $6,144.00 | $0.1200 | **満たさない** |
| プロビジョンド IOPS SSD io1 | $7,640.40 | $0.1492 | 満たす |
| プロビジョンド IOPS SSD io2 | $7,640.40 | $0.1492 | 満たす |

**要件を満たすものの中では、2 TiB で FSx が最も高く、50 TiB で最も安くなります。**
50 TiB では論理 1 GB あたり $0.0580 で、**st1 の $0.0540 に近く、gp3 の 0.60 倍**です。

**満たさない理由は性能の上限です。**

- **sc1**: 継続して出るのは 12 MiB/s per TiB。20 TiB でも 240 MB/s で、512 MB/s に届きません
- **st1**: 継続 40 MiB/s per TiB、上限 500 MB/s。**12.5 TiB 以上でようやく 500 MB/s** です
- **st1 / sc1 共通**: **IOPS を確保できず、ブートもできません**
- **gp2**: スループットの上限が 250 MiB/s

### タイプごとに見落とすと選定を誤る条件

| タイプ | 条件 |
|---|---|
| 汎用 SSD gp3 | **バーストしない。** 確保した性能を継続して出す。IOPS は 500 IOPS/GiB、スループットは 0.25 MiB/s per IOPS が上限（2,000 MiB/s には 8,000 IOPS 必要） |
| 汎用 SSD gp2 | **性能がサイズに連動する**（3 IOPS/GiB、上限 16,000）。1 TiB 未満は 3,000 IOPS までバースト。**GB 単価は gp3 より 25% 高い** |
| プロビジョンド IOPS SSD io2 | **耐久性が 2 桁高い**（99.999%）。IOPS 単価は 32,000 と 64,000 で下がる。Block Express は 16 KiB I/O で平均 500 マイクロ秒未満 |
| プロビジョンド IOPS SSD io1 | **io2 と容量単価が同額で、耐久性は 2 桁低く、IOPS 単価は下がりません。** 価格面で新規に選ぶ理由が見つかりません |
| スループット最適化 HDD st1 | **ブート不可。小さいランダム I/O に向かない。** ベースライン 40 MiB/s per TiB |
| コールド HDD sc1 | **最安の GB 単価。ベースラインは 12 MiB/s per TiB。** ブート不可 |
| FSx for ONTAP | **スループットキャパシティはファイルシステム単位で 1 回買う。** 最小 SSD 1,024 GiB。SSD はサブミリ秒、容量プールは数十ミリ秒 |

出典: [汎用 SSD](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)、
[プロビジョンド IOPS SSD](https://docs.aws.amazon.com/ebs/latest/userguide/provisioned-iops.html)、
[HDD](https://docs.aws.amazon.com/ebs/latest/userguide/hdd-vols.html)。

**HDD を移行後のデータ領域に使えるかは I/O の形で決まります。** 大きい逐次 I/O なら
候補になり、小さいランダム I/O なら AWS 自身が SSD を推奨しています。

## 論理 1 GB あたりの実効単価

**FSx for ONTAP が確保するのは論理容量ではなく、効率化後の物理データが収まる SSD です。**
ボリュームは既定でシンプロビジョニングで、cold なデータは容量プールへ階層化されます。
論理容量を 1:1 で EBS と並べると、FSx 側にしか無い削減をゼロとして扱うことになります。

100 TB 論理で計算した容量部分の単価（床の影響を除くため大きい容量で計算）:

| SSD に置く割合（hot） | 論理 1 GB あたり | EBS gp3 との比 |
|---|---|---|
| 100%（階層化しない） | $0.1125 | FSx が 1.17 倍高い |
| 50% | $0.0690 | FSx が 1.39 倍安い |
| 20% | $0.0429 | **FSx が 2.24 倍安い** |
| 10% | $0.0342 | FSx が 2.80 倍安い |

前提: 効率化後に残る率 0.30（VM ワークロードで 70% 削減）、階層化先のメタデータを
容量プール 10 GiB につき SSD 1 GiB、SSD 使用率を推奨上限の 80% で割る。

**階層化しないと 1 論理 GB あたりでも EBS を上回ります。** 効いているのは効率化と階層化の
組み合わせで、片方だけでは逆転しません。

## 逆転する論理容量

| スループットキャパシティ | Multi-AZ（第一世代） | Single-AZ（第一世代） |
|---|---|---|
| 128 MB/s | 5.8 TiB | 2.9 TiB |
| 256 MB/s | 7.9 TiB | 4.1 TiB |
| 512 MB/s | 13.9 TiB | 6.5 TiB |
| 1,024 MB/s | 27.7 TiB | 11.6 TiB |
| 2,048 MB/s | 55.2 TiB | 23.1 TiB |
| 4,096 MB/s | 110.4 TiB | 46.1 TiB |

hot 20%、効率化後 0.30、IOPS は 3 IOPS/GB の範囲内。

**逆転点はスループット容量に比例します。** 固定費がそこに集中しているためで、
**必要以上のスループットキャパシティを確保すると、逆転する容量がそのぶん遠のきます。**

### 世代で変わるのはスループット容量の単価のみ

**世代を混ぜると、この表は読めません。** 単価が世代で分かれるのはスループットキャパシティだけで、
他の次元は同額です（ap-northeast-1、effectiveDate 2026-07-01、2026-09-14 に Price List API
で確認）。

| 次元 | 第一世代 | 第二世代 |
|---|---|---|
| スループットキャパシティ（Multi-AZ） | **$1.511**（`APN1-ThroughputCapacity.MAZ`） | **$3.148**（`APN1-ThroughputCapacity.MAZ2`） |
| スループットキャパシティ（Single-AZ） | **$0.906**（`APN1-ThroughputCapacity.SAZ_2N`） | **$2.013**（`APN1-ThroughputCapacity.SAZ_2N2`） |
| SSD ストレージ | $0.300 / $0.150 | **同額**（別 SKU、`.MAZ2:SSD` / `.SAZ_2N2:SSD`） |
| 超過 SSD IOPS | $0.0408 / $0.0204 | **同額**（別 SKU） |
| 容量プール・リクエスト | $0.0476 / $0.0238、$0.00037 / $0.0047 per 1,000 | **第二世代の usagetype が存在しません** |

**固定費の大半がスループットキャパシティなので、第二世代では逆転点が遠のきます。** 本書と
`cost_comparison.py` は第一世代（`MULTI_AZ_1` / `SINGLE_AZ_1`）のみを計算しており、
**第二世代の逆転点は算出していません。**

**世代と AZ トポロジーは独立した軸です。** 第二世代には Single-AZ 2 と Multi-AZ 2 の両方があり、
「第二世代だから Single-AZ」ではありません。デプロイタイプは**作成後に変更できません**
（[AWS](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/high-availability-AZ.html)）。

> **ブロックで使う場合、HA ペアを増やす方向には 6 組の条件が先に来ます。** 第二世代 Single-AZ は
> 1〜12 HA ペアまでスケールしますが、**iSCSI は HA ペアが 6 組以下のファイルシステムでのみ利用でき、
> NVMe/TCP は第二世代かつ 6 組以下**です（[AWS](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/supported-fsx-clients.html):
> "The iSCSI protocol is available on all file systems that have 6 or fewer high-availability pairs (HA) pairs.
> The NVMe/TCP protocol is available on second-generation file systems that have 6 or fewer HA pairs."
> 2026-09-21 に確認）。**総量の上限（12）とブロックが使える条件（6 以下）は別軸なので、
> 容量やスループットのために HA ペアを 7 組以上にすると、この移行先の前提である iSCSI を失います。**
> 本プロジェクトの検証はいずれも 1 HA ペアなので、**この境界は未実測**です。

> **必要なスループットキャパシティを帯域の割り算では決められません。** 姉妹プロジェクトの実測では、
> 同じ手順・同じテンプレート・同じ交渉結果の 3 環境が 2.64 倍に散っています
> （[実測](https://github.com/Yoshiki0705/S3-Burst-on-ONTAP-Files/blob/a97a4ec/docs/ja/verification/perf-matrix-results.md#f-3-と再現性の実測)）。
> **本シリーズでの実測は未了です。**

## 効率化と階層化が請求に効く経路

**効くのは「確保量を減らせるから」で、確保済みの容量が自動的に安くなるからではありません。**

| 機能 | 請求への効き方 | 出典 |
|---|---|---|
| 圧縮・重複排除・コンパクション | 物理データが縮み、確保すべき SSD が減る。**VM は 70% 削減が代表値** | [Managing storage capacity](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/managing-storage-capacity.html) |
| シンプロビジョニング | ボリュームは既定でシン。**確保するのはファイルシステムの SSD で、ボリュームサイズの合計ではない** | [How to size](https://aws.amazon.com/blogs/storage/how-to-size-an-amazon-fsx-for-netapp-ontap-file-system/) |
| 階層化（FabricPool） | cold を $0.0476/GB へ移す。SSD の $0.300/GB に対して 6.3 分の 1 | [同上](https://aws.amazon.com/blogs/storage/how-to-size-an-amazon-fsx-for-netapp-ontap-file-system/) |
| Snapshot | 追加料金では課金されず、確保済み SSD を消費。**削減効果は階層化とブロック共有から出る** | [同上](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/managing-storage-capacity.html) |
| FlexClone | 作成時にコピーせず、書き換えた分だけ増える | [Cloning](https://aws.amazon.com/blogs/storage/accelerate-development-refresh-cycles-and-optimize-cost-with-amazon-fsx-for-netapp-ontap-cloning) |

AWS が公表しているワークロード別の削減率（圧縮 + 重複排除）:

| ワークロード | 圧縮のみ | 重複排除のみ | 両方 |
|---|---|---|---|
| **仮想サーバー・仮想デスクトップ** | 55% | 70% | **70%** |
| 汎用ファイル共有 | 50% | 30% | 65% |
| データベース | 65〜70% | 0% | 65〜70% |
| エンジニアリングデータ | 55% | 30% | 75% |

**これは AWS の公表代表値で、このプロジェクトの実測値ではありません。** 実際の削減率は
データの内容で変わります。

## 複製を持つ場合の差

**FlexClone は作成時にデータをコピーしません。** EBS 側は Snapshot から復元した独立した
ボリュームになるため、複製ごとに全容量を確保します。

本番 2,048 GB、複製ごとの差分 10%、512 MB/s、階層化なしの場合:

| 複製の本数 | EBS の課金対象 | EBS 月額 | FSx の課金対象 | FSx 月額 |
|---|---|---|---|---|
| 0 本 | 2,048 GB | $215.18 | 2,048 GB | $1,080.83 |
| 3 本 | 8,192 GB | $860.72 | 2,662 GB | $1,080.83 |
| **5 本** | 12,288 GB | $1,291.08 | 3,072 GB | **$1,119.23** |
| 10 本 | 22,528 GB | $2,366.98 | 4,096 GB | $1,234.43 |

**この前提では 5 本で逆転します。** 差分の割合は測るべき値で、**10% という既定に根拠は
ありません。** 開発用の複製をどれだけ書き換えるかはワークロード依存です。

## 測らないと決まらない 3 つの値

**この比較の結論は、次の 3 つでほぼ決まります。どれも既定値には根拠がありません。**

| 値 | 影響 | 決め方 |
|---|---|---|
| hot / cold の比率 | 1 論理 GB あたりの単価。100% と 20% で 2.6 倍動く | AWS はアクセスログと最終アクセス時刻の分析、アプリケーション所有者への確認、パイロット運用での観測を挙げている |
| 効率化後に残る率 | 確保すべき SSD が直接変わる | 実データで測る。公表値は代表値 |
| スループットキャパシティ | 逆転点に比例。固定費の大半 | 実測。**割り算では決まらない** |

## 制約と、費用に効く非対称

### 第一世代における SSD 減設の不可

**`MULTI_AZ_1` と `SINGLE_AZ_1` は SSD 容量を後から減らせません。** 減設は第二世代のみで、
最小 9% 刻み、減設後も 80% 以下という条件が付きます
（[出典](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/storage-capacity-and-IOPS.html)）。

**つまり、効率化を請求に反映させるには最初から少なく確保する必要があります。** 多めに確保して
後から削る運用は第一世代では成立しません。**プロビジョンド IOPS を下げた後には 6 時間の
クールダウンがあり、下げる方向のみ制約されます**（姉妹プロジェクトの実測。上げる方向は無制約、
更新完了自体も `UPDATED_OPTIMIZING` に約 18 分。[ブロックプロトコルの測定ガイド](https://github.com/Yoshiki0705/S3-Burst-on-ONTAP-Files/blob/main/docs/ja/reference/block-protocol-testing-guide.md)）。

### 可用性の前提の不一致

**上の表は可用性のコミットメントが揃っていない構成を並べています。** SLA を並べると差が数値で出ます。

| 構成 | SLA（月間アップタイム） | 適用される単位 | 月間の許容ダウンタイム | 設計上の耐久性 |
|---|---|---|---|---|
| FSx for ONTAP Multi-AZ | **99.99%** | ファイルシステム 1 つ（2 AZ に active-standby） | 約 4.3 分 | 公表なし |
| FSx for ONTAP Single-AZ | **99.9%** | ファイルシステム 1 つ（1 AZ に active-standby） | 約 43.2 分 | 公表なし |
| EBS ボリューム 1 本（**gp3 / io2 いずれも**） | **99.9%** | ボリューム 1 本（Volume-Level SLA） | 約 43.2 分 | gp3: 99.8〜99.9%（年間故障率 0.1〜0.2%）<br>**io2: 99.999%（0.001%）** |
| EBS を 2 AZ 以上に配置 | **99.99%** | 2 AZ 以上に配置したボリューム全体（Region-Level SLA） | 約 4.3 分 | 同上 |

出典: [Amazon FSx SLA](https://aws.amazon.com/fsx/sla/)（2024-06-25 版）、
[Amazon EBS SLA](https://aws.amazon.com/ebs/sla/)（2022-05-31 版）、
[EBS ボリュームタイプ](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)。
許容ダウンタイムは 30 日（43,200 分）から計算した参考値です。

**ここから 3 点が出ます。**

**1. EBS の SLA はボリュームタイプで分かれません。** gp3 も io2 も Volume-Level は 99.9% です。
**分かれるのは耐久性**で、io2 の 99.999% は gp3 の 99.8〜99.9% より 2 桁高い。
**耐久性を要件にするなら比較対象は io2（構成 C）で、gp3（構成 A）ではありません。**
上の費用表で構成 C を「高 IOPS 向け」としていますが、**耐久性を揃えた比較対象でもあります。**

**2. 99.99% を EBS 側で得るには 2 AZ 以上の配置が要ります。** Region-Level SLA の条件が
「2 つ以上の AZ に配置したボリューム全体」なので、**単一ボリュームでは満たせません。**
アプリケーション側の複製が必要で、その費用と運用は上の表に含めていません。
FSx for ONTAP の Multi-AZ は**ファイルシステム 1 つで 99.99%** です。

**3. FSx for ONTAP には耐久性のパーセンテージが公表されていません。** io2 の 99.999% と
並べられる数値が無いため、**公表値からは耐久性の優劣を判定できません。** SLA は比較できますが、
耐久性は「io2 が 99.999%、FSx for ONTAP は公表なし」までが言える範囲です。

**SLA は「約束」であって「実績」ではありません。** 下回った場合の救済はサービスクレジットで、
可用性そのものの保証ではありません（[FSx](https://aws.amazon.com/fsx/sla/) /
[EBS](https://aws.amazon.com/ebs/sla/) の除外条項も参照）。

### 階層化はレイテンシと引き換え

容量プールのレイテンシは数十ミリ秒で、SSD のサブミリ秒とは別物です。
**hot 比率を下げると単価は下がりますが、cold に落ちたデータの読みは遅くなり、
リクエスト課金も乗ります**（読み $0.00037/1,000、書き $0.0047/1,000。**書きが 12.7 倍**）。

### ブート領域は EBS のまま

**FSx for ONTAP から EC2 をブートできません。** どちらの構成でも OS ディスクは EBS で、
比較の差分には出ませんが総額には残ります。

### EBS 側の無料ベースラインと上限

**EBS はボリューム 1 本ごとに 3,000 IOPS と 125 MB/s が無料で付きます。** 同じ総量を多くの
ボリュームに分けると無料分が台数だけ増えるため、EBS 側の請求は下がります。一方で
ボリューム 1 本には上限があります。

| 制約 | 値 | 出典 |
|---|---|---|
| gp3 の IOPS | 3,000〜80,000 | [CreateVolume](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVolume.html) |
| gp3 のスループット | 125〜2,000 MiB/s | [General Purpose SSD](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html) |
| gp3 のスループット対 IOPS | **確保 IOPS 1 につき 0.25 MiB/s まで**（2,000 MiB/s には 8,000 IOPS 必要） | 同上 |
| io2 の IOPS | 100〜256,000（**256,000 は Nitro 世代のみ。それ以外は 32,000**） | [CreateVolume](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVolume.html) |

`scripts/cost_comparison.py` はこの上限に反する構成を検出し、**金額を出しつつ実現不能で
あることを明示します。**

## ブロックストレージにおける階層化前提の不成立

**このドキュメントの逆転は、階層化が効くことに依存しています。** そして
**ブロック（iSCSI / NVMe の LUN）ではその前提が成立しないことが多く、成立しない場合は
逆転点が存在しません。** 先に結論の表は `auto` 前提なので、ブロックで読むときはこの節を
先に読んでください。

| 条件 | 効果 |
|---|---|
| **作成経路で既定のポリシーが違う** | コンソールは `auto`、**AWS CLI / FSx API / ONTAP CLI は `snapshot-only`**。CloudFormation や ONTAP CLI で作るブロック構成は既定が `snapshot-only` になります |
| **`snapshot-only` はアクティブなデータを階層化しない** | 対象はスナップショットだけです。**LUN の現用データは SSD に残る**ので、hot 比率の指定に意味がなくなります |
| **SSD 使用率 50% 以下では階層化されない** | `auto` と `snapshot-only` は階層化を行いません。**余裕を持って SSD を確保すると階層化が起きず、全量が SSD 単価で課金されます** |
| **SSD 使用率 90% 以上では戻らない** | 冷えたデータが読まれても SSD に戻りません。98% 以上で階層化が停止し、書き込めなくなります |
| **`auto` はランダム読みで SSD に戻す** | LUN の上のファイルシステムはランダム読みを行います。**冷えたブロックが読まれるたびに SSD へ戻るので、hot 比率は設計値ではなくホストのアクセスパターンで決まります** |
| **後処理圧縮は既定で無効** | 性能影響のため ONTAP では既定で無効で、有効化には診断権限が必要です。**公表の削減率をそのまま前提にできません** |

出典: [Volume storage capacity](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/volume-storage-capacity.html)。

### 階層化しない前提での額

論理 20 TiB / 5,000 IOPS / 512 MB/s、効率化 70% の同じ条件で:

| ポリシー | 確保 SSD | 容量プール | 月額 | EBS gp3 との比 |
|---|---|---|---|---|
| `auto`（hot 20%） | 2,150 GB | 4,915 GB | $1,652.72 | **0.83 倍（FSx が安い）** |
| **`snapshot-only`** | **7,680 GB** | **0 GB** | **$3,077.63** | **1.54 倍（FSx が高い）** |
| （参考）EBS gp3 | — | — | $1,996.66 | 1.00 |

**階層化しない前提では、論理 2 PB まで探索しても逆転する容量がありません。**
容量単価だけで FSx for ONTAP を選ぶ根拠は、ブロックでは成立しません。

### LUN 特有の前提

- **ボリュームは LUN より 5% 以上大きく取ります**（スナップショットの領域）。
  [EVS のデータストア手順](https://docs.aws.amazon.com/evs/latest/userguide/config-fsx-iscsi-datastore.html)では
  LUN をボリュームの 90% にする推奨も出ています
- **`space-allocation` を有効にしないと、ホスト側の削除で領域が返りません。**
  返らない領域は効率化と階層化の前提を崩します
  （[LUN の作成](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/create-iscsi-lun.html)）

### 期待値の置き方

**階層化による削減を見込むなら、次の 3 つを測ってから見込んでください。**

| 測るもの | 測らないと起きること |
|---|---|
| ポリシー | `snapshot-only` のまま「20% だけ SSD」と見積もると、実際は全量が SSD に載ります |
| SSD 使用率 | 50% 以下だと階層化が起きません。**確保量を増やすほど階層化しなくなる**という逆向きの関係です |
| ホストのアクセスパターン | `auto` でもランダム読みで SSD に戻ります。ブロックでは ONTAP からファイル単位のアクセスが見えません |

**このドキュメントの hot 比率はすべて入力値で、実測値ではありません。**
データベース用途では `snapshot-only` で運用する例が報告されていますが、
**これは公開された統計ではなく、運用実態としての報告です。**

## 可用性を揃えた比較（99.99%）

**上の表は可用性のコミットメントが違うものを並べています。** 揃えると額が変わります。

**EBS で Region-Level SLA の 99.99% を満たす条件は「2 つ以上の AZ にアタッチされた
ボリューム」です。** EBS には AZ をまたぐネイティブなブロック複製が無いため、2 本目を別の AZ に
置いてアタッチし、複製は自分で走らせます。

論理 20 TiB / 5,000 IOPS / 512 MB/s、月間書き込みを論理容量の 25%（5,120 GB）と仮定:

| 構成 | SLA | 月額 | 内訳 |
|---|---|---|---|
| EBS gp3 1 AZ | 99.9% | $1,996.66 | ボリューム 1 本 |
| **EBS gp3 2 AZ** | **99.99%** | **$4,095.72** | ボリューム 2 本 $3,993.32 + AZ 間転送 $102.40 |
| **FSx for ONTAP Multi-AZ** | **99.99%** | **$1,652.72** | **AZ 間の同期複製はスループットキャパシティの料金に含まれ、転送料は $0** |

**Multi-AZ 側の 3 点は AWS の一次情報で確認できます**（2026-09-21 に該当ページを通読）。

| 事実 | 出典の記述 |
|---|---|
| standby が active と別 AZ に置かれ、**書き込みが AZ 間で同期複製される** | [Availability, durability, and deployment options](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/high-availability-AZ.html): "Any changes written to your file system are synchronously replicated across Availability Zones to the standby" |
| **AZ 障害が自動フェイルオーバーの発動条件**であり、フェイルオーバーは検知から 60 秒未満、フェイルバックも通常 60 秒未満 | 同ページの Failover process。"An Availability Zone outage occurs (Multi-AZ file systems only)" |
| AZ 間複製の転送料が**スループットキャパシティの価格に含まれる** | [FSx for ONTAP Pricing](https://aws.amazon.com/fsx/netapp-ontap/pricing/): "The cost to transfer data between Availability Zones (AZs) for replication of data is included in the throughput capacity price" |

**この 3 点が、EBS 側で自前構築になる部分に対応します。** 同期複製と自動フェイルオーバーはサービスの性質で、
構築も運用も利用者側に発生しません。**ただし本検証環境の FSx for ONTAP はいずれも Single-AZ なので、
この特性はこのプロジェクトでは未実測です**（[GA 検証レポート](atx-fsxn-ga-verification.md) 5.1）。

**同じ 99.99% で比べると、この条件では FSx for ONTAP が 2.48 倍安くなります。**
1 AZ の EBS（99.9%）と比べたときは gp3 のほうが安かったので、**順位は可用性の前提で
入れ替わります。**

### 可用性を揃えても容量で順位が反転すること

**上の 20 TiB は 1 点です。容量を下げると 99.99% を揃えたままでも EBS 2 AZ が安くなります。**
逆転点は必要スループットキャパシティで動くので、**定数として引けません。**

| 必要スループットキャパシティ / IOPS | 逆転点（論理） | 論理 100 GB での比較 |
|---|---|---|
| 512 MB/s / 5,000 | 8,523 GB（8.3 TiB） | EBS 2 AZ $80.86 対 FSx for ONTAP $1,159.49（**14.3 倍**） |
| 256 MB/s / 3,000 | 4,545 GB（4.4 TiB） | $32.28 対 $694.02（21.5 倍） |
| 128 MB/s / 3,000 | 2,556 GB（2.5 TiB） | $19.98 対 $500.61（25.1 倍） |

**逆転点は 2.5〜8.3 TiB の範囲にあります。** 下回る側では、FSx for ONTAP の最小 SSD 1,024 GiB と
スループットキャパシティの床が支配します。

**下回る側で判断を決めているのは、ストレージの単価ではありません。** 上の EBS 2 AZ の額は
ストレージだけで、[数えていない 4 項目](#ebs-2-az-構成で数えていない費用)は容量に比例しません。
EC2 1 台・数十 GiB のために複製と切り替えの仕組みを自前で作って運用するなら、比較は
ストレージ対ストレージではなくなります。**「単一インスタンス専用のデータ領域だから EBS」という
判断は、AZ 障害をまたぐ要件が無い場合に限って成立します。**

再現:

```bash
python3 scripts/cost_comparison.py --data-size 100   --deployment MULTI_AZ_1 --workload vm
python3 scripts/cost_comparison.py --data-size 8523  --deployment MULTI_AZ_1 --workload vm
python3 scripts/cost_comparison.py --data-size 2556  --deployment MULTI_AZ_1 --workload vm --throughput 128 --iops 3000
```

### EBS 2 AZ 構成で数えていない費用

**上の $4,095.72 に入っていないものがあります。** 入れるとさらに開きます。

| 項目 | 内容 |
|---|---|
| 待機側の EC2 インスタンス | 複製の受け側が必要なら、その稼働費用 |
| 複製ソフトウェア | ライセンスと構築・運用。**AWS のマネージド機能ではありません** |
| フェイルオーバーの仕組み | 障害判定と切り替え。**EBS の SLA の除外条項には「recovery volume への切り替えを行わなかった場合」が含まれます** |
| 整合性の担保 | 複製が非同期なら RPO が空きます |

### 代替にならない 2 つの手段

**スナップショットは代替になりません。** Region-Level SLA の条件が「アタッチされたボリューム」
なので、スナップショットだけでは満たしません。保管料は $0.05/GB-月（アーカイブは
$0.0125/GB-月、取り出しは $0.03/GB）で、20 TiB なら $1,024.00 相当ですが、**非同期なので
RPO が空き、復元に時間がかかります。**

**EBS Multi-Attach も代替になりません。**
[同一 AZ 限定](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html)で、
io1 / io2 のみ、**ブートボリュームに使えず**、標準のファイルシステム（XFS / EXT4）は同時アクセスを
想定していないためクラスタファイルシステムが必要です。**AZ 障害には効きません。**

### Single-AZ を選ぶ場合に乗る転送料

**逆方向の非対称もあります。** FSx for ONTAP の Single-AZ は容量単価が Multi-AZ の半額ですが、
**他の AZ からアクセスすると各方向 $0.01/GB** かかります
（[料金](https://aws.amazon.com/fsx/netapp-ontap/pricing/)）。

| 月間の AZ 間アクセス量 | Single-AZ の合計 | Multi-AZ の合計 |
|---|---|---|
| 1 TiB | $923.89 | $1,652.72 |
| 10 TiB | $1,108.21 | $1,652.72 |
| 50 TiB | $1,927.41 | $1,652.72 |

**月間 37,466 GB（約 36.6 TiB）を超えると Single-AZ のほうが高くなります。** EC2 を同じ AZ に
置けば転送料は $0 です。**2022-02-23 以降に作成した Multi-AZ は、優先 AZ 以外からの
アクセスでも転送料がかかりません。**

## この比較に含めていないもの

- **EC2 インスタンス費用**: 両構成で同じ台数・同じタイプを前提にしているため差分に出ません
- **バックアップ**: FSx for ONTAP のバックアップは消費量課金。**ボリューム削除時の最終
  バックアップは既定で取られ、残ると課金が続きます**（[撤去手順](quickstart.md#スタック削除)）
- **EBS Snapshot の保存料金**: S3 に保存され、容量に応じて課金されます
- **データ転送**: AZ 間・リージョン間。Multi-AZ のノード間レプリケーションはスループット
  キャパシティの料金に含まれます
- **移行ツール**: **AWS Transform の VMware 移行エージェントは無料**なので、除外している
  のは Shift Toolkit の費用（未確認）と、移行中に両側の容量を同時に持つ期間です。ATX が
  作らせたリソースの費用は別で、Finalize 後も残る NLB は未算出のままです
  （[GA 検証レポート](atx-fsxn-ga-verification.md) の 9.9 と U17）
- **ライセンス**: OS・アプリケーションのライセンス移行条件

## 再現手順

```bash
# 既定（Multi-AZ、VM ワークロード 70% 削減、階層化なし）
python3 scripts/cost_comparison.py --data-size 20480

# 階層化して hot 20%、Single-AZ
python3 scripts/cost_comparison.py --data-size 20480 --hot-ratio 0.2 --deployment SINGLE_AZ_1

# 複製を 5 本持つ場合
python3 scripts/cost_comparison.py --data-size 2048 --clone-count 5 --clone-delta-ratio 0.10

# ワークロード別の削減率を切り替える
python3 scripts/cost_comparison.py --workload database --data-size 20480

# 固定した単価を Price List API と突き合わせる（AWS 認証が必要）
python3 scripts/cost_comparison.py --check-prices
```

**単価は 30 件すべて SKU と usagetype を持っています。** `--check-prices` は API の
`pricePerUnit` と 1 件ずつ比較し、ずれた項目名と両方の値を出して終了コード 1 で落ちます。

## 関連ドキュメント

| ドキュメント | 内容 |
|---|---|
| [機能と選定要素](ontap-capability-selection-factors.md) | **容量単価では表せない要素。FlexClone、SnapMirror、SnapLock など** |
| [移行方式の比較](migration-method-comparison.md) | どのツールで移行するか |
| [クイックスタート](quickstart.md) | 環境の構築と撤去 |
| [iSCSI セットアップ](fsxn-iscsi-setup.md) | LUN の作成とマウント |
