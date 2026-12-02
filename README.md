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

| プロジェクト | ひとことで | 数字で見る |
|---|---|---|
| [業務文書RAG](https://github.com/iku19101910-ship-it/business-doc-rag-demo) | 出典を示し、根拠がなければ答えない文書検索 | ハイブリッド検索で1位正解率 80.5%→97.6%（53問の評価）、自動テスト93件 |
| [vault-lint](https://github.com/iku19101910-ship-it/vault-lint) | AI要約の1文ごとに根拠を照合するツール | LLM判定 F1 0.956（test 200件） |
| [古典文学RAG](https://github.com/iku19101910-ship-it/classical-lit-rag-qa) | 講義課題のRAG。業務文書RAGの出発点 | 246問で正答率68.70%、課題発表1位 |
| [AI作業場](https://github.com/iku19101910-ship-it/ai-workroom) | 複数のAIに役割を持たせて連携させるデスクトップアプリ | Claude・GPT・Gemini の3社SDK |

### [業務文書RAG（根拠付き文書検索アシスタント）](https://github.com/iku19101910-ship-it/business-doc-rag-demo)

登録したPDF・TXTの内容だけを根拠に回答し、各主張にファイル名・ページ・抜粋を添えるWebアプリです。文書に答えがない質問には、推測で答えず回答を拒否します。古典文学RAGで見つけた「根拠の場所が分からない」「答えられないときの扱いがない」という限界を、仕様に変えて作りました。

- Python / Streamlit / LangChain / Chroma / Gemini / Claude
- 引用表示と回答拒否（Abstention）
- BM25とベクトル検索を組み合わせたハイブリッド検索、リランキング（設定で切り替え）
- 53問の評価セット（文書に明記・複数箇所の統合・根拠なし）で、検索だけの評価と回答までの評価を分けて計測。正しい資料が1位に来る割合は 80.5% → 97.6%
- 回答モデルは Gemini と Claude を切り替え可能。APIを使わない自動テスト93件を GitHub Actions で実行

### [vault-lint](https://github.com/iku19101910-ship-it/vault-lint)

ObsidianのノートにAIが書いた要約を点検し、出典に裏付けられていない文や切れたリンクを見つけるツールです。照合方式（埋め込み類似度・LLM判定・両方）の精度を、正解データで比べました。

- Python / Gemini / pytest（カバレッジ80%以上を強制）
- 出典付きの文1,000件から評価データを作り、元の文と書き換えた文を同じ側に入れてtune/testに分割（情報漏洩を防ぐ）
- 数値だけを書き換えた文は、埋め込み類似度では再現率0.11しか見つからず、LLM判定では0.89まで見つかった
- 全体ではLLM判定が F1 0.956、埋め込みが 0.840（test 200件）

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

### その他

- [AI Office](https://github.com/iku19101910-ship-it/ai-office)：Claude Code・Codexなどの作業状況を、オフィスで働くキャラの姿で見せるデスクトップアプリ（Electron / TypeScript）

## 開発スタイル

1. 解決する問題と完了条件を決める
2. AIエージェントへ実装単位で指示する
3. 生成されたコードと変更差分を確認する
4. 正常系・異常系をテストする
5. 性能や精度を数値で評価する
6. 制限事項とAIの関与範囲を記録する

AIを利用した部分と自分が判断・検証した部分を区別し、再現性のある形で説明することを大切にしています。

## 技術

`Python` `TypeScript` `React` `Electron` `Streamlit` `LLM API` `LangChain` `Chroma` `RAG` `pytest` `Pandas` `Pygame` `Gymnasium`

