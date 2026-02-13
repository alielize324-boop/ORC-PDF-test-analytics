\# 振り返り学習機能 仕様（MVP）



\## 目的



テスト後に「分からなかった所」を自動で抽出し、

学習者が \*\*原因→再学習→再確認\*\* まで一気通貫で進められるようにする。



---



\## ユーザー価値



\- 間違えた問題を単純に並べるだけでなく、\*\*なぜ間違えたか\*\* を可視化できる。

\- 次にやるべき学習（復習優先度）を明確化できる。

\- 「解き直し済みか」「定着したか」を追跡できる。



---



\## 対象ユーザー



\- 学習者（個人）

\- 教員/講師（クラス管理者）

\- 保護者（閲覧権限のみ）



---



\## 分類軸（見やすさ優先）



\- \*\*学年\*\*: 小1〜小6 / 中1〜中3 / 高1〜高3

\- \*\*科目\*\*: 国語 / 数学 / 英語 / 理科 / 社会

\- \*\*単元\*\*: 科目配下の詳細単元（例: 数学>一次方程式）

\- \*\*生徒\*\*: 兄弟姉妹など複数人を個別管理



UIでは「学年 → 科目 → 単元」の順にドリルダウンできる構成を推奨。



---



\## 保存フィルタ（運用効率化）



\- よく使う絞り込み（学年/科目/単元/生徒）を「保存ビュー」として登録できる。

\- 例: `中3 > 数学 > 山田太郎` をワンクリックで再表示。

\- 教員はクラス共通ビュー、保護者は閲覧専用ビューを保存可能。



---



\## Google Drive連携（自動取り込み）



\- 生徒ごとに Google Drive フォルダを分ける（例: `students/{student\_id}/{grade}/{subject}`）。

\- 指定フォルダにPDF/画像が追加されたら自動イベントで取り込み開始。

\- 命名規則に一致しないファイルは、メタデータ解析後に \*\*自動リネーム\*\*（例: `2026-02-12\_middle3\_math\_stu001.pdf`）して正規化する。

\- 取り込み後、OCR実行 → 正誤統合 → 振り返りカード生成をバッチ実行。

\- 失敗ファイルは `import\_failed` として再実行キューへ。

\- 重複取り込み防止のため `drive\_file\_id` を一意キーとして管理。



\## MVPの機能要件



\## 1. 自動抽出（OCR + 正誤データ統合）



\- OCR結果から設問番号ごとの解答を抽出。

\- 科目・学年・生徒IDをメタデータとして付与。

\- 正解データと照合し、以下を作成:

&nbsp; - 正誤

&nbsp; - 単元タグ（例: 一次方程式、確率）

&nbsp; - 難易度

&nbsp; - 配点

\- 低信頼OCRは `needs\_review=true` で人手確認キューへ。



\## 2. 振り返りカード生成



誤答1件ごとに「振り返りカード」を生成する。



\### カード項目

\- 問題ID

\- 誤答タイプ（計算ミス/概念未理解/読み間違い/時間不足 など）

\- 学習者メモ（任意）

\- AI要約（2〜3行）

\- 推奨アクション（教科書ページ、類題、動画）

\- 次回復習日（自動計算）



\## 3. 弱点の可視化



\- 単元別の正答率

\- 誤答タイプ分布

\- 復習未完了件数

\- 直近4回テストの改善トレンド



\## 4. 解き直しワークフロー



\- カードを「未着手 / 学習中 / 解き直し済み / 定着」に遷移。

\- 解き直し後の再判定を記録し、定着率を算出。

\- 一定回数連続正解で「定着」へ自動遷移。



\## 5. 通知（任意）



\- 復習期限の前日にリマインド。

\- 未着手カードが閾値を超えた場合に通知。



\## 6. OCR誤読・誤情報の修正機能（必須）



\- OCR結果や設問マッピングが誤っていた場合、管理画面から手動修正できる。

\- 修正時は「修正前/修正後/修正者/修正理由/修正日時」を監査ログに保存。

\- 修正確定後、関連する振り返りカードと集計値を再計算する。

\- 重要修正（正誤反転など）は二重承認フラグを設定可能。



---



\## 非機能要件（最低ライン）



\- API応答: 一覧系 500ms以内（p95、キャッシュヒット時）。

\- 可用性: 99.5%以上（MVP目標）。

\- 監査: カード状態遷移をすべて監査ログに残す。

\- セキュリティ: `SECURITY\_BASELINE\_CHECKLIST.md` をリリースゲートとして適用する。



---



\## データモデル（最小）



\## tables



\### `test\_attempts`

\- `id`

\- `user\_id`

\- `student\_id`

\- `grade`

\- `subject`

\- `test\_id`

\- `submitted\_at`



\### `question\_results`

\- `id`

\- `test\_attempt\_id`

\- `question\_id`

\- `is\_correct`

\- `score`

\- `ocr\_confidence`

\- `needs\_review`



\### `retrospective\_cards`

\- `id`

\- `user\_id`

\- `question\_result\_id`

\- `error\_type`

\- `ai\_summary`

\- `recommended\_action`

\- `status` (`todo|doing|redo\_done|mastered`)

\- `next\_review\_at`

\- `resolved\_at`



\### `retrospective\_notes`

\- `id`

\- `retrospective\_card\_id`

\- `author\_user\_id`

\- `note`

\- `created\_at`



\### `drive\_import\_jobs`

\- `id`

\- `student\_id`

\- `drive\_file\_id`

\- `original\_file\_name`

\- `normalized\_file\_name`

\- `source\_folder\_path`

\- `status` (`queued|processing|done|import\_failed`)

\- `ocr\_started\_at`

\- `ocr\_completed\_at`

\- `error\_message`



\### `ocr\_corrections`

\- `id`

\- `question\_result\_id`

\- `before\_value`

\- `after\_value`

\- `reason`

\- `corrected\_by`

\- `corrected\_at`



---



\## API（例）



\- `GET /api/retrospective/cards?status=todo\&grade=middle3\&subject=math\&student\_id=stu\_001`

\- `PATCH /api/retrospective/cards/:id/status`

\- `POST /api/retrospective/cards/:id/notes`

\- `GET /api/retrospective/insights?range=last\_4\_tests\&grade=middle3\&subject=math`

\- `GET /api/drive-import/jobs?student\_id=stu\_001\&status=processing`

\- `POST /api/retrospective/corrections`

\- `GET /api/retrospective/saved-views`



\### APIルール

\- 全エンドポイントで認可チェック必須。

\- 重要な業務ロジック判定はサーバー側のみ。

\- レートリミット適用。

\- ログに答案本文やAPIキーを出力しない。



---



\## 受け入れ基準（Acceptance Criteria）



1\. テスト取り込み後、誤答に対してカードが自動生成される。

2\. 学習者がカード状態を更新でき、履歴が監査ログに残る。

3\. ダッシュボードで単元別正答率と誤答タイプ分布が表示される。

4\. OCR低信頼データは自動でレビュー対象として分離される。

5\. セキュリティ基準違反（認可漏れなど）がある場合、リリース不可。

6\. Google Driveに追加されたPDFが自動で取り込まれ、命名規則が自動正規化される。

7\. OCR誤読の修正後、振り返りカードと集計値が再計算される。

8\. 保存ビューで学年/科目/単元/生徒の絞り込みを再利用できる。



---



\## 実装優先順位（2週間MVP）



\### Week 1

\- データモデル作成

\- カード自動生成バッチ

\- カード一覧API + 状態更新API



\### Week 2

\- ダッシュボード最小版

\- 解き直しフロー

\- 通知（メールまたはアプリ内）

\- 監査ログとリリースゲート統合



---



\## 将来拡張



\- 教員向け「クラス共通の誤答原因」レポート

\- 生徒ごとの最適復習間隔（簡易SRS）

\- Geminiによる個別フィードバック文面の自動調整



