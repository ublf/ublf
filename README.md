# ublf

名古屋市立大学 経済学部 公共政策学科 3年  
経済学の数理モデリング・数値計算と、AI/LLMを活用した実用ツール・アプリ開発に取り組んでいます。

## Skills
- **Languages:** Python, MATLAB, R, Dart (Flutter), JavaScript
- **AI / Data:** LLM / OCR, LightGBM, 数値計算・動学マクロモデル, 計量経済学
- **Tools / Infra:** Git / GitHub, Ubuntu, SQLite (Drift), Supabase (RLS / pgTAP), Firebase, Claude Code / Codex

## Projects

### AI / アプリ・ツール開発
- **[dull-portfolio](https://github.com/ublf/dull-portfolio)** *(Flutter / Python / Supabase / Gemini API)*  
  個人開発中の家計管理・シフト給与・割り勘アプリ「DULL」（本体Private）の設計ドキュメントと検証用サンプルコード集。
  - **レシートAI読み取り：** 端末内2種OCR（ML Kit / PP-OCR）＋向き補正＋テキストのみLLM送信でプライバシーとコストを両立。未見データでの評価（Wilson信頼区間併記）や、サイレントエラーを防ぐ検証処理を実装
  - **AIエージェント開発基盤：** 実装・レビューの権限分離に加え、`HEAD` とステージ内容のハッシュをHMAC署名で照合するコミットゲートを設計
- **[limit-desk](https://github.com/ublf/limit-desk)** *(Python / JS / SQLite)*  
  Claude Code・Codex・Gemini CLIの利用枠とトークン消費を一元管理するローカルダッシュボード（PWA対応）。  
  Python標準ライブラリのみでサーバーを構築し、SQLiteでの履歴保存、ループバック限定・CSP/ホワイトリスト等のセキュリティ対策、自動テストを実装しています。

### 数理モデリング・データ分析
- **[numerical-methods-matlab](https://github.com/ublf/numerical-methods-matlab)** *(MATLAB)*  
  動学マクロ経済学の数値解法（格子探索・求根法・VFI・PFI・補間比較など6手法）を実装し、解析解との誤差や収束速度（VFI 343回 vs PFI 6回）を比較検証したレポートです。
- **[liquidity_constraints](https://github.com/ublf/liquidity_constraints)** *(MATLAB)*  
  二期間消費・貯蓄モデルにおける流動性制約の影響と境界条件をシミュレーションしたプロジェクトです。  
  解説記事：[Qiita](https://qiita.com/ublf_t/items/4c7f14272e7081d46282)

## Links
- **Qiita:** https://qiita.com/ublf_t
- **Web:** https://ublf.jp
