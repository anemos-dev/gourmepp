# グルメップ ストア掲載情報ドラフト

> 商標確認は完了しています。ストア登録・アップロード前に、Bundle ID、公開URL、価格・販売地域、署名を確定してください。

## 確定待ちの情報

| 項目 | 現在の状態 | 公開前に必要な対応 |
| --- | --- | --- |
| アプリ名 | グルメップ | 確定 |
| Bundle ID | `com.anemos.gourmepp` | XcodeとApple DeveloperのApp IDを一致させる |
| サポートURL | `https://gourmepp-support.pages.dev/support/` | Cloudflare Pagesで公開済み。連絡先は `anemos.dev@gmail.com` |
| プライバシーポリシーURL | `https://gourmepp-support.pages.dev/privacy/` | Cloudflare Pagesで公開済み |
| 利用規約URL | `https://gourmepp-support.pages.dev/terms/` | Cloudflare Pagesで公開済み。自動更新サブスクリプションのApp Store掲載情報にはApple標準EULAリンクも記載する |
| 価格・販売地域 | 未決定 | App Store Connectで設定 |
| SKU | 未決定 | 英数字・ハイフン・ピリオド・アンダースコアのみで、先頭に記号を置かない内部管理IDを決める |
| 著作権 | 未決定 | 例: `2026 氏名または法人名`。権利者の正式表記を確定する |

## 説明文の下書き

### サブタイトル案

行ったお店と食の思い出を、写真と一緒に記録

### プロモーション用テキスト案

気になったお店、訪れた日の記録、写真やメモを端末内でまとめて振り返れます。

### キーワード案

`飲食店記録,食べ歩き,カフェ,レストラン,食事写真,地図検索,行きたい店`

100バイト以内で、アプリ名・開発者名・他社名は含めていません。登録画面に貼り付ける前に、対象ロケールで再確認します。

### カテゴリ・年齢区分の入力方針

- 主カテゴリ案: Food & Drink
- 副カテゴリ案: Lifestyle（設定する場合）
- 年齢区分: 年齢評価質問票では、ギャンブル、広告、ユーザー間コミュニケーション、外部Web上の無制限コンテンツ、医療機能を含まない実装として回答する。算出結果はApp Store Connectで必ず確認し、必要なら実際の公開コンテンツに合わせて上方修正する。
- Kidsカテゴリには登録しない。

### 説明文案

飲食店での体験を、写真・評価・メモとともに記録するためのアプリです。

- 行きたいお店と、行ったお店を分けて管理
- 写真、評価、メニュー、メモ、タグを記録
- 地図と周辺検索でお店を探す
- コレクションとフィルターで振り返る
- CSV、EPUB、バックアップファイルでデータを書き出し
- バックアップから端末内の記録を復元

記録は端末内に保存されます。バックアップファイルには写真やメモが含まれるため、共有時は取り扱いにご注意ください。

利用規約（EULA）：https://www.apple.com/legal/internet-services/itunes/dev/stdeula/

## スクリーンショット構成案

1. ホーム — 写真付きの訪問記録一覧と検索
2. 記録詳細 — 評価、メニュー、メモ、写真
3. 地図 — 保存したお店の位置と検索
4. コレクション — タグ・目的別の整理
5. 設定 — バックアップ、復元、データ管理

撮影時は、実在人物の顔、第三者の連絡先、現在地、自宅・滞在先が特定される情報を含めないこと。

## App Privacy 回答の確認観点

現行実装では、利用者が入力した店舗名、住所、評価、メモ、タグ、写真を端末内に保存します。開発者のサーバーへ送信する機能はありません。店舗検索と地図表示にはAppleのMapKitを使用します。

App Store Connectの最終回答は、提出時点の実装、利用するSDK、Appleの最新の質問項目に合わせて再確認すること。特に、位置情報・写真・検索語句を「開発者が収集するデータ」として扱うかは、MapKit利用の実装とAppleの回答ガイドを確認して決定すること。

現行コードの確認では、開発者または広告・分析事業者による収集はありません。したがって、App Privacyの最初の質問は「データを収集しない」が候補です。ただし、公開時のSDK構成・ネットワーク実装が変わった場合は、この結論を使わず再評価します。

## 輸出コンプライアンス

`Info.plist` には `ITSAppUsesNonExemptEncryption = NO` を設定しています。現行の製品版は独自暗号を実装せず、Apple提供の機能のみを利用する前提です。暗号化SDK・独自通信・独自暗号を追加した場合は、この値を前提にせず、アップロード前に輸出コンプライアンスを再判定します。

## 公開用ポリシー原稿

公開用の日本語原稿は [PRIVACY_POLICY_JA.md](PRIVACY_POLICY_JA.md) に準備しました。App Store Connectには次を設定します。

- Support URL: `https://gourmepp-support.pages.dev/support/`
- Privacy Policy URL: `https://gourmepp-support.pages.dev/privacy/`
- Description内の利用規約（標準EULA）リンク: `https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`
- 上記の説明文は日本語の下書き。App Store Connectに登録された**すべての言語**の既存説明文末尾に同じ標準EULAリンクを追加し、独自EULAが登録されていないか確認する。登録済みローカライズはリポジトリから確認できない。

## 審査メモの下書き

- アカウント作成は不要です。
- 店舗検索はネットワーク接続と位置情報の許可がなくても、手入力による記録作成を継続できます。
- 写真、位置情報、通知は任意です。拒否しても主要な記録機能を利用できます。
- バックアップ復元は現在の端末内データを置き換えるため、アプリ内で確認を表示します。
- Pro購入画面は「設定」→「月間ごはんレポート」から開けます。月額・年額の自動更新サブスクリプションを選択でき、購入の復元、プライバシーポリシー、利用規約およびApple標準EULAへのリンクを表示します。
- Standard EULA: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/ ; Privacy Policy: https://gourmepp-support.pages.dev/privacy/ ; App Terms: https://gourmepp-support.pages.dev/terms/

## 課金の再提出前確認

- [ ] App Store Connectの対象アプリとApp IDが `com.anemos.gourmepp` に対応し、月額 `com.anemos.gourmepp.pro.monthly`・年額 `com.anemos.gourmepp.pro.annual` が同じサブスクリプショングループ内にあり、商品ID・1か月／1年の期間・価格・販売地域・オファーが一致することを確認する。IDは未確認のため推測で変更しない。
- [ ] 各サブスクリプションの審査用スクリーンショットと必要なローカライズ・価格を登録し、新しいビルドをアップロードして対象バージョンと商品を審査に提出する。
- [ ] Paid Apps Agreement、銀行口座、税務情報の状態を確認し、必要な手続きはAccount Holderが内容を確認して実施する。Finance Case-ID 23194431の回答を確認する。
- [ ] Sandboxで実機のiPadを含め両プランの取得・購入・復元・キャンセル・オファー対象／対象外を検証する。設定の変更がSandboxに反映されるまで時間がかかる場合がある。

## 公開直前チェック

- [x] 商標確認が完了している
- [x] アプリ名・Bundle ID・バックアップUTI・Pro商品IDを `Gourmepp` / `com.anemos.gourmepp` 系で統一した（旧 `.gohanbackup` は読み込み互換性を維持）
- [x] サポートURLとプライバシーポリシーURLが公開済み
- [x] サポートURLに、実際に連絡を受けられるメールアドレス・問い合わせフォーム・連絡先情報がある
- [ ] プライバシーポリシーの公開文面、アプリ内文面、App Privacy回答が一致する
- [ ] カテゴリ、年齢評価、SKU、著作権、価格、販売地域を確定した
- [ ] 自動更新サブスクリプションの商品ID、期間、通常価格（月額480円／年額4,500円）、初回オファー価格（月額320円×12回／年額2,980円）をアプリとApp Store Connectで一致させる
- [ ] `ITSAppUsesNonExemptEncryption` の申告が提出ビルドのSDK構成と一致する
- [ ] App Privacy回答を最新の実装・SDKに照らして確認した
- [ ] 実機で `RELEASE_QA.md` を完了した
- [ ] スクリーンショットが実際のビルドと一致する
