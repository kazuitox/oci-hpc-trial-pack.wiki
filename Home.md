Welcome to the oci-hpc-trial-pack wiki!

# ロードマップ

| 種別 | 変更レベル | 概要 | 詳細 | 優先度 | ステータス | ブランチ | 対象バージョン | 作成日 | 完了日 | 備考
|-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
|不具合修正 | Patch | FSS作成時、DNSエントリ無効設定でResource ManagerのPlanが失敗する | create_fss = true かつ dns_entries = false の場合、DNSレコードは作成されないが、locals.tfで oci_dns_rrset.fss-dns-round-robin[0].domain を参照するため Invalid index が発生する。DNS無効時はFSSマウントターゲットのIPアドレスを参照するよう条件分岐を修正する。 | 中 | 完了 | fix/fss-ip-mount-without-dns | 未定 | 2026/08/24 | 2026/08/24 | |
|不具合修正 | Patch | Open OndemandのVNCのデスクトップ環境について | 利用するOSに合わせてデフォルト値を適用する | 低 | 対応中 | fix/ood-vnc-desktop-default-by-os | 未定 | 2026/08/24 | - | |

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
