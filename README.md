# 動畫短片製作 Animated Short Film

由零開始製作動畫短片：故事大綱、角色設定、關鍵畫面、逐場生成、旁白配樂同剪接成片，逐步驗收。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手按入面嘅流程同把關規則做嘢，唔啱用嘅情況會講明，唔扮做到。

## 適用場景
- 幫我做一條 2 分鐘動畫短片，講一隻貓第一次搭渡輪，廣東話旁白。
- 需要可重複、講清限制嘅交付，而唔係一次過碰運氣。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/animated_short_film/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我做一條 2 分鐘動畫短片，講一隻貓第一次搭渡輪，廣東話旁白。」
- "Turn this story idea into a 90-second animated short, step by step."

## 限制同安全邊界
- 生成工具嘅角色一致性同口型同步有限，要逐場驗收；唔保證一次生成就啱用，預留重做時間。
- 公開／上載逐次經用戶批准；唔抄襲他人素材 IP，素材先核授權。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 Đặng Hữu Sơn（MIT）「動畫短片由零到成片」 嘅用途概念致謝，內容自行撰寫，唔複製原文。

---

## English

Make an animated short film from scratch: story outline, character design, key frames, scene-by-scene generation, voice-over and editing, with checks at every stage.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, then reload. No extra API key required.

**Use:** "Turn this story idea into a 90-second animated short, step by step."

**Limits:** publishing always needs the user's approval; no copied characters, scripts or assets — check licences first. See `SKILL.md` for the full workflow and guardrails.

**License:** MIT. Original writing; concept source credited in `SKILL.md`, no copied text.
