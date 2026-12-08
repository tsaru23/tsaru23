## tsaru23

AIを組み込んだWebアプリやLINE Botを開発し、公開・運用まで取り組んでいます。

ポートフォリオ: https://t-saru-23.pages.dev/

### 主な制作物

| 名前 | 何を解決したか | 技術 | リンク |
|---|---|---|---|
| **Hanashi AI**<br>LINEグループ用AIアシスタント | グループの過去の会話をさかのぼって確認する手間を減らす。メンションすると直近の議論を要約し、メンバーの都合をもとに候補日を提示する。研究室や家族のグループで利用している | TypeScript, Hono, Cloudflare Workers / KV, LINE Messaging API, LIFF, Gemini API, Stripe, Vitest | [LINEで友だち追加](https://line.me/R/ti/p/@546wtszb)<br>コードは非公開 |
| **Tsumiki**<br>共有メモボード | 会議や調べものの際に、メモをまとめる担当者の負担を軽減する。参加者がメモを書くだけで、Geminiが共有ボードに内容を書き足す。ボードの各項目から元のメモを参照できる | TypeScript, Next.js 16 (App Router), Cloudflare Workers (OpenNext), D1, Gemini API, Tailwind CSS v4, Google OAuth | [サイト](https://tsumiki.t-saru-23.workers.dev/lp)<br>コードは非公開 |
| **ヘヤカルテ**<br>ハッカソン作品・3人チーム | 初めて一人暮らしをする学生の部屋探しを支援する。スーパーや病院までの道のり・災害や防犯のリスク・毎月の費用を1枚の「カルテ」に集約する | Next.js 16, React 19, TypeScript, Leaflet, three.js, PostgreSQL, Claude API, Vercel | [サイト](https://heyakarte.vercel.app) / [GitHub](https://github.com/260926-origin-ai-hackathon/j-team) |
| **フィジカルAIハッカソン作品**<br>4人チーム・Best Tech賞／審査員賞 | 物流倉庫のピッキング作業で、作業者の負担を減らし、箱の取り違えを防ぐ。人型ロボット（Unitree R1）が箱のQRコードを読み取り、運搬先の区画を判断して両腕で箱を持ち上げる。作業状況はダッシュボードで見られる。自分は認識を担当し、頭部カメラの映像取得・QRコードの読み取り・腕の動作への引き渡しを作った。Geminiで箱の外観が想定どおりかを確かめる機能も入れ、デモを止めないよう判定結果は記録に残す形にした | Python, OpenCV, unitree_sdk2py, Cyclone DDS, Gemini API, FastAPI, Streamlit | [GitHub](https://github.com/daring-board/humanoid_hackathon_env)<br>担当分: [#1](https://github.com/daring-board/humanoid_hackathon_env/pull/1) / [#5](https://github.com/daring-board/humanoid_hackathon_env/pull/5) / [#6](https://github.com/daring-board/humanoid_hackathon_env/pull/6) |
| **desk-buddy**<br>Windows常駐のマスコット | 作業中、行き詰まっていることや同じ画面に長くいること、Claude Code の確認待ちに気づかないままになるのを減らす。タスクバーの上のドット絵のマスコットが控えめに声をかけ、作業時間の内訳も見せる。データはPCの外に送らない。インストーラーで配布している | Python, pytest | [GitHub](https://github.com/tsaru23/desk-buddy) |
| **インターン先の社内ポータル** | インターン生と内定者が日報と感謝のレターを共有できる。招待を通じて約60人が利用している | Next.js, TypeScript, Cloudflare Workers, Google Sheets API, Google OAuth | 社内向けのため非公開 |

### その他の制作物

| 名前 | 内容 | 技術 |
|---|---|---|
| [takibi](https://github.com/tsaru23/takibi) | 作業中に流す焚き火と季節の環境音を楽しめるブラウザアプリ（[デモ](https://tsaru23.github.io/takibi/)） | JavaScript, three.js, Web Audio API, GitHub Pages |
| [Gmail-Job-Hunting-Sorter](https://github.com/tsaru23/Gmail-Job-Hunting-Sorter) | 就活メールの締切をGeminiが読み取り、締切までの残り日数が分かるラベルを付けてカレンダーにも登録する。友人にも配布し、シートをコピーするだけで導入できる形に作り直した | Google Apps Script, Gemini API |
| [blueprint-components](https://github.com/tsaru23/blueprint-components) | shadcn CLIで導入できるReactコンポーネント集 | React, TypeScript, Tailwind CSS |
| [claude-code-skills](https://github.com/tsaru23/claude-code-skills) | Claude Code用の自作スキル集 | Python |
| [From-Hacker-News-to-Discord-with-Gemini](https://github.com/tsaru23/From-Hacker-News-to-Discord-with-Gemini) | 技術ニュースをGeminiで要約・翻訳し、Discordに毎日配信する | Python, Gemini API |
| [Sync-from-Google-Classroom-to-Google-Drive](https://github.com/tsaru23/Sync-from-Google-Classroom-to-Google-Drive) | 講義資料を講義ごとのフォルダに自動保存し、未提出課題を期限前にメールで通知する | Google Apps Script |
| [Gmail-Auto-Read](https://github.com/tsaru23/Gmail-Auto-Read) | 流し読みでよいメールを、設定した条件に基づいて自動で既読にする | Google Apps Script |
| [ポートフォリオ](https://t-saru-23.pages.dev/) | three.jsで制作した3Dポートフォリオサイト | three.js, Cloudflare Pages, D1 |

### 使う技術

- 言語: TypeScript, JavaScript, Python
- フレームワーク・ライブラリ: Next.js, React, Hono, three.js, Leaflet, Web Audio API
- 基盤: Cloudflare Workers / Pages / D1 / KV, Vercel, PostgreSQL, GitHub Pages
- 外部API・サービス: Gemini API, Claude API, LINE Messaging API, LIFF, Stripe, Google Workspace API
- テスト: Vitest, pytest

### 受賞

- ウイルテック フィジカルAIハッカソン（2026年11月）Best Tech賞・審査員賞
