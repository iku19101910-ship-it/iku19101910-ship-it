# ikuto

大学でデータ分析・AIの仕組みを学びながら、Claude Code・CodexなどのAIエージェントを活用してアプリを開発しています。

AIにコード生成を任せるだけではなく、**要件整理、設計、レビュー、動作検証、性能計測、セキュリティ確認**までを一連の開発作業として扱っています。

## 対応できること

- Python / TypeScriptを使った小規模アプリ開発
- OpenAI / Anthropic / GoogleのLLM API連携
- RAGによる文書検索・質問応答システム
- CSV・Excelデータの前処理、分析、可視化
- 既存AIアプリの機能追加、不具合調査、改善
- AIを利用した業務フローの試作・自動化

## 主なプロジェクト

### [AI作業場](https://github.com/iku19101910-ship-it/ai-workroom)

Claude・GPT・Geminiへ役割を与え、1つのデスクトップアプリで連携させるマルチAI作業環境です。

- Electron / React / TypeScript
- 3社の公式AI SDKを利用したBYOK方式
- 会話分岐、複数モデル比較、直列パイプライン
- PDF / PPTX / DOCXからの情報抽出と締め切り検知
- APIキーのOS暗号化、トークン使用量・コスト記録

### [古典文学RAG質問応答システム](https://github.com/iku19101910-ship-it/classical-lit-rag-qa)

古典文学の本文を根拠に四択問題へ回答するRAGシステムです。大学のLLM講義課題として開発し、246問で正答率68.70%、課題発表1位を記録しました。

- Python / LangChain / Chroma / Gemini
- 原文のルビ・不要記号を除く前処理
- 回答根拠を検索結果へ限定するプロンプト設計
- 一括評価と誤答傾向の分析

### [Adaptive Stick Fighter](https://github.com/iku19101910-ship-it/adaptive-stick-fighter)

プレイヤーに合わせて強さが変化する適応型AIを搭載した2Dゲームです。

- Python / Pygame / Gymnasium / Stable-Baselines3
- クラッシュを含む不具合の調査・修正
- 描画処理を最大約7.8倍高速化
- 強化学習ループを約1.8倍高速化
- ヘッドレステスト、描画ハッシュ、実測値による検証

## 開発スタイル

1. 解決する問題と完了条件を決める
2. AIエージェントへ実装単位で指示する
3. 生成されたコードと変更差分を確認する
4. 正常系・異常系をテストする
5. 性能や精度を数値で評価する
6. 制限事項とAIの関与範囲を記録する

AIを利用した部分と自分が判断・検証した部分を区別し、再現性のある形で説明することを大切にしています。

## 技術

`Python` `TypeScript` `React` `Electron` `LLM API` `LangChain` `Chroma` `Pandas` `Pygame` `Gymnasium`

