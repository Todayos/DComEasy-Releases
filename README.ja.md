# DComEasy

![DComEasy — Windows OPC DA / DCOM の設定・診断ツール](assets/banner-en.svg)

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> · <a href="README.md">English</a> · <strong>日本語</strong>
</p>

<p align="center">
  <a href="https://github.com/Todayos/DComEasy-Releases/releases/download/v2.1.1/DComEasy-Setup-v2.1.1.exe"><strong>v2.1.1 オフラインインストーラー</strong></a>
  · <a href="RELEASE_NOTES-v2.1.1.en.md">リリースノート（英語）</a>
  <br>
  <a href="docs/usage.en.md">ユーザーガイド（英語）</a>
  · <a href="docs/client-server.en.md">クライアントとサーバーの設定（英語）</a>
  · <a href="docs/faq.en.md">よくある質問（英語）</a>
  · <a href="https://github.com/Todayos/DComEasy-Releases/issues">不具合報告・お問い合わせ</a>
</p>

DComEasy は、産業現場での導入、試運転、保守に向けた Windows 用の OPC DA / DCOM 設定・診断ツールです。環境診断、DCOM アクセス権限の設定、OPC DA 接続テスト、タグの監視、ネットワークチェック、診断レポートの作成を、ひとつの画面で行えます。

**2 台の PC で使う場合**、クライアント側でサーバーの IP アドレスを入力し、接続と読み取りをテストします。OPC サービス、DCOM 権限、受信規則はサーバー側で確認します。[設定例と手順（英語）](docs/client-server.en.md)

> [!TIP]
> **完全オフライン対応**：DComEasy のインストール、ライセンス認証、およびすべてのローカル機能は、インターネット接続なしで利用できます。

> [!IMPORTANT]
> DComEasy はプロプライエタリソフトウェアです。このリポジトリは、公式リリース、ユーザードキュメント、不具合報告のために公開しており、製品のソースコードは含まれていません。ソフトウェアのダウンロードまたは使用により、リリースパッケージに同梱されたライセンス条項に同意したものとみなされます。

## 動作デモ

ローカル環境の診断と修復、RPC 通信の確認、OPC DA サーバーへの接続、トレンドとサンプル一覧の確認までを紹介します。英語版の画面とサンプルデータを使用しています。

<p align="center">
  <img src="assets/quick-start-en-US.gif" alt="DComEasy の診断、ネットワークの確認、接続テスト、サンプル一覧" width="960">
</p>

## 主な機能

- <img src="assets/icon-diagnosis.svg" width="20" height="20" alt=""> **構成診断** 実行ユーザー、基本設定、DCOM 権限、OPC コンポーネントの状態を確認できます。青字の提案を選択すると対処手順が開きます。
- <img src="assets/icon-users.svg" width="20" height="20" alt=""> **ユーザー管理** OPC 資格情報の検証、管理対象のローカルアカウントの作成・削除、保存した資格情報の消去に対応します。既存のパスワードは変更しません。
- <img src="assets/icon-components.svg" width="20" height="20" alt=""> **環境の修復** 診断結果に応じて、OPC コンポーネントの修復、OPCEnum の起動、既定のプロトコルの復元、DLL の登録を個別に選択できます。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **設定の適用** 認証レベル、プロトコルの優先順位、権限の変更をプレビューできます。適用中は進行状況と経過時間を表示します。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **構成テンプレート** Pro と Enterprise では設定と資格情報を暗号化した `.dc` ファイルに保存できます。インポートは下書きに反映され、IP アドレスやファイアウォール規則は変更されません。
- <img src="assets/icon-connection.svg" width="20" height="20" alt=""> **接続テスト** OPC DA サーバーを検索するか、ProgID または CLSID を入力します。テストは途中でキャンセルできます。成功時はノードを表示し、失敗時は原因やエラーコード、対処方法を表示します。
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **接続履歴** 成功、失敗、タイムアウト、キャンセルの履歴を確認し、接続先の再利用や履歴の削除ができます。パスワードは履歴に保存されません。
- <img src="assets/icon-connection.svg" width="20" height="20" alt=""> **ノードの参照と監視** 完全な ItemID での検索、単発の読み取り、複数タグの一括更新に対応します。ノードを更新しても監視リストは維持されます。
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **監視タスク** トレンドで収集時刻、サーバー時刻、品質コードを比較できます。サンプル一覧は収集時刻ごとに 1 行、タグごとに 1 列で、コピーと CSV 出力に対応します。イベント発生時には PDF と詳細 CSV を保存します。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **ネットワーク診断** Ping、TCP 135、RPC を個別に確認します。OPC ユーザーを検証してサーバーを指定すると、OPCEnum と OPC サーバーの動的ポートも確認できます。診断は個別にキャンセルできます。
- <img src="assets/icon-settings.svg" width="20" height="20" alt=""> **ローカルファイアウォール** ローカル IP とクライアントの IPv4 アドレス、範囲、CIDR で受信規則を管理します。OPC 用の規則は動的 RPC ポートに対応します。TCP、UDP のポート範囲も指定できます。
- <img src="assets/icon-report.svg" width="20" height="20" alt=""> **診断レポート** 診断結果、集計、修復の提案、検査の詳細を出力します。Free では透かし付き PDF、Pro と Enterprise では透かしなしの PDF または単体で閲覧できる HTML を利用できます。
- <img src="assets/icon-language.svg" width="20" height="20" alt=""> **表示言語** サイドバーで簡体字中国語と英語を切り替えられます。レポートと CSV の見出しにも反映されます。

## オフラインライセンス認証

クライアントは常にオフラインライセンス認証を使用し、導入先で Web サイトやインターネットへの接続は必要ありません。すべての公式リリースにこのライセンス方式が適用されます。未認証の場合は Free エディションとして動作し、有効なアクティベーションコードを入力すると、Pro または Enterprise に割り当てられた機能が有効になります。

| エディション | 認証要件 | 現在利用できる機能 |
|---|---|---|
| Free | コード不要 | 診断、ユーザー検証、変更のプレビュー、OPC DA サーバーの検索、基本的な接続と参照、単発の読み取り、ネットワーク診断、履歴、ログ。PDF には Free の透かしが入ります。 |
| Pro | 32 文字の Pro アクティベーションコード | すべての機能。PDF・HTML レポートは透かしなし |
| Enterprise | 32 文字の Enterprise アクティベーションコード | 現在は Pro と同等。将来個別に調整できるよう、権限は別途管理されます |

32 文字のアクティベーションコードには、エディション、固有のライセンス ID、申請情報のダイジェスト、期限の情報が含まれます。初回認証期限は新しいデバイスでの認証に適用されます。認証後は利用期限まで使用できます。永久ライセンスには利用期限がありません。

### 無料の Pro アクティベーションコード

以下の無料 Pro コードから 1 つ選んでください。初回認証と利用はいずれも、デバイスの現地時間で **2027-02-28** の終日まで可能です。翌日午前 0 時に 3 つのコードはすべて失効します。Free 版の基本機能は引き続き利用できます。

右列の **32 文字のアクティベーションコード** をコピーし、**License**（英語表示）画面でいずれかの入力欄に貼り付けます。8 つの欄に 4 文字ずつ入ったことを確認し、**Activate** を選択します。ハイフンは区切り用で、入力は不要です。ハイフンを含むコードもそのまま貼り付けられます。

| ライセンス ID | アクティベーションコード |
|---|---|
| PRO-0000001572 | `4453E2HQ0000C92KNHW375HGE65N6877` |
| PRO-0000001573 | `4453E2HQ0000C9AKNHW375MEBMQW8TK7` |
| PRO-0000001574 | `4453E2HQ0000C9JKNHW375H823SY3KHR` |

## 動作要件

- 64 ビット版 Windows に対応しています。OPC DA および関連する COM コンポーネントとの互換性のため、DComEasy は 32 ビットプロセスとして動作します。
- インストールと実行には管理者権限が必要です。
- 必要な .NET ランタイムを含む、完全なオフラインインストーラーを使用してください。
- 接続テストには、アクセス可能な OPC DA サーバーと、その環境で有効な OPC ユーザーの認証情報が必要です。

## ダウンロードとインストール

1. [DComEasy-Setup-v2.1.1.exe](https://github.com/Todayos/DComEasy-Releases/releases/download/v2.1.1/DComEasy-Setup-v2.1.1.exe) をダウンロードし、[リリースページ](https://github.com/Todayos/DComEasy-Releases/releases/tag/v2.1.1) の SHA-256 と照合します。
2. インストーラーを管理者として実行します。
3. スタートメニューから DComEasy を起動し、案内に従って管理者権限で実行します。

新しいバージョンをインストールする際に、旧バージョンを事前にアンインストールする必要はありません。DComEasy を終了し、新しいインストーラーを管理者として実行してください。インストール先の選択画面には現在のインストール先が表示されます。そのまま指定すると上書き更新でき、別の空のフォルダーを選ぶこともできます。ライセンスの状態、ログ、接続履歴、ユーザー所有のファイルは保持されます。

このリポジトリの GitHub Releases で公開されたインストーラーを使用してください。出所不明のインストーラーをダウンロードしたり、インストールフォルダー内の実行ファイルだけをコピーしたりしないでください。

ダウンロード先のフォルダーで PowerShell を開き、`Get-FileHash .\DComEasy-Setup-v2.1.1.exe -Algorithm SHA256` を実行します。値が一致しない場合はインストーラーを実行しないでください。

詳しい操作方法は、[ユーザーガイド（英語）](docs/usage.en.md)を参照してください。

## 不具合報告・機能の提案

[既知の問題 · 同じ PC 上の Matrikon でノードの参照時や再接続時に `0x800703FA` が発生する場合（英語）](docs/known-issues/opc-da-local-0x800703fa.en.md)

新しい Issue を作成する前に、[既存の Issue](https://github.com/Todayos/DComEasy-Releases/issues) を検索してください。同じ内容が見つからない場合は、次のテンプレートを使用してください。

- [不具合を報告する](https://github.com/Todayos/DComEasy-Releases/issues/new?template=bug_report.yml)
- [機能を提案する](https://github.com/Todayos/DComEasy-Releases/issues/new?template=feature_request.yml)

DComEasy のバージョン、Windows のバージョン、再現手順、期待した結果、実際の結果を記載してください。スクリーンショットやログから、アカウント名、ホスト名、IP アドレスなどの機密情報を削除してください。パスワードは送信しないでください。

## 著作権とライセンス

Copyright © 2026 Todayos. All rights reserved.

DComEasy はプロプライエタリソフトウェアです。すべての公式リリースでオフラインライセンス認証が有効になっています。未認証の場合は Free エディションの基本機能のみ利用でき、Pro と Enterprise の機能には有効なアクティベーションコードが必要です。このリポジトリの公開は、ソースコードの改変、再販売、再配布の権利を許諾するものではありません。ソフトウェアの使用には、各リリースパッケージに同梱されたライセンス条項が適用されます。サードパーティ製コンポーネントには、それぞれのライセンス条項が適用されます。
