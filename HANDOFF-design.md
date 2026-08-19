# 交接檔：Claude Design 能力盤點與試算工具設計畫布

> 給下一個對話的 Claude：這份文件總結了 2026-08-19 一個 Claude Code web session 的結論。
> 使用者（snes6411@gmail.com）想把 Claude Design 能力接進工作流程。請從「待辦」一節接手。

## 一、已完成的成果

### 設計畫布（已發佈，可直接編輯）
- **TAICCA 出國參展試算工具**：https://claude.ai/code/artifact/45599d96-3383-494a-8755-6c6866c1ec81
- 三張畫板：填寫畫面（1120×920）、報表分表 A4（794×1123）、設計元素表（880×680）
- 樣式逐值取自本 repo `V1` 原始碼（V1 與 V2 內容完全相同）：
  - TAICCA 紅 `#FF3A1E`、灰 `#55565A`、面板底 `#F8F9FA`、Noto Sans TC + Roboto
  - 紅色左框線 STEP 區段標題、底線式輸入框、`#55565A` 灰底白字表頭
  - 報表底部灰紅雙色條、注意事項列點、申請人／單位主管簽章欄
- 報表為示範情境：東京國際影展、2 人、亞洲 5 天上限，70,000 + 97,175 + 20,000 = 187,175 TWD
- 屬性：靜態 mockup（非互動原型）；原始碼引用的 logo 圖檔不在 repo，用了程式碼內建的文字 logo 後備樣式
- **工作檔已隨 session 容器銷毀**。要再修改：用 WebFetch 讀上面的 artifact URL，
  再用 design skill 的 seed-canvas.mjs `--extract` 還原工作檔（skill 內有完整流程），改完發回同一個 URL。

## 二、關鍵事實（拆 CLI binary v2.1.233 驗證過，非文件轉述）

### 啟用條件
所有 `/design*` 指令與 design skill 共用同一個 gate，三條件缺一不可：
1. 帳號 entitlement `allow_design_sync`（無組織政策時**預設允許**；本機快取在 `~/.claude/policy-limits.json`；
   HIPAA 合規組織硬性封鎖、admin 不可解；ZDR 不封鎖）
2. 未設 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`
3. 登入方式為 firstParty（claude.ai 直連登入；走 Bedrock/Vertex 需另一個 rollout gate `tengu_slate_quill`）

### 指令一覽
| 指令 | 用途 |
|---|---|
| `/design <需求描述>` | 開設計畫布（本次用的做法）；自動觸發也可 |
| `/design consent` / `revoke` | 授權／撤銷 agent 存取 claude.ai/design 專案 |
| `/design-login` | 授權 design-system scope（**只能在互動式終端跑**，遠端/web session 會被擋） |
| `/design-sync` | 把 repo 的 React 元件庫增量推上 claude.ai/design（快取在 `.design-sync/.cache/`） |

### 分工原則（已與使用者確認方向）
- Design system 唯一真相住 claude.ai/design；repo 元件碼是上游，變更用 `/design-sync` 推
- 正式 on-brand 產出 → claude.ai/design 網頁版（畫布預覽版沒有 token 檢查與修正迴圈）
- 貼著 codebase 的 UI mockup／探索 → Claude Code `/design` 畫布
- 畫布定案的決定要回流進 code 或 system，不留在畫布上分岔

## 三、待辦（下一個對話從這裡接）

1. **huashu design skill 分工**（上次對話結束時的未竟事項）：
   使用者電腦本機有一個 `huashu design` skill（遠端 session 與 claude.ai skill 清單都查不到，內容未知）。
   要做的事：在**桌面版**讀 `~/.claude/skills/huashu-design/SKILL.md`（或所在專案的 `.claude/skills/`），
   與內建 design skill 比對觸發範圍，改寫 huashu 的 description 讓兩者自動觸發不重疊
   （huashu 管什麼場景寫明確，並加註「UI mockup／多畫板畫布改用 /design」）。
   若在 web session 接手：請使用者貼 SKILL.md 內容進來再改。
2. **桌面版跑通 `/design-login`**：先打 `/design` 確認指令存在（存在＝三條件已過），
   再 `/design-login` 走瀏覽器授權。失敗時 `cat ~/.claude/policy-limits.json` 判斷卡在哪一關。
3. （選）授權後在 design system 的元件 repo 跑 `/design-sync`，把既有 system 與 repo 接通。

## 四、Repo 現況
- 分支 `claude/claude-design-capabilities-v9qbeq`；repo 內容：`V1`、`V2`（相同的單檔 React 試算工具）＋本交接檔
- 本次 session 未改動 V1/V2
