# Dear me ♡ v5

## v5で追加した機能
- HOME / STUDY / RECORD / EXAM / ANALYSIS の5ページ構成と画面下部ナビゲーション
- HOMEに今日の勉強量目標（ページ・問・枚など）を保存する機能
- RECORDに科目別得点率の折れ線グラフ、模試偏差値の推移グラフを追加
- 同じ教科の前回記録との差、目標点との差を表示
- 模試記録の種類と任意の目標点を記録可能
- EXAMに志望校の目標偏差値を登録する欄を追加
- 模試偏差値2回以上・目標偏差値・入試日が揃った場合のみ合格可能性の参考目安を表示
- ANALYSISに教科別得点率、教材進捗、課題完了数、直近14日の勉強記録日数を表示

## 保存データについて
既存の localStorage キー dearMeTasks / dearMeEffort / dearMeBooks / dearMeExams / dearMeRecords を維持します。新しい今日の目標は dearMeDailyGoal に保存します。既存データは削除・初期化しません。

## 更新方法
ZIPを解凍し、index.html / manifest.webmanifest / sw.js / icon-192.png / icon-512.png を GitHub リポジトリ dear-me-study の直下へアップロードして既存ファイルを置き換え、Commit changes してください。GitHub Actionsの完了後、iPhoneでアプリを開き直してください。Service Workerキャッシュ名は dear-me-v5 です。

## 合格可能性の目安について
この表示は模試偏差値と志望校の目標偏差値、入試までの日数、教材進捗、勉強記録日数を使った参考指標です。統計的な合格確率ではなく、合格を保証しません。必要なデータが不足している場合は表示しません。
