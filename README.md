# salon-karte-business

**salon-karte（サロンカルテ）の販売組織リポジトリ**

個人サロン向けSaaS「salon-karte」の営業・マーケティング・カスタマーサクセスを運営するためのナレッジベース + Claude Codeワークスペース。

## 製品サマリー

| 項目 | 内容 |
|------|------|
| 製品 | salon-karte — 個人サロン向け 顧客管理・電子カルテ・予約・売上一体管理Webアプリ |
| 月額 | 2,980円（税込・全機能込み）/ 無料プランあり |
| ターゲット | 1人〜数名の個人エステサロン |
| ポジショニング | ホットペッパーの1/10の費用で、カルテも予約も確定申告もこれ1つ |

## ディレクトリ構成

```
├── CLAUDE.md                     # プロジェクト設定・Claude Code向けコンテキスト
├── product/                      # 製品情報
│   ├── overview.md               # 製品概要・機能一覧
│   ├── pricing.md                # 料金・損益構造
│   ├── competitive-analysis.md   # 競合分析
│   └── roadmap.md                # ロードマップ
├── sales/                        # 営業
│   ├── playbook.md               # 営業プレイブック
│   ├── objection-handling.md     # 反論対応集
│   └── templates/                # メッセージテンプレート
│       ├── initial-outreach.md   # 初回アウトリーチ
│       ├── demo-followup.md      # デモ後フォローアップ
│       └── proposal.md           # 提案書テンプレート
├── marketing/                    # マーケティング
│   ├── strategy.md               # マーケティング戦略
│   ├── content-calendar.md       # コンテンツカレンダー
│   └── seo/                      # SEO
│       ├── keyword-strategy.md   # キーワード戦略
│       └── article-templates.md  # 記事テンプレート
├── customer-success/             # カスタマーサクセス
│   ├── onboarding-playbook.md    # オンボーディング
│   └── support-guide.md          # サポートガイド
├── operations/                   # オペレーション
│   ├── kpi-dashboard.md          # KPI管理
│   ├── weekly-meeting-agenda.md  # 週次ミーティング
│   └── processes.md              # 業務プロセス（SOP）
└── .claude/                      # Claude Code設定
    ├── commands/                  # カスタムスラッシュコマンド
    │   ├── proposal.md           # /proposal — 提案書生成
    │   ├── outreach.md           # /outreach — アウトリーチ文面生成
    │   ├── blog-draft.md         # /blog-draft — SEO記事下書き
    │   ├── weekly-report.md      # /weekly-report — 週次レポート
    │   ├── competitor-check.md   # /competitor-check — 競合調査
    │   ├── roi-calc.md           # /roi-calc — ROI試算
    │   └── objection.md          # /objection — 反論回答生成
    └── agents/                   # エージェント定義
        ├── sales-agent.md        # 営業エージェント
        ├── marketing-agent.md    # マーケティングエージェント
        ├── cs-agent.md           # カスタマーサクセスエージェント
        └── analytics-agent.md    # 分析エージェント
```

## Claude Codeの使い方

### カスタムコマンド

このリポジトリでClaude Codeを起動すると、以下のスラッシュコマンドが使えます:

| コマンド | 説明 | 使用例 |
|---------|------|-------|
| `/proposal` | サロン向け提案書を生成 | `/proposal サロン名:Beauty Grace, 課題:紙カルテ管理, 現在のコスト:ホットペッパー月5万` |
| `/outreach` | アウトリーチ文面を生成 | `/outreach サロン名:Relax Salon, チャネル:Instagram DM, 特徴:フェイシャル専門` |
| `/blog-draft` | SEOブログ記事の下書き | `/blog-draft キーワード:個人サロン 確定申告 やり方` |
| `/weekly-report` | 週次レポートを生成 | `/weekly-report サインアップ:2, PV:150, アウトリーチ:10` |
| `/competitor-check` | 競合の最新情報を調査 | `/competitor-check` |
| `/roi-calc` | 導入ROI試算を生成 | `/roi-calc ホットペッパー:月5万, 税理士:年12万, 月間予約:80件` |
| `/objection` | 反論への回答を生成 | `/objection ITが苦手で使えるか不安` |

### エージェント

`.claude/agents/` に4つの専門エージェントを定義:

- **Sales Agent** — アウトリーチ、提案、クロージング
- **Marketing Agent** — SEO記事、コンテンツ戦略
- **CS Agent** — オンボーディング、サポート
- **Analytics Agent** — KPI分析、レポート

## 現在のフェーズ

**Phase 1: 需要検証中**（2026年2月〜5月）

- サインアップ: 3件
- テスター: 1サロン（有料利用意思確認済み）
- 目標: 有料利用意思3サロン以上 → Phase 2（商用リリース）へ
