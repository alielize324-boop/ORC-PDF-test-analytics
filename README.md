# ORC-PDF-test-analytics

このリポジトリには、以下のドキュメントを保存しています。

- `SECURITY_BASELINE_CHECKLIST.md`  
  OCR + AI分析アプリを「動くけど危険」な状態にしないための最低セキュリティ基準。
- `RETROSPECTIVE_LEARNING_FEATURE_SPEC.md`  
  テスト後の「分からなかった所」を振り返る学習機能のMVP仕様。
- `mockups/retrospective-dashboard-mockup.html`  
  振り返り学習ダッシュボードの画面モックアップ（UIイメージ確認用）。
- `mockups/test-import-correction-mockup.html`  
  取り込み済みテスト情報（OCR結果）を手動修正する画面モックアップ。

## GitHub保存（反映）手順

```bash
git add .
git commit -m "docs: add security and retrospective learning specs"
git push origin <branch-name>
```

> すでにコミット済みの場合は `git push` のみで反映できます。


## 運用前提（現行仕様）

- 生徒ごとに Google Drive フォルダを分けてPDFを保存。
- フォルダにPDF/画像が追加されると、自動でOCR取り込みを開始。
- 画面は学年・科目・単元・生徒で絞り込み可能な想定。

- Drive取込時、命名規則に合わないファイルは自動リネームして正規化。
- 保存ビュー（学年/科目/単元/生徒）を再利用可能。
- OCR誤読があった場合に管理画面から修正し、集計を再計算。
