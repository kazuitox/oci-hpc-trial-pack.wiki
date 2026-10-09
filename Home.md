Welcome to the oci-hpc-trial-pack wiki!

# ロードマップ

## 追加したい機能
- 閉域網接続でのデプロイ(プロキシ対応)
- 正常性の監視・確認・通知
- Autoscalingによるインスタンス起動失敗時のInstance PoolやCluster Networkのログ取得

## 既存機能の修正
### Resouce Managerデプロイ時の挙動



### Autoscaling
- インスタンス作成失敗時に管理者にメールを送信する
- インスタンス作成・失敗を繰り返した際、Autoscalingでの作成を強制停止する
- Intel VM ShapeのHyperThreadingの無効(Instance Configuration -> Instance Pool経路のバグ)
- BM ShapeのBIOS設定によるHyperThreadingの無効
- RDMA I/Fの動作チェックの改善

### Open OnDemand
- デフォルトのジョブ投入の仕組みをDisableにし、OpenComposerのみとする
- 最新のv4.2.5へのアップデート

### OpenComposer
- Standard ShapeでIntel MPI利用時は`-genv I_MPI_COLL_EXTERNAL 0`をつける
- Historyに`Start Time`と`End Time`と`Elapsed Time`列を入れる


### Autoscaling
- Compute Cluster利用時はqueues.confで`cluster_network: false`, `compute_cluster: true`としなくてはいけない

### ストレージ関連
- 他のNFSを利用する場合にホームディレクトリとしても利用できるようにする

### その他
- opcのホームディレクトリにslurmパッケージが残る
- 計算ノードの時刻がGTMのまま

## 既知バグ
- BM.Standard.E6.Ax.192利用時にNVMeへのLVM構築で失敗する

## 進捗

種別 | 変更レベル | 概要 | 詳細 | 優先度 | ステータス | ブランチ | 対象バージョン | 備考
-- | -- | -- | -- | -- | -- | -- | -- | --
不具合修正 | Patch | FSS作成時、DNSエントリ無効設定でResource ManagerのPlanが失敗する | create_fss = true かつ dns_entries = false の場合、DNSレコードは作成されないが、locals.tf で oci_dns_rrset.fss-dns-round-robin[0].domain を参照するため Invalid index が発生する。DNS無効時はFSSマウントターゲットのIPアドレスを参照するよう条件分岐を修正する。 | 中 | 完了 | fix/fss-ip-mount-without-dns | v1.1.3 |  
不具合修正 | Patch | Open OnDemandのVNCのデスクトップ環境について | 利用するOSに合わせてデフォルト値を適用する。 | 低 | 完了 | fix/ood-vnc-desktop-default-by-os | v1.1.3 |  
機能追加 | Minor | 計算ノードへのスクラッチ追加 | instance type別に指定可能な機能として追加。 | 中 | 完了 | feature/per-instance-local-block-volume | v1.1.3 |  
不具合修正 | Patch | Amazon DCVのインストールが失敗 | Check Sum値の不具合。 | 高 | 完了 |   | v1.1.4 |  
不具合修正 | Patch | デプロイメニューで計算ノードのコア数上限が64までしか選べない | schema.yml の構造を修正し、Shapeごとに上限値を設定。 | 低 | 完了 |   | v1.2.0 |  
機能追加 | Minor | Slurmジョブのメール通知機能追加 | OCI Notificationsと連携し、ジョブの開始・終了・エラーを通知。 | 中 | 完了 |   | v1.2.0 |  
機能追加 | Minor | タグを活用したジョブごとの課金管理 | Cost Analysisで、ジョブを実行したOSユーザー別にコストを確認できる。 | 中 | 完了 | feature/slurm-user-cost-tags | v1.3.0 |  
機能追加 | Minor | ホスト名とインスタンス名の同期 | ホスト名に合わせてインスタンス名を変更。 | 中 | 完了 | fix/cluster-network-hostname-syncfix/compute-cluster-hostname-syncfix/instance-pool-hostname-sync | v1.3.0 |  
機能追加 | Minor | AMD VM ShapeのSMT無効 | Hyper-Threadingを無効化できる。 | 中 | 完了 | fix/vm-instance-pool-hyperthreading | v1.3.0 |  
機能追加 | Minor | Autoscalingの安定化 | 一定条件下で発生する計算ノード削除への対処。 | 中 | 完了 | fix/autoscale-safe-node-removal | v1.3.1 |  
修正 | Patch | OODのOCのHistory画面の調整 | Start Time、End Time、Elapsed Time 列を追加。 | 低 | 完了 | fix/opencomposer-history-times | 未定 |  
修正 | Patch | OODのOCのMPIプロファイルの修正 | Standard ShapeでIntel MPI利用時は -genv I_MPI_COLL_EXTERNAL 0 を付与。 | 低 | 対応中 | opencomposer-intel-mpi | 未定 |  
修正 | Patch | OODのダッシュボードの調整 | デフォルトのジョブ投入機能を無効化し、OpenComposerのみを利用可能とする。 | 低 | 完了 | fix/hide-ood-default-job-menus  | 未定 |  
修正 | Patch | BM ShapeのSMT無効 | インスタンス作成時に無効化する。 | 低 | 対応中 | fix/bm-smt-launch  | 未定 |  
修正 | Patch | opc のホームディレクトリにrpmファイルが残る | イメージを入れ替える。 | 低 | 対応中 | fix/compute-image-v1.4  | 未定 |  
修正 | Patch | queues.conf でのCompute Cluster指定 | compute_cluster のみ true とする。 | 低 | 対応中 | fix/compute-cluster-independent-flag | 未定 |  
機能追加 | Patch | 計算ノード作成時に管理者にメール通知する|  | 高 | 対応中 | feature/autoscaling-failure-notification|  |  
修正|Patch | Ubuntu controller利用時にautoscalingで5ノード以上をデプロイするとAnsible処理が失敗する場合がある|  | 中 | 対応完了 | fix/ubuntu-autoscale-fix-ldap-compute|  |  
不具合修正 | Patch | Autoscalingでinstance_keywordの部分一致により、別種類のノード一覧を参照・更新する可能性がある | e5とe5-liteなど接頭辞が重なるinstance_keywordが共存すると、Switch名の部分一致検索が複数行に一致し、作成・削除の失敗やtopology.confの不正な更新につながる可能性がある。標準版・軽量版・ラック対応・到達不能ノード回収の更新処理を共通のAnsibleモジュールに集約し、Switch名を完全一致で照合する。一覧の取得・展開・圧縮に失敗した場合は書き換えず、正常時はロックを保持して原子的に更新する。 | 高 | 完了 | fix/autoscaling-exact-keyword| v1.3.3 | 回帰テストを追加。2026-10-04、Ubuntuの実機環境でhpc-e6とhpc-e6-lightの共存、作成・削除の順序を変えた試験、削除後のinactive一覧の保全を確認。既存のキーワード・命名・設定形式を維持。初版の修正で発生したSLURM_CLUSTERSの空値による作成失敗も、子プロセスの環境から同変数を除外して対処済み。|

### メモ
#### Major
X.x.x
- 大きな新機能
- 既存仕様の大幅変更
- DBスキーマやAPIなど互換性に影響する変更
- UI/UXを大きく変える変更

#### Minor
x.X.x
- 独立した新機能
- 既存機能への機能追加
- 比較的大きめの改善

#### Patch
x.x.X
- バグ修正
- 軽微なUI修正
- リファクタリング
- ドキュメント修正
- 性能改善など、仕様変更を伴わないもの
