## <sub>Saruwatari Taichi</sub><br>猿渡 太智

AIを組み込んだWebアプリやLINE Botを開発し、公開・運用まで取り組んでいます。

ポートフォリオ: https://t-saru-23.pages.dev/

---

### 📊 GitHubの活動

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/stats-dark.svg">
  <img alt="GitHub Stats" src="./profile/stats.svg" height="165">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/top-langs-dark.svg">
  <img alt="よく使う言語" src="./profile/top-langs.svg" height="165">
</picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=tsaru23&hide_border=true&theme=github-dark-blue">
  <img alt="連続コントリビューション" src="https://streak-stats.demolab.com?user=tsaru23&hide_border=true" height="165">
</picture>

---

### 🛠️ 主な制作物

#### <img src="./icons/hanashi-ai.png" width="32" height="32" alt="" align="absmiddle"> Hanashi AI ── LINEグループ用AIアシスタント

グループの過去の会話をさかのぼって確認する手間を減らします。メンションすると直近の議論を要約し、メンバーの都合をもとに候補日を提示します。研究室や家族のグループで利用しています。

- **技術**: TypeScript, Hono, Cloudflare Workers / KV, LINE Messaging API, LIFF, Gemini API, Stripe, Vitest
- **リンク**: [LINEで友だち追加](https://line.me/R/ti/p/@546wtszb)（コードは非公開）

---

#### <img src="./icons/tsumiki.png" width="32" height="32" alt="" align="absmiddle"> Tsumiki ── 共有メモボード

会議や調べもので、メモをまとめる担当者の負担を軽減します。参加者がメモを書くだけで、Geminiが共有ボードに内容を書き足します。ボードの各項目から元のメモを参照できます。

- **技術**: TypeScript, Next.js 16 (App Router), Cloudflare Workers (OpenNext), D1, Gemini API, Tailwind CSS v4, Google OAuth
- **リンク**: [サイト](https://tsumiki.t-saru-23.workers.dev/lp)（コードは非公開）

---

#### インターン先の社内ポータル

インターン生と内定者が日報と感謝のレターを共有できます。招待を通じて約60人が利用しています。

- **技術**: Next.js, TypeScript, Cloudflare Workers, Google Sheets API, Google OAuth
- **リンク**: 社内向けのため非公開

---

#### <img src="./icons/pick-r1.png" width="32" height="32" alt="" align="absmiddle"> Pick R1! ── フィジカルAIハッカソン作品・4人チーム・Best Tech賞／審査員賞

物流倉庫のピッキング作業で、作業者の負担を減らし、箱の取り違えを防ぎます。人型ロボット（Unitree R1）が箱のQRコードを読み取り、運搬先の区画を判断して両腕で箱を持ち上げます。作業状況はダッシュボードで見られます。

- **担当**: 認識。頭部カメラの映像取得・QRコードの読み取り・腕の動作への引き渡しを作りました。Geminiで箱の外観が想定どおりかを確かめる機能も入れ、デモを止めないよう判定結果は記録に残す形にしました
- **技術**: Python, OpenCV, unitree_sdk2py, Cyclone DDS, Gemini API, FastAPI, Streamlit
- **リンク**: [GitHub](https://github.com/daring-board/humanoid_hackathon_env)（担当分のPR: [#1](https://github.com/daring-board/humanoid_hackathon_env/pull/1) / [#5](https://github.com/daring-board/humanoid_hackathon_env/pull/5) / [#6](https://github.com/daring-board/humanoid_hackathon_env/pull/6)）

---

#### <img src="./icons/heyakarte.png" width="32" height="32" alt="" align="absmiddle"> ヘヤカルテ ── ハッカソン作品・3人チーム

初めて一人暮らしをする学生の部屋探しを支援します。スーパーや病院までの道のり・災害や防犯のリスク・毎月の費用を1枚の「カルテ」に集約します。

- **技術**: Next.js 16, React 19, TypeScript, Leaflet, three.js, PostgreSQL, Claude API, Vercel
- **リンク**: [サイト](https://heyakarte.vercel.app) / [GitHub](https://github.com/260926-origin-ai-hackathon/j-team)

---

#### <img src="./icons/desk-buddy.png" width="32" height="32" alt="" align="absmiddle"> desk-buddy ── Windows常駐のマスコット

作業中、行き詰まっていることや同じ画面に長くいること、Claude Code の確認待ちに気づかないままになるのを減らします。タスクバーの上のドット絵のマスコットが控えめに声をかけ、作業時間の内訳も見せます。データはPCの外に送りません。インストーラーで配布しています。

- **技術**: Python, pytest
- **リンク**: [GitHub](https://github.com/tsaru23/desk-buddy)

---

### 🧩 その他の制作物

| 名前 | 内容 | 技術 |
|---|---|---|
| <img src="./icons/takibi.png" width="20" height="20" alt="" align="absmiddle"> [takibi](https://github.com/tsaru23/takibi) | 作業中に流す焚き火と季節の環境音を楽しめるブラウザアプリ（[デモ](https://tsaru23.github.io/takibi/)） | JavaScript, three.js, Web Audio API, GitHub Pages |
| <img src="./icons/mail-sorter.svg" width="20" height="20" alt="" align="absmiddle"> [Gmail-Job-Hunting-Sorter](https://github.com/tsaru23/Gmail-Job-Hunting-Sorter) | 就活メールの締切をGeminiが読み取り、締切までの残り日数が分かるラベルを付けてカレンダーにも登録する。シートをコピーするだけで導入でき、友人にも配っている | Google Apps Script, Gemini API |
| <img src="./icons/blueprint-components.svg" width="20" height="20" alt="" align="absmiddle"> [blueprint-components](https://github.com/tsaru23/blueprint-components) | shadcn CLIで追加できるReactの部品集 | React, TypeScript, Tailwind CSS |
| <img src="./icons/claude-code-skills.svg" width="20" height="20" alt="" align="absmiddle"> [claude-code-skills](https://github.com/tsaru23/claude-code-skills) | Claude Code用の自作スキル集 | Python |
| <img src="./icons/hn-news.svg" width="20" height="20" alt="" align="absmiddle"> [From-Hacker-News-to-Discord-with-Gemini](https://github.com/tsaru23/From-Hacker-News-to-Discord-with-Gemini) | 技術ニュースをGeminiで要約・翻訳し、Discordへ毎日配信 | Python, Gemini API |
| <img src="./icons/classroom-sync.svg" width="20" height="20" alt="" align="absmiddle"> [Sync-from-Google-Classroom-to-Google-Drive](https://github.com/tsaru23/Sync-from-Google-Classroom-to-Google-Drive) | 講義資料を講義ごとのフォルダに自動保存し、未提出課題を期限前にメールで通知する | Google Apps Script |
| <img src="./icons/gmail-auto-read.svg" width="20" height="20" alt="" align="absmiddle"> [Gmail-Auto-Read](https://github.com/tsaru23/Gmail-Auto-Read) | 流し読みでよいメールを、設定した条件に基づいて自動で既読にする | Google Apps Script |
| <img src="./icons/portfolio.svg" width="20" height="20" alt="" align="absmiddle"> [ポートフォリオ](https://t-saru-23.pages.dev/) | three.jsで制作した3Dポートフォリオサイト | three.js, Cloudflare Pages, D1 |

---

### 🧰 使う技術

<table>
<tr><th align="left" colspan="6">言語</th></tr>
<tr>
<td align="center" width="96"><img src="./icons/tech/typescript.svg" width="36" height="36" alt=""><br><sub>TypeScript</sub></td>
<td align="center" width="96"><img src="./icons/tech/javascript.svg" width="36" height="36" alt=""><br><sub>JavaScript</sub></td>
<td align="center" width="96"><img src="./icons/tech/python.svg" width="36" height="36" alt=""><br><sub>Python</sub></td>
</tr>
<tr><th align="left" colspan="6">ライブラリ</th></tr>
<tr>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="./icons/tech/nextdotjs.svg"><img src="./icons/tech/nextdotjs-light.svg" width="36" height="36" alt=""></picture><br><sub>Next.js</sub></td>
<td align="center" width="96"><img src="./icons/tech/react.svg" width="36" height="36" alt=""><br><sub>React</sub></td>
<td align="center" width="96"><img src="./icons/tech/hono.svg" width="36" height="36" alt=""><br><sub>Hono</sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="./icons/tech/threedotjs.svg"><img src="./icons/tech/threedotjs-light.svg" width="36" height="36" alt=""></picture><br><sub>three.js</sub></td>
<td align="center" width="96"><img src="./icons/tech/leaflet.svg" width="36" height="36" alt=""><br><sub>Leaflet</sub></td>
<td align="center" width="96"><img src="./icons/tech/webaudio.svg" width="36" height="36" alt=""><br><sub>Web Audio API</sub></td>
</tr>
<tr><th align="left" colspan="6">基盤</th></tr>
<tr>
<td align="center" width="96"><img src="./icons/tech/cloudflareworkers.svg" width="36" height="36" alt=""><br><sub>Cloudflare Workers</sub></td>
<td align="center" width="96"><img src="./icons/tech/cloudflarepages.svg" width="36" height="36" alt=""><br><sub>Cloudflare Pages</sub></td>
<td align="center" width="96"><img src="./icons/tech/cloudflare.svg" width="36" height="36" alt=""><br><sub>D1 / KV</sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="./icons/tech/vercel.svg"><img src="./icons/tech/vercel-light.svg" width="36" height="36" alt=""></picture><br><sub>Vercel</sub></td>
<td align="center" width="96"><img src="./icons/tech/postgresql.svg" width="36" height="36" alt=""><br><sub>PostgreSQL</sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="./icons/tech/githubpages.svg"><img src="./icons/tech/githubpages-light.svg" width="36" height="36" alt=""></picture><br><sub>GitHub Pages</sub></td>
</tr>
<tr><th align="left" colspan="6">外部API</th></tr>
<tr>
<td align="center" width="96"><img src="./icons/tech/googlegemini.svg" width="36" height="36" alt=""><br><sub>Gemini API</sub></td>
<td align="center" width="96"><img src="./icons/tech/claude.svg" width="36" height="36" alt=""><br><sub>Claude API</sub></td>
<td align="center" width="96"><img src="./icons/tech/line.svg" width="36" height="36" alt=""><br><sub>LINE Messaging API / LIFF</sub></td>
<td align="center" width="96"><img src="./icons/tech/stripe.svg" width="36" height="36" alt=""><br><sub>Stripe</sub></td>
<td align="center" width="96"><img src="./icons/tech/googleappsscript.svg" width="36" height="36" alt=""><br><sub>Google Workspace API</sub></td>
</tr>
<tr><th align="left" colspan="6">テスト</th></tr>
<tr>
<td align="center" width="96"><img src="./icons/tech/vitest.svg" width="36" height="36" alt=""><br><sub>Vitest</sub></td>
<td align="center" width="96"><img src="./icons/tech/pytest.svg" width="36" height="36" alt=""><br><sub>pytest</sub></td>
</tr>
</table>

---

### 👑 受賞

- ウイルテック フィジカルAIハッカソン（2026年11月）
  - Best Tech賞
  - 審査員賞
