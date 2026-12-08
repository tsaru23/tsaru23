## tsaru23

AIを組み込んだWebアプリやLINE Botを作り、公開して使ってもらうところまでやっています。2028年卒業予定の理工学部生です。2026年の春休みに開発を始め、いまは個人開発と長期インターンで手を動かしています。

ポートフォリオ: https://t-saru-23.pages.dev/

### 主な制作物

| 名前 | 何を解決したか | 技術 | リンク |
|---|---|---|---|
| **Hanashi AI**<br>LINEグループ用AIアシスタント | グループの会話をさかのぼって読む手間をなくす。メンションすると直近の議論を要約し、メンバーの都合から候補日も出す。研究室と家族のグループで使っている | TypeScript, Hono, Cloudflare Workers / KV, LINE Messaging API, LIFF, Gemini API, Stripe, Vitest | [LINEで友だち追加](https://line.me/R/ti/p/@546wtszb)<br>コードは非公開 |
| **Tsumiki**<br>共有メモボード | 会議や調べもので、メモをまとめる係の負担をなくす。参加者はメモを書くだけで、Geminiが共有ボードに書き足す。ボードの各項目から元のメモへ戻れる | TypeScript, Next.js 16 (App Router), Cloudflare Workers (OpenNext), D1, Gemini API, Tailwind CSS v4, Google OAuth | [サイト](https://tsumiki.t-saru-23.workers.dev/lp)<br>コードは非公開 |
| **ヘヤカルテ**<br>ハッカソン作品・3人チーム | 初めて一人暮らしをする学生の部屋探し。周辺の道のり・災害と防犯のリスク・毎月のお金を1枚の「カルテ」にまとめる | Next.js 16, React 19, TypeScript, Leaflet, three.js, PostgreSQL, Claude API, Vercel | [サイト](https://heyakarte.vercel.app) / [GitHub](https://github.com/260926-origin-ai-hackathon/j-team) |
| **Gmail-Job-Hunting-Sorter**<br>就活メールの締切ラベル | 就活メールの締切の見落としをなくす。Geminiが締切日を読み取り、「あと何日か」が分かるラベルを付けてカレンダーにも登録する。友人にも配り、シートをコピーするだけで導入できる形に作り直した | Google Apps Script, Gmail API, Google Calendar API, Gemini API | [GitHub](https://github.com/tsaru23/Gmail-Job-Hunting-Sorter) |
| **インターン先の社内ポータル** | インターン生と内定者が日報と感謝のレターを共有する。招待経由で約60人が使っている | Next.js, TypeScript, Cloudflare Workers, Google Sheets API, Google OAuth | 社内向けのため非公開 |

### その他の制作物

| 名前 | 内容 | 技術 |
|---|---|---|
| [takibi](https://github.com/tsaru23/takibi) | 作業中に流す焚火と季節の環境音。ブラウザで動く（[デモ](https://tsaru23.github.io/takibi/)） | JavaScript, three.js, Web Audio API, GitHub Pages |
| [desk-buddy](https://github.com/tsaru23/desk-buddy) | タスクバーの上に住むドット絵のマスコット。作業時間の内訳を出す。インストーラーで配布 | Python, pytest |
| [blueprint-components](https://github.com/tsaru23/blueprint-components) | shadcn CLI で入れられる React コンポーネント集 | React, TypeScript, Tailwind CSS |
| [claude-code-skills](https://github.com/tsaru23/claude-code-skills) | Claude Code 用の自作スキル集 | Python |
| [From-Hacker-News-to-Discord-with-Gemini](https://github.com/tsaru23/From-Hacker-News-to-Discord-with-Gemini) | 技術ニュースをGeminiで要約・翻訳し、毎日Discordに配信 | Python, Gemini API |
| [Sync-from-Google-Classroom-to-Google-Drive](https://github.com/tsaru23/Sync-from-Google-Classroom-to-Google-Drive) | 講義資料を講義ごとのフォルダへ自動保存し、未提出の課題を期限前にメールで知らせる | Google Apps Script |
| [Gmail-Auto-Read](https://github.com/tsaru23/Gmail-Auto-Read) | 流し読みでよいメールを条件で自動既読にする | Google Apps Script |
| [ポートフォリオ](https://t-saru-23.pages.dev/) | three.js で作った3Dのポートフォリオサイト | three.js, Cloudflare Pages, D1 |

### 使う技術

- 言語: TypeScript, JavaScript, Python
- フレームワーク・ライブラリ: Next.js, React, Hono, three.js, Leaflet, Web Audio API
- 基盤: Cloudflare Workers / Pages / D1 / KV, Vercel, PostgreSQL, GitHub Pages
- 外部API: Gemini API, Claude API, LINE Messaging API, LIFF, Stripe, Google Workspace の各API
- テスト: Vitest, pytest

### 受賞

- ウイルテック フィジカルAIハッカソン（2026年11月）Best Tech賞・審査員賞
