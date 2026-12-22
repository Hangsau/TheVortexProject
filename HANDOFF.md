# The Vortex Project — 工作交接單

> 每次有實質推進後更新「當前狀態」與「下一步建議」。規則與背景見 `CLAUDE.md`。

---

## 當前狀態（2026-12-22，v2 讀本補齊＋分歧查完＋舊版同源錯誤改完）

**先看這幾條**
- `v2/` 是新版五冊讀本，**不進 master、不推送**：repo 是公開的，v2 含內部診斷層與授權未確認的書本整理。本機備份在分支 `v2-local-backup`（不要 push）。
- 讀者頁不寫書名、人名、出處；沒依據的數字不寫。AIDA 手冊、世界泳聯規則、NSCA 私人教練教材先不收進讀本。
- 畫面：不要問答頁、不要寫實人物、不要複雜動畫；卡住先找其他模型討論。
- 不提交 `reports/source_identifier_verification.json`、`reports/validation_report.md`（不是這輪改的）。

**驗收狀態**
- 第五冊 `v2/preview/book5-research-hub.html`：使用者說「先這樣」。關節速查「蹠屈角度越大，打水效率越高」說得太滿，暫不改。
- 其他冊、四式、出發轉身：使用者還沒驗收。

**這輪做完的**
- 內容：第三冊加器材、動機／意象／自我對話、划頻划距、高地；第一冊加示範與回饋（s10）。更早加的有比賽當天、吃喝與補充品、不同處境、眼耳皮膚、太熱的時候、混合式、練歪的口令、不同階段、打水。
- 分歧 #1–44 全部有判定，頁面已照改（第五冊除外）。先看 `C:\claudehome\resources\notes\vortex-v2-internal\分歧整理_白話版.md`，依據在同處 `分歧研究\` A～E 檔。
- 使用者決定「拿掉數字」：15 條練習的組數次數、進下一階段的打水距離，新舊版都改成看動作品質。
- 舊版（canonical／Instructional／Bridge／Technica）同源錯誤已改並上站：仰轉蛙時間、規則與四種轉法，蝶式推水踢，蛙式蹬腿時機，前臂，膝角，水下速度，減量，補水，氯刺激。新增傷害條目 `exertional-heat-exhaustion`、`exertional-heat-stroke`。
- 驗證：validate 0 ERROR、測試 263 過、v2 250 節點 0 ERROR、13 頁在 1280 與 390 寬度無錯誤。手機實機沒測。

**蝶式兩踢：全站不編號，只用「入水踢」「推水踢」（2026-12-22 使用者：「全部統一吧」）**
- 入水踢＝手入水那一踢。推水踢＝手到肩膀下方開始、手推完出水時踢完。
- 不編號的原因：書本身不一致，Hall 把推水那踢叫第一踢（使用者也是這樣叫），另外兩本把入水那踢叫第一踢，Sheaff 不編號。引用書或研究時要先看它的「第一踢」是哪一踢。
- 感知框架裡「推完了才啟動」的舊時機也改成「推完了時正好踢完」。
- 離牆後的「第一踢」是另一回事，保留。`_sources.yaml` 與 `plans/` 是文獻登錄和歷史紀錄，沒改。
- 兩踢誰大沒有定論。

**停止的東西，不往下做**
- `glide.html`、`style.html`（滑行頁與三種畫法）：沒接進導覽，檔案未刪。
- `free-catch-pull.html`、`freestyle-book-prototype.html`：早期試作，沒有頁面連到，內有舊說法與出處，不要對外。

## 下一步建議（v2）

1. 使用者驗收：第三、一、四冊，再來四式與出發轉身。第五冊部分練習說明太術語，等他回來看時一起改。
2. 「從零開始」缺 5 處教學做法，要使用者提供：站起來的分解、仰漂翻身站起、第一次換氣加划手、過關標準、扶人手法。草稿 `C:\claudehome\resources\notes\vortex-v2-internal\草稿_從零開始.md`。
3. 改 v2 的流程（在 `v2/` 下）：改 YAML → `python tools/export_v1_compat.py` → `python tools/build_home_search.py` → `python tools/validate_v2.py`；第五冊練習區由 `Drills/*.yaml` 經 `python tools/build_reference_book.py` 產生，不手改。改完跑 `python v2/tools/check_pages.py`（13 頁兩種寬度，約 20 秒，只印 done 就是沒問題），再用 `bash v2/tools/backup_local.sh "訊息"` 存到本機分支 `v2-local-backup`（v2 不在 master，不跑就沒有備份）。
4. 還分不出來的：前臂佔幾成、自由式累了先壞哪裡、耳塞與滴劑、蝶式兩踢誰大。有新研究再改。

## 當前狀態（2026-12-17，drill 做法改寫成照著做得出來）

- 起因：使用者說有些 drill「看著也不明白怎麼做」。逐條診斷 231 條：清楚 99、需補 120、看不懂 12。主因是 Lepinski《There's a Drill for That》原書本來就只寫一兩段比喻；其次是翻譯錯誤（toes pointed 譯成「腳趾下壓」、lane line 譯成「水線」、Sc1「輕打腳」譯成「不踢水」等）。原書沒有動作示意圖。
- 三批改寫：3b1ddda（試改 28）、a25e05d（自由式／仰式／搖櫓／水下海豚腿 43）、a55db35（蛙式／蝶式／出發轉身／開放水域 71）。每條 how_to 依序寫起始姿勢、一趟怎麼做、換氣、重點感覺；行話就地白話；Lepinski 條目逐條對原文。原書沒寫的步驟先找 Hall & Murphy、Riewald & Rodeo、Sheaff；找不到的在 source 註明「本庫補寫」。equipment 只標必要器材，原書說「可以穿」的改寫進 how_to（Fr18、Br8、Fl9、ST10、ST20）。刪 BkEL1 查無出處的 6×50 課表。
- validate 0 ERROR。swim-coach 已同步（adfd598）。

**已決（2026-12-22 使用者：拿掉數字，15 條已改；ST7、ST8 本來就沒數字，Fl32 有出處保留）**：下列既有數字當時查不到出處——FrEC1、FrSt1、FrEL3（8×50）、FrEL4（4×25）、BkPad1、BkCL1、ScUW1、UDK2、UDK4、STEL1、ST7、ST8、ST10、Fl32、FlPad1、BrPad1、BrEC1、Br36。若不是使用者訂的，照「沒依據不寫數字」刪。
**讀法是推的（原書講不清楚）**：Bk17 的 45 度＝手臂角度、Br17「踢進身體線」、Fl14 水下回臂、OW8 外側手、FrEL6（原書只有名稱）、Br14 手肘高於手（撐池邊讀不通，保留原文說法）、Br28、ST9、ST24、Fl32、OW10。

## 當前狀態（2026-11-23，Sheaff《A Constraints-Led Approach to Swim Coaching》收錄）

- 來源 `src.sheaff-2023-cla-swim-coaching`（書，ISBN 9781003154945）。書的內容全部 🟠＋observation_basis（作者本人的大學泳隊教練經驗，無前後量測；不外推初學、兒童學習階段、恐水、自由潛水）。整理稿、圖片轉錄、對照表與複檢在 `C:\claudehome\resources\notes\sheaff-cla\`（本機、不進 repo，避免版權問題）；計畫書 `VORTEX_IMPLEMENTATION_PLAN.md`。
- 新增／修改：
  - `periodization.structure.technique_change_phases`：技術改變三階段（打亂／引導／穩定）＋變化量四個時間尺度（使用者 2026-11-23 決定放 canonical）。
  - `set-design.yaml`：`variables.cannot_hit_target_zh`（做不到時往哪調）；新節點 `periodization.set_design.technique_under_fatigue`（疲勞下守住已會的技術，只用在已會的技術）；`monitoring_exit` 新增 `technique_hold` 退出規則（走樣先調、連兩次拉不回才停，門檻依個人基準、不給通用數字），乳酸耐受組「崩了就停」註明只適用該組。
  - Drills：FrCL1–4、ScCL1、BkCL1、FlCL1；Fr14／Fr16／Fr20／ScFist 補變體。`DRILL_INDEX.md` 既有過期數字更正（總 231）。
  - `TAG_SCHEMA.md`：簡化 vs 分解、離比賽多遠、限制疊太多三個判斷（不加標註軸）。
  - `Observations/指令層次設計.md`：節奏型提示語、提問型指令、同目標因人而異的指令。
  - 小補強：dryland transfer、`感知學習.md` §六、`free.L3.evf` diagnostic、`prob.free.deep-pull`。
  - `back.L5.roll-invariant`：讀 Gonjo 2021 全文確認仰式滾轉幅度維持，書第 14 章的寫法不採用（maintenance_note）。
- my-site：週期化頁加兩個新段落（`next/layouts/_partials/vortex/periodization.html`），版面是逐節點寫死的——**canonical 新增週期化節點時，my-site 版面要同步加段落，否則不會上站**。

## 下一步建議（Sheaff 收錄後續）

1. **（2026-12-22 已改完）蝶式第二踢起點不一致**：`fly.move.7` 寫「手過肚臍時踢」，Chollet 等 2006（Int J Sports Med 27:322，非開放取用）摘要寫第二踢下踢起點對齊「手到肩膀正下方」、終點對齊「手離水」。讀到全文後統一 `fly.move.7` 的 cue_good／cue_bad，並修 `fly.tech.10` 把順序寫成「出水→第二踢」的問題。`Observations/指令層次設計.md` 已先依摘要寫、註明待統一。
2. **待讀原文才收**：Foster 1998（訓練單調度，MSSE，非開放取用）、Seifert 自由式手臂協調型態（多篇，非開放取用）、Seifert 2007（蝶式入水停頓，D2）、Jagomägi 2005（蛙腿踝 supination 的意思，#61）。
3. **既有問題（與本書無關，未修）**：
   - my-site 週期化頁沒有 `youth_high_intensity` 段落，但目次有連結 → `check.py P4` 失敗（11-16 起）。
   - 週期化頁「退出規則」表格的「情境」欄讀 `name_zh`，資料欄位是 `applies_zh` → 該欄全空。
   - 內部前後矛盾 4 處：`free.move.4` cue_why 留著已被 `free.tech.15` 更正的「髖被動跟隨」；`fly.move.9` 留著已被 `fly.tech.21` 更正的動量轉換句；（2026-12-22 已統一）`free.move.2` vs `free.tech.9` 的前臂說法；`breast.tech.11` 🟢 的來源待查。使用者尚未決定要不要修。

## 當前狀態（2026-11-16，兒童與青春期泳者的高強度、高乳酸訓練證據節點）

- 新節點 `periodization.structure.youth_high_intensity`（`canonical/periodization/structure.yaml`，接在 `swim_youth_ltad` 之後）。結論：查不到任何研究或正式聲明說青春期前兒童不該做高強度無氧訓練，也無傷害記錄；**這是「查無反證」不是「已證安全」**（唯一的泳者介入研究 Sperlich 2010 只有 5 週，多數研究沒有系統記錄不良事件）。含國際奧會 2005／2015 怎麼說、Sperlich 2010（年齡在摘要 11.5 與內文 10.5 不一致）、恢復與乳酸、「兒童糖解能力低」爭議（無定論）、反方（Beyer 2020 是效果不是傷害；教練與協會人員的意見標明是意見與二手轉述）、看成熟度、六條 🔴 缺口、🔵 對排課的含意（不給任何劑量數字）。
- `canonical/periodization/set-design.yaml`：`generator.degradations` 拆成 beginner（維持不輸出乳酸耐受）與 child（有比賽成績的兒童競技泳者，照常輸出乳酸耐受、threshold 僅間歇型、目標標估計並附無專門研究的註記）；三處 `observation_basis`（`energy_targets`、`variables`、`monitoring_exit`）的「不外推到兒童」改為「兒童競技泳者身上沒有直接研究，可排、屬教練判斷」；四個節點加／補 `maintenance_note` 記修訂原因。`set_types` 與 `rest_by_age` 沒動。
- `canonical/_sources.yaml` 新增 28 筆（25 筆文獻、3 筆 coachsci 教練科學刊物網頁，後者 notes 標明是意見與二手轉述）；書目一律用 PubMed／Crossref 查回比對，逐筆 notes 寫明讀到全文或只讀到摘要。沒讀到內容的（Eriksson 1973、Ratel & Martin 2012、DiFiori 2014、Bar-Or 1996）未登錄；Ratel & Martin 只在節點缺口段提一句未取得。
- 下游待辦：**swim-coach 的課表生成器若依 `generator.degradations` 的 child 條目擋掉乳酸耐受組，下次更新 vendor/vortex pin 時要跟著改**（本次沒碰 swim-coach）。

## 當前狀態（2026-10-23，比賽分析寫進 canonical：第 8 技能「比賽與配速」）

- `technical-analysis.yaml` 新增 `race.tech.1–15`（stroke `race`，分類 race_swim／race_day／race_development），各對應一篇比賽分析筆記；數據結論 🔵、evidence 寫資料範圍、方法（預先計畫、分兩半）與限制，原因 🔴 在 mechanism。〈泳式之間的關係〉未分兩半，不收。
- `_taxonomy.yaml`：stroke 加 `race`、三個 category；🔵 判準補「渦流計畫自己用公開資料做的分析」。`moves.yaml` 加 race premise 區塊（`moves: []`）。validate、knowledge map 等工具清單同步。
- 登錄表 15 篇比賽筆記 status: graduated、graduated_to: race.tech.N。
- 下游：my-site 第 8 技能頁 `/vortex/race/` 已上；**swim-coach 的 `vendor/vortex` 下次更新 pin 時，確認 build_knowledge_index 能處理 stroke `race`**。

## 當前狀態（2026-10-23，研究筆記整理 Phase 1–4 全部完成）

- **研究筆記的真相源是 `Research/_notes.yaml`**：50 篇登錄、48 篇公開（2026-10-23 加 `stroke-links`〈四式之間的牽動〉，race-swim 第 7 篇；同日依 v2 改成日本＋台灣＋世界泳聯三來源，「蛙式段占差距 34%」降級為只在日本穩定，〈泳式之間的關係〉⑥ 加註，報告與程式在 swim-results `research/stroke_links/`；比賽分析總覽改為 16 篇＋第五節「蛙式自成一格」；開放問題 1.6 補一句）（含 5 篇主題總覽 `role: overview`）；網站研究庫有「研究筆記」（分組＋總覽）、「研究結論一覽」（全部結論一頁）、「開放問題」（`FUTURE_RESEARCH.md`，6 章 26 題，題號穩定）。
- 驗證工具：`tools/check_notes.py`（登錄完整性）、`tools/check_note_citations.py`（DOI／PMID 查回書目）。新筆記流程寫在 `RESEARCH_PLAN.md` 與 CLAUDE.md 收尾規則 4／4b。
- **引用核對結果**：彈性蓄能（引用全假）、自然頻率（數字無來源）已下架待重寫；心理層 8 處指錯論文的 DOI／PMID 已依 canonical 註冊表改正；渦流回收兩筆對不上的改列假說。
- `notify-mysite.yml` 已加入 Research／Technica／Observations 觸發路徑（之前研究筆記都靠手動 sync）。
- 完整紀錄：`plans/研究筆記整理規劃_2026-10-23.md` §6。

## 下一步建議（研究筆記）

1. ✅ 彈性蓄能、自然頻率已重寫並重新上站（2026-10-23）：只用 NSCA 第 18 章、Neumann 第 3 章、Riewald & Rodeo 2015 第 2／6 章、Guignard 等 2019 全文；游泳中的直接量測仍是開放問題 4.2／4.3。
2. `reports/note_citations.md` 的 89 筆「可疑」多為啟發式誤報（那一行只寫中文描述），已人工看過一輪；新加筆記時只看新增的。
3. **比賽分析的數據結論寫進 canonical**（使用者 2026-10-23 更正：方法嚴謹＋分兩半驗證即可，不需等練習資料；練習資料只用來回答原因題 1.x）。新分區「比賽與配速」規劃中。

## 當前狀態（2026-10-23，第二輪比賽資料研究筆記 5 篇）

- 新增（研究層）：`Research/競賽成績分析/` 的 `相對年齡效應.md`、`比賽頻率與進步.md`、`隊伍效應與轉隊.md`、`預賽保留與晉級.md`、`比賽經驗與配速.md`，每篇含研究方法、結果、應用推薦、限制。完整報告與程式在 swim-results `research/{relative_age,race_frequency,team_transfer,heat_saving,experience_pacing}/`。my-site slug：relative-age、race-frequency、team-transfer、heat-saving、experience-pacing。開放問題 `FUTURE_RESEARCH.md` 0.12。

## 當前狀態（2026-10-23，比賽分段研究筆記：每個研究單獨一篇）

- 新增（研究層，不改 canonical）：`Research/競賽成績分析/` 的 `鄰道效應.md`、`混合式泳式段取捨.md`、`出發反應與前段配速.md`、`台灣孩子_當天負荷與收尾能力.md`、`水道位置與分組強度.md`、`掉速延伸_特質或當天與決賽超車.md`，每篇含研究方法、結果、結論、應用推薦、限制（使用者要求單篇完整）。合併篇〈比賽情境與配速：五個問題〉已刪；〈掉速成因〉的延伸段改為指引。完整報告與程式在 swim-results `research/`。my-site slug：neighbor-effect、im-legs、rt-opening、tw-kids、lane-heat、fade-followup。開放問題 `FUTURE_RESEARCH.md` 0.11。

## 當前狀態（2026-10-23，100 m 勝負點研究筆記）

- 新增 `Research/競賽成績分析/100公尺勝負點_前後50與反應時間.md`（研究層，不改 canonical）；數字 🔵、原因 🔴。完整報告在 swim-results `research/hundred_decider/`（預先寫計畫、驗證半）。my-site 白名單加 `hundred-decider`。

## 先前狀態（2026-10-23，掉速成因研究筆記）

- 新增 `Research/競賽成績分析/掉速成因_轉身前加速.md`（研究層，不改 canonical）：前段比平常快 1% → 最後 50 相對第三個 50 多掉 0.55 個百分點；短池比長池多掉 0.64（推論累了轉身／水下變差）；耐力型略少掉（弱）；轉身前加速：進牆快、出牆也快、無代價，但中段轉身一樣，因果待練習對照。數字 🔵、原因 🔴、專書 🟠（Race Club）／🟡（Science of Swimming Faster）。完整報告與程式在 swim-results `research/fade_causes/`。
- 使用者 2026-10-23 要求放上 my-site → 研究筆記 `fade-causes`。開放問題登錄 `FUTURE_RESEARCH.md` 0.10。

## 當前狀態（2026-10-23，分段型態研究筆記）

- 新增 `Research/競賽成績分析/分段型態_每場差異與狀態變化.md`（研究層，不改 canonical）：日本全國賽＋世界泳聯每 50 m 分段；最後一段每場最會變（中間段 1.6–2 倍）、狀態變化主要反映在後半段（混合式蛙式段；已用獨立趟排除選人假象）、一年變化小於單場雜訊。數字 🔵、原因 🔴。完整報告與程式在 swim-results `research/split_patterns/`。
- 已公開到 my-site 研究筆記 `split-patterns`（使用者 2026-10-23 同意）。公開版不寫內部路徑；完整報告與程式在 swim-results `research/split_patterns/`。
- 下一步建議：開放問題登錄在 `FUTURE_RESEARCH.md` 0.9（後半段為何最先反映狀態），驗證路徑是 hangsau-swim 練習分段累積。

## 當前狀態（2026-10-21，跨泳式關係研究筆記）

- 新增 `Research/競賽成績分析/跨泳式關係_三項新發現.md`（研究層，不改 canonical）：三項新發現候選（蝶式先行、牆強者隔年進步多、蛙式脫鉤只發生在男性）＋共用能力、決定名次的能力、混合式、台灣選手。數字全部 🔵（自己分析公開成績），原因 🔴；公開版不列文獻作者（只看過搜尋摘要）。分析程式與逐項證據在 swim-coach `research/cross_event/`（FINDINGS.md、REPORT.md）與 `tools/wa_*.py`、`ffn_*.py`。my-site 研究筆記白名單加 `cross-stroke-relations`。

## 當前狀態（2026-10-20，一堂課的組成與技術段劑量）

- `canonical/periodization/set-design.yaml` 的 `phase_allocation` 加三個欄位：`session_composition_zh`（高強度量固定、剩下的量依時期分閾值／輕鬆，專項準備品質課補閾值）、`session_volume_zh`（減量降 41–60%、專項低於平常八成提醒）、`technique_dose_zh`（水下 2–4、轉身 3、阻力 2 次／週）。新登錄來源 `src.girold-2007-dryland-vs-resisted-assisted-sprint`（unverified，只讀到摘要）。swim-coach 排課「今天的方針」照這些規則；my-site 課表工具同步改了專項準備品質課。
- 待辦：my-site 的 `test_workout_draw/goals/group.cjs` 原本就失敗（純速休息期望值還是 180，10/18 已改成 360），與這次無關，需要更新測試期望值。

## 前一項（2026-10-20，蹼泳研究筆記）

- 新增 `Research/週期化/蹼泳訓練_能力休息與分配.md`（研究層，不改 canonical）：蹼泳各項目能力、組內被動／組間主動休息、屏氣 50 重複組、三個缺口的推論（全部標 🔵 推論或來源等級）。my-site 研究筆記白名單加 `finswimming-training`，網站研究庫可讀。
- 起因：swim-coach 新收蹼泳選手（使用者 2026-10-20）；swim-coach 端的蹼泳成績、配速已做，課表待教練用過推論再定。

## 下一步建議（蹼泳）

- 教練實際用推論練過後，把確認可行的部分寫進 canonical（可能是 `periodization/set-design.yaml` 加蹼泳的組型註記，或新開 `periodization/finswimming.yaml`，並同步 my-site 版型）。
- 屏氣安全原則若要公開成正式內容，接 `canonical/breathing/safety.yaml`（已有呼吸安全置頂章）。

## 當前狀態（2026-10-18，組課生成器：每趟時間窗）

- `canonical/periodization/set-design.yaml` 的 `generator.set_types` 加 `duration_s`（每趟秒數，逐字轉自 `intents.duration_zh`）：組型以每趟時間定義，距離是依泳者速度算出來的結果。慢的泳者純速自動改短距離、50 m 對慢的人可以是閾值組。
- 純速加 `rest_by_age`：12 歲以下趟間 2 分／組間 4 分，13 歲以上 3 分／6 分（教練 2026-10-18 決定；依據寫在欄位 note_zh）。
- 使用端：my-site 課表引擎（`next/assets/js/workout.js`）與 swim-coach 雲端版。

## 下一步建議（組課生成器）

- 金字塔、遞減、分段游等組的結構變化：先在本機游泳書找依據，找到才加進 set-design。
- 「每趟 45 秒以下、臨界游速、短休」能否算閾值組：查無研究，維持不排。

## 當前狀態（2026-10-15 晚，起跳轉身補強＋第 7 技能「開放水域與鐵人」）

規格與完成紀錄全在 `plans/補強_轉身與鐵人_2026-10-15/`（spec A–F、各 _完成紀錄.md）。
- 起跳轉身／水下：starts-turns.tech.49–59、move.8–14、ST6–ST20、UDK6–UDK10、5 個問題。
- 新技能 `open-water`：tech.1–19、move.1–8、OW1–OW15、6 個問題；taxonomy、validate、工具清單已登錄。my-site 第 7 頁 `/cortex/vortex/open-water/` 已上線（my-site `9a47700`）。
- 鐵人訓練架構 tech.14–19 已依外部查證改寫：`Research/鐵人泳訓/{sources,verdicts}.md`（26 筆全文來源；🟢 只給研究，實務／論壇用 🔵 並標類型）。
- **證據規則（使用者 2026-10-15 定）**：只引讀到全文的來源；沒有依據不准自訂數字上限或處方（UDK7 曾被自訂 25 m 上限，已撤）。
- 鐵人迷思：`Research/鐵人泳訓/myths.md` 17 條判定；已寫入教學誤區 open-water.err1–2（不用學踢腿、一定要雙邊換氣）、常見說法判定 tech.20–24，跟游（tech.4）與防寒衣（tech.7）補研究證據。引句以 `tools/check_research_quotes.py` 比對原文（WebFetch 是模型轉述，不能當原文），結果在 `Research/鐵人泳訓/quote_check.md`。規則全文（World Triathlon／World Aquatics 開放水域）WebFetch 取不到，防寒衣門檻、跟游距離只寫「依賽事規則」。

## 下一步建議（鐵人）

1. ✅ **課表工具鐵人模式已上線**（my-site ③ 排一週「對象：鐵人三項」）：規則在 `canonical/periodization/triathlon.yaml`，改規則改這裡。缺口（強度分布、乳酸比例、開放水域配速換算、鐵人減量、每週總量）工具不給預設，等補到全文來源再加。
2. 取得 Cejuela & Selles-Perez 2023、Casado 2021 全文（需使用者手動下載）可補強度分布缺口；規則 PDF 同理。

## 當前狀態（2026-10-16，學習者原話研究：蒐集與分類完成，已飽和）

研究底稿在 `Research/學習者原話/`（不公開、不進 canonical）。規格見該目錄 `README.md`。
- 蒐集：Reddit 3,577 篇、PTT swim 板 8,469 篇（全板）。原文只在 `_raw/`（gitignored）。
- 工具：`tools/collect_learner_speech.py`、`tools/build_framework_card.py`、`tools/map_learner_speech.py`（extract／map／merge；`--round N --source`；`VORTEX_ENGINE=m3|codex`、`VORTEX_SHARD=k/n`；map 只送未分類句子；merge 依原文去重並統一 non_perception 鍵）。
- `units.jsonl` 1,075 句：Reddit 兩輪＋PTT 兩輪。**Reddit 與 PTT 都判定飽和，停止蒐集**（report 第七、八節）。
- 已落地 canonical（只在 diagnostic，不上網站）：`free.L1.diagnostic.sinking_triage`（沉的四步分流）、`free.L2.diagnostic.unfelt_error_signals`（看影片才發現／口令接不上；問句是外加狀態＋開放題）；公開層：呼吸章先排除一般體能。
- 使用者判斷：恐懼接 `psych.fear.*`；翻滾暈、冷水撤出；器材依賴、仰式鼻子進水屬吻合；左右不對稱不是缺口（L 級按側別判）。

## 下一步建議（學習者原話）

1. 研究線可以收：無待辦。若要再用這批語料，方向是把 `units.jsonl` 當 typical_speech 的補充來源（需人工逐句審，全部仍是 🔴）。
2. 若再跑大量分類：改直接呼叫模型 API，不經 `codex exec`（代理程式開銷大、撞額度 4 次）。

## 當前狀態（2026-10-14 晚，三層重構＋全庫內容檢查：全計畫完成）

- 規劃書 `plans/三層重構與全庫檢查_2026-10-14.md` 的 Phase 1–5 全部完成，§7 最末段有完成總結；不再排 shotclock 接續。
- **Phase 2 內容審查全數完成**：逐條紀錄在 `plans/內容審查_2026-10-14.md`，追蹤表每個 canonical 檔都有狀態列。本窗收掉的項目：
  - 2.7 W022：讀原文補述或撤下，W022 歸零。
  - 呼吸 `_index`／framework。
  - 2.8 審查軌跡：W029 60 → 0。
  - 2.4 Drills 全 7 檔。
- **本輪確立的規則**（已寫進 CLAUDE.md）：
  - 修訂史寫在 `maintenance_note`，公開文字只寫最終說法（W029）。
  - health 改 drafts 不改產物（E019）。
  - Drills 頂層 `abc_type` 是公開篩選軸，不是診斷外洩。
- **外派教訓**：
  - codex 會做超出 finding 的結構改動，例如把 70 筆 abc_type 搬進 diagnostic，驗收一定要看 `git diff` 的結構面。
  - codex 會把 validate 報告存進紀錄夾，`build_indices` 已排除 `驗證/`。
  - drill 無出處時，codex 傾向寫「Vortex 編製」，正確寫法是「通行的…練習形式；本庫未取得可定位的單篇出處」。
- 驗收：
  - validate 0 ERROR／140 WARN。
  - my-site 22 specs PASS、121 舊網址對應。
  - 兩 repo 的 MAP／CLAUDE／HANDOFF 已對齊；code-audit 完成。

## 下一步建議（三層重構完成後）

1. swim-coach 的 `vendor/vortex` submodule pin 落後於三層重構（moves.yaml、Drills 修正、來源墓碑）。下次動 swim-coach 時更新 pin，並確認 `generate_menu.py` 讀頂層 `abc_type` 仍正常。
2. W002 增加的幾筆是「無出處署名」的刻意狀態，不必處理。W003 孤兒條目（127）是另一條長期工作，見 gap_report。
3. unverified 來源裡，原文取不到的（例如 StatPearls 2023 前鋸肌、Sengoku 2020）已在 registry 註明；有機會取得全文時再回補。

## 當前狀態（2026-10-14 13:50，三層重構 Phase 1／3／4 完成，Phase 2 剩 2.4 Drills／2.7／2.8）

- 網站已改成知識、應用、研究庫三入口，正式站上線（my-site `52b202c`）。研究庫包含 613 筆來源條目頁、14 份審查與裁決紀錄、研究筆記、研究底稿；知識點頁可以點進來源，也能看到「這條結論怎麼來的」。
- 內容審查已完成：
  - 2.1 健康 47 份與呼吸 4 份。
  - 2.2 心理。
  - 2.3 動作。
  - 2.4 problems。
  - 2.5 動作圖譜。
  - 2.6 週期化與發展。
  - 逐條紀錄在 `plans/內容審查_2026-10-14.md`。
- 新的驗證守門：
  - E019：injuries.yaml 必須等於 drafts 重建結果。
  - W028：public 文字不得出現診斷用語。
  - W029：public 文字不得有審查軌跡，目前 60 筆待 2.8 清理。
  - sync 端統一剝除 `maintenance_note`。
- 接續：shotclock 17:30（`shotclock-20261014-1730-sttw`），runner 找不到 claude 的 bug 已修。做法見 `plans/三層重構_接續指令.md`。

## 當前狀態（2026-10-14 午，三層重構 Phase 3 大半＋Phase 2 開跑）

- 使用者授權自主跑完整個計畫（不用等、codex 無流量）。checkpoint 在 `plans/三層重構與全庫檢查_2026-10-14.md` §7，接續指令在 `plans/三層重構_接續指令.md`，已排 shotclock 11:40。
- 已完成：
  - W3.1 泳式動作遷入 `canonical/instructional/moves.yaml`。
  - W3.2 散文撤到研究庫 `/vortex/research/drafts/`，剝除診斷語，Bridge 退役。
  - W3.3 課表改連知識點。
  - W3.4 decision_trail 索引。
  - 稽核閘門：呈現層漂移 0、診斷語 0、外連 0。
- Phase 2：MiniMax 初讀背景跑中；2.1 已驗證 6 份 health draft，並全批修正 49 條自編引用標籤。

## 當前狀態（2026-10-14，三層重構 Phase 1 完成）

- 使用者核准 `plans/三層重構與全庫檢查_2026-10-14.md`：網站分成資料庫／呈現／應用三層，並審完全庫內容。checkpoint 在該檔 §7。
- Phase 1 機械稽核：新工具 `tools/audit_layers.py` → `reports/layer_audit.md`。已證實的問題：
  - 散文頁（Instructional／Technica／Bridge）直接上線，且落後 canonical：53 筆漂移候選。
  - 診斷語在 39 頁、450 處外洩，主路徑是散文。
  - 6 泳式頁的 51 個動作與 `water-sense.md` 由 my-site 手動維護，不在 canonical。
- 已修：
  - canonical public 文字裡 6 處 A/B/C 型字樣（back.err5–9、free.L3.evf）。
  - validate 新增 W028 防再犯。
  - my-site drill／心理頁的來源改顯示書目，不再印 `src.*`。
- validate 0 ERROR。WARN 為 W003 119／W022 7／W002 4／W008 3。

## 下一步建議（三層重構）

1. Phase 2 批 2.1：health＋breathing 內容審查。派 codex 前先查額度；追蹤檔 `plans/內容審查_2026-10-14.md`。
2. 散文漂移與診斷語外洩要等 Phase 3（散文撤出呈現層）才會歸零，在那之前不必逐頁修散文。

## 當前狀態（2026-10-13，水下安全立場更正）

- `breathing/safety.yaml` 原本寫「零水下憋氣」，檔頭還把三方聯合聲明誤引成「只能在水面、絕不在水下」——這正是同檔 `policy_boundary_zh` 自己警告的引用不實。使用者指出這把正常訓練和危險行為混在一起：50 m 衝刺幾乎不換氣、轉身水下段每趟都要練。
- 已改成條件式立場（`5aebd5b`）：致命的是「游前過度換氣＋憋到極限（比遠比久、反覆挑戰最長）＋無專人盯」這個組合；出發／轉身水下段、限量水下海豚腿、少換氣衝刺是正常訓練，照聲明條件做。CO2／閉氣表仍不入水。`training.yaml` 的 CO2 表三欄同步、`_index.yaml` gist 改寫；validate 0 ERROR、WARN 數不變（133）。
- 往後寫安全內容的判準：**分清「哪一種行為」危險，不要用「在不在水下」這種地點粗分**；機構規範照原文的條件與例外講。
- my-site 課表工具的水下海豚腿段直接讀這條 `rule_zh` 當安全說明。

## 當前狀態（2026-10-07，器材教學與研究站內化）

- 使用者明確要求保留自己的文章／站內練習連結，不再外連其他網站；器材份量與時間可手動設置，不把自動配速／換裝處理當成這次前置工作。
- 器材指南移除 11 個外連，保留內部 drill、課表與章節入口。一般上下打水型蛙鞋與特殊四式款分開，撤下特定品牌說明外連；呼吸管補齊穿戴、自然口呼吸、扶牆排水與短段練習。
- 研究重點直接寫入正文：同速乳酸、全力運動學、長期阻力／助力與單次阻力暖身；各項連到排課意義並保留樣本、摘要／全文與急性／長期界線。出處以文獻名及 DOI 純文字保存。
- 本次只改 Instructional 散文，不改 canonical、Drills、推薦或計時程式；驗收與發布詳見 my-site 研究資料夾內 implementation.md。
- 已發布：來源 `7d21644`，notify-mysite `37633551661` 成功；my-site `056f7b2` 部署 `37633473917` 成功，正式站手機／桌面、正文零外連與自有入口驗收通過。

## 下一步建議（器材內容修訂後）

1. 課表整合可先提供可手動調整的用途與組型，不必等器材配速、池長或換裝的自動處理。
2. 後續新增器材內容同樣先把必要使用方法寫進自己的文章，保留站內延伸閱讀；研究資料保留可追溯識別，不用外連代替解釋。
3. FrPad1、Br5 延續待複審；本輪未把尚未審核的候選直接加入自動推薦。

## 當前狀態（2026-10-07，器材使用指南）

- 使用者決定先把器材的詳細使用方式加入 my-site，再依使用方式擴充推薦課表。
- `Instructional/游泳器材使用指南.md`：九類器材、繩分四型；各項包含使用目的、穿戴／開始步驟、適用條件、drill 與完整游配對、觀察與退階。示例劑量明示為實務設計；各章有穩定錨點，公開頁走既有文章版型。
- `UDKLow1` 保留 ID，改為「水面呼吸管蝶腿」：移除呼吸管可持續水下供氣及固定 25m 的錯誤要求，更新目的、步驟、感知訊號、body_position。功能邊界來源改掛 Pollock（2015）；舊 FINIS 無法識別來源設為墓碑。操作設計與外部功能說明分開，不把 DAN 當成蝶腿處方研究。
- `_INDEX.md` 加入文章；notify-mysite 補 `Instructional/**`，後續修改指南也會觸發同步。canonical 驗證 0 ERROR／133 WARN，地圖與四份索引已重生。
- my-site 對應網址：`/vortex/instructional/equipment-guide/`；首頁、常駐目錄、排課頁練習庫有入口。發布與瀏覽器驗收記錄在 my-site `research/swim-equipment-2026-10-07/implementation.md`。

## 下一步建議（器材指南後）

1. 根據使用者閱讀與池邊使用回饋調整指南；後續課表再接器材用途、先決條件、配速來源及完整游檢查，不設通用器材配速百分比。
2. 既有 `FrPad1` 靜止受壓與 `Br5` 夾住物件的成功訊號需內容複審，不能直接等同捕水或蛙腳推進有效；本次未修改這兩條。
3. 延續先前全庫審查的範圍外內容與待查來源；器材指南的教學配對不是所有族群的長期成效證明。

## 當前狀態（2026-10-02，全庫內容審查：59 處矛盾與錯誤修正完畢）

使用者要求檢視渦流計畫是否有矛盾或明顯錯誤。讀過 teaching-errors（104）、technical-analysis（222）、l-indicators、
water-sense-levels，找出 59 處；全部處理完，逐條紀錄與裁決在 `plans/內容審查_2026-10-01.md` 與 `plans/內容審查_2026-10-01/`。
- **A 類 18 條（事實／算術／筆誤，直接修）**：蛙式肘露水回臂違反 SW 7.3、背→蛙「背面朝上」、自由式下踢誤寫屈膝、
  「前臂正對水流升力係數最大」（應為阻力係數）、假公式與假比例、Pink 1991 歸屬、Gonjo／González-Ravé 殘留引用、Race Club 確定性統一 🟠。
- **B／C／D 類 41 條（三方辯論：MiniMax-M3 ＋ Sonnet ＋ Opus 裁決）**：第一手查證 Marinho 2010（指縫）、Psycharakis & Sanders 2008
  （200 m 自由式，非仰式）、蛙式髖內旋（屈髖屈膝下內旋使腳在膝外側）、Barrowman 為 wave。主要改動：SR–SL 不是必然負相關、
  踝柔軟度「優先於力量」全庫撤除、仰式呼吸兩條調和、蛙式手腳重疊／收腿快慢、四式疲勞序列中無量測者降 🔴、拳頭游指標統一百分比。
- 驗收：validate 0 ERROR／133 WARN（原 135），地圖與索引已重生，每批獨立 commit 並推 master。
- **範圍外未讀**：psychology、health、movement、problems、Drills、散文 .md、periodization 細讀；散文底稿沒有同步本次修正。

## 下一步建議（內容審查後）

1. 同一套方法審查範圍外的 canonical：先 psychology（3.8k 行）與 health/injuries（5.4k 行），兩者都含高風險主張。
2. 追查仍待查證的來源（清單在 `plans/內容審查_2026-10-01.md` 收尾段），查到後回填或撤下對應句子。
3. 散文底稿（Instructional/*.md）與 canonical 已有落差，若仍要當研究底稿用，需另批對齊；若已不用，可在 MAP 標註退役。

## 當前狀態（2026-09-26，蛙腿推進機制更正）

**使用者在新版網站讀到 `breast.err1`〈踢腳主要是旋轉動作〉與 `breast.tech.9`〈蛙腿推進機制〉互相矛盾，查證後整條證據鏈更正。**
兩篇原文都用 NCBI E-utilities 取摘要逐字核對（`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=<PMID>&rettype=abstract&retmode=text`，PubMed 網頁會擋 reCAPTCHA）。
- **矛盾**：err1 的正解「直接向後推水」正是 tech.9 標題否定的模型；err1 同段又說外、內擺動「不是推進主角」卻引用「主推進是外擺→內夾渦流合併」。
- **對原文**：Tanaka, Hayashi & Isaka 2024（J Biomech 176:112329，PMID 39305856）是**一位選手、一次踢腿**的 CFD；摘要說外擺渦流使速度**增加**、內夾渦流**維持**速度、兩段渦流在內夾後合併向後脫落，**沒有**說哪段是主推進。「完整確認」「主推進機制」「而非反作用力」三個說法都超出原文；「渦流 vs 反作用力」本身是假二分（向後脫落的渦流帶走向後動量＝反作用力）。
- **作者歸屬錯誤**：`src.hayashi-2025`（r=0.89）真實作者是 **Koga et al.**（Sports Biomech 25(5):773–790，PMID 41211735，14 人、單腳壓力感測器、沒量渦流）；散文底稿另把 r=0.89 歸給 Nicol 2022。r=0.59 是**膝伸展階段**不是 insweep。
- **改了什麼**：`_sources.yaml` 把 `src.tanaka-2024-a/-b` 設墓碑併入 `-c`（verified，含 DOI／PMID／使用邊界），`src.hayashi-2025` 改 verified＋正確書目（id 不改名，讀者引用寫 Koga）；`teaching-errors.yaml#breast.err1` 重寫物理原因與正解；`technical-analysis.yaml` 的 tech.9（改標題）、tech.12（改標題）、tech.14 相位；`l-indicators.yaml` 3 處改指 `-c` 並修正 L5 一條「text 只寫來源名」；`stroke-demands.yaml` 的 Koga measurement_conditions 補 n、endpoint 改 `foot-propulsive-force`；散文 `Instructional/蛙式教學誤區深探.md`、`蛙式深度技術分析.md`、`蝶式深度技術分析.md`、`Bridge/蛙式感知橋接.md`、`Technica/技術指標_L級對應框架.md` 同步。my-site 手管的 `data/vortex/breast.yaml` 動作 2／6 同步改（另更正動作 6 口令「手要用力夾」→「腳」）。
- 驗收：validate 0 ERROR／135 WARN，地圖與索引已重生。
- **未處理**：散文 237 行「Nicol et al. 2022：疲勞導致 insweep 腳速下降」仍未查證（已標未查證）。

## 當前狀態（2026-09-12，E組完成）

**插隊完成（2026-09-12，來自 swim-coach 側的追問）：`set-design.yaml#variables.var_rest` 新增 `stroke_economy_zh`，回答「休息要不要按泳式分」。**
結論是**不分**，而且過程推翻了兩件常識。Capelli 等（1998，n＝20 菁英，1.5 公尺／秒）每公尺能量成本實測：自由式 1.23、仰式 1.47、蝶式 1.55、蛙式 1.87 千焦耳／公尺；Barbosa 等（2006，遞增式 200 公尺至力竭，逐次呼吸）排序一致。① 常說的「蝶式最耗能」是錯的，**蛙式才是最貴的**，蝶式在它之前。② 但這不構成按泳式給不同休息的理由——上面測的是**同一絕對速度**下的成本，而組課從來不是叫人四式游一樣快，每一式各自用自己的相對強度（自己的臨界游速、自己那個距離的最佳成績）。**相對強度一旦對齊，能量成本差異已經被配速吸收掉了**，不該在休息上再收一次。泳式差異進入的是「目標時間」那一格，不是「休息」那一格。留一個 🔴：尚無研究比較四式在**各自相對強度下**的恢復動力學，有了要重判這條。
`_sources.yaml` +2（858 → 860），兩筆摘要都經 Europe PMC REST API 取全文逐字核對（PubMed 擋 cookie、Thieme 403，走 `https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:<PMID>&resultType=core&format=json`）。**Capelli 已出版摘要有一處小數點誤植**：1 m/s 那組把蛙式印成 0.124 kJ·m⁻¹，與同句其他三式差一個數量級、也與 1.5 m/s 的 1.87 不相容，正確應為 1.24；本庫一律只引 1.5 m/s 那組。Barbosa 的 n＝26 是**每式各自的小樣本**（蛙 5／仰 5／蝶 4／自由式 12）且全為國際級，只支持**排序**，不支持逐式點值或比值外推，更不支持兒童與初學者——兩條使用邊界都寫進 `notes`。
驗收：0 ERROR／136 WARN，索引重生 1016 records／860 sources，高確定性無來源 0。`KNOWLEDGE_MAP.md` 無異動是對的（加欄位不是加節點）。

**同一批第二件：`generator.anchor_tiers` 的 tier_c 🔴 結案，但結案方式不是補係數，是換模型 ＋ 改分級。**
原文寫「只有其他單一距離成績 → 用距離—時間關係外推到 400；⚠️ 外推係數本庫尚未查證」。查完之後三個結論：
① **單點外推在數學上就不成立**，不是係數沒查到。兩點法直線與 log-log 冪次**都是兩參數模型**，一個計時點少一條方程式。要硬做只能借族群平均的衰退指數——但個體的「短距∶長距」比正是訓練要改變的東西，借族群值等於把要量的訊號抹掉。**單點已從 tier_c 移到 tier_d**（自校準）或走 embedded_test。
② **有兩點時係數根本不必登錄**，它是逐人現場擬合的：k＝(log T₂ − log T₁)÷(log D₂ − log D₁)，T₄₀₀＝T₂×(400÷D₂)^k。跑步界那個 1.06 不該搬進來——那是跑步世界紀錄的族群擬合值。
③ **模型要換成 log-log，不能用兩點法直線外推。** Osiecki 等（2014，n＝8，19±1.1 歲受訓男性，25 公尺池，50／100／200／400 全部實測）逐一比對：用 100＋200 預測 400，**直線法偏差 −14.25 秒**（p＝0.003，Bland-Altman 不一致），**log-log −2.5 秒**（p＝0.382，一致）；真實 400 平均 276.3 秒，即直線法快了約 5%、log-log 約 0.9%。用 50＋100 預測 200 同方向（−5.52／p＝0.03 vs −0.23／p＝0.456）。**偏快是最危險的方向**——目標時間比實際能力快，整組提早掉速、退出規則一直觸發，看起來像「今天狀況差」，其實是錨點推導錯了。
這跟本檔既有立場是同一件事的兩個切面：`distance_choice_rule_zh` 已據 Toubekis 等（2006）寫過「兩點不可換 50／100，否則臨界速度顯著高於乳酸閾值速度」，那是在**閾值效度**上看到的；這次是在**400 預測誤差**上再看到一次，方向相同——短距離抬高速度—距離直線的斜率。
🔴 **保留**：n＝8、單一研究、非索引期刊（JEPonline，ASEP 官方站取全文 PDF 逐頁核對）、全為自由式青年男性；兒童、初學者、蝶蛙仰皆無資料。**tier_c 因此永遠標「外推」，不因換了模型就升級成「估計」。**
`_sources.yaml` 860 → 861。驗收：0 ERROR／136 WARN（加 `source_ids` 前一度 137——`extrapolation_source_ids` 這種自創欄名驗證器不認，會把新來源判成無人引用的孤兒，欄名必須是 `source`／`source_ids`）。索引 1016 records／861 sources。

**這批的起因值得記一筆**：swim-coach 的 `vendor/vortex` submodule 釘在 `6389b7a`，落後 master `aa708ee` **208 個 commit**，看不到 `set-design.yaml` 與 `decisions.yaml`。於是 swim-coach 那側的「游泳文獻沒有依段落給休息秒數這種表」這類**否定型結論**——寫入當時為真、submodule 更新前已為假——被當成事實，害一個 178 行的研究章節重複推導 Vortex 前一天就做完而且更嚴謹的東西，還憑空標了一個不存在的 🔴 缺口。Vortex 這側的教訓只有一條：**canonical 推進後，下游 submodule 沒跟上等於沒發生**，所以本 repo 的 push 不是收尾裝飾，是讓三端（canonical／swim-coach vendor／my-site data）同源的唯一途徑。

使用者已確認執行 W18–W25。進度與驗收見 `plans/E組_執行清單.md`。

W18–W25 實作與本機驗收完成：六式共 73 題，從 333 筆候選整理，公開同步與四欄問題頁已接線。
覆蓋四組為 1／43／26／3；6 題有陸上介入、2 題有水中介入。`links.interventions` 與
`links.water_interventions` 分開，水中內容不消除陸上或 drill 缺口。
`gap_report.json.problem_coverage` 為機器報告；`plans/E組_覆蓋驗收報告.md` 為本次快照。
validate 0 ERROR／136 WARN；驗證器與索引 138 項、公開同步 11 項、movement 8 項測試通過。
網頁已驗 309 站內連結／9 頁、篩選／搜尋／深連結與 320–1440px；my-site `476089d` CI 成功，
公開頁重跑同一驗收全通過。使用者明確授權推送後，W25 `6894568` 與交接 `d9b14b6` 已進 master；
同步 [CI 34701654801](https://github.com/Hangsau/TheVortexProject/actions/runs/34701654801) 成功，公開資料無差異。

## 下一步建議（E組）

E 組 W18–W25 已完成實作、驗收、推送與同步；沒有待推送的 E 組工作。
問題內容若需補充，先看現有缺口與候選裁決，不以湊滿四欄為目的增加介入。
本計畫已獲開始授權，中斷後依 checkpoint 接續，不重跑計畫確認。

**週期化層剩下的缺口（非 E 組範圍，不擋 E 組）**：tier_c 的 🔴 已結案（見當前狀態），但留下一個**外推邊界**的 🔴——log-log 在**兒童、初學者、蝶蛙仰三式**上完全沒有驗證資料，現有比對只有 n＝8 的自由式青年男性。這個缺口不影響生成器運作（tier_c 一律標「外推」），只有在想把 tier_c 升級成「估計」時才需要處理。要補的話，方向是找四泳式或青少年樣本的多距離實測，不要再找「係數」——係數是逐人擬合的，不存在可登錄的常數。

## 上一階段狀態（2026-09-12，組課設計）

外部筆記「游泳訓練設計完整指南」查證後整合，新增 `canonical/periodization/set-design.yaml`（11 節點）。這批不是補三個洞，是補**整條設計鏈**——起因是先前做自動課表生成時卡住，根因是庫裡沒有一份從「量什麼錨點」到「一組怎麼開」再到「什麼條件停組」的完整決策鏈，所以這次一路寫到機器可讀的參數區塊為止。

**鏈的形狀**：錨點測驗（T25/T50/T100 + T200/T400 → CSS）→ 選能量系統意圖（六種）→ 四個變數照固定順序決定（距離 → 目標秒數 → 休息 → 趟數）→ 週組裝（間隔規則 + 1–6 課次預算）→ 階段配比 → 監控與退出條件。最後 `generator` 節點把整條鏈壓成 `inputs` / `derived`（五條公式）/ `set_types`（六型，各帶距離域、目標推導、休息秒數、退出條件、每週上限）/ `assembly_rules` / `refusals`（五條拒絕生成的條件），課表生成器直接讀這一節就夠。

**查證結果先行**：筆記裡六個數字沒過關，全部逐條裁決後寫進 `unverified_claims` 節點（不靜默刪掉，下次有人拿同一份素材來才看得到為什麼不收）。① 「乳酸 ≥20 mmol/L」查無出處，游泳第一手值 4×50 自由式（休 2 分）男 14.1±3.1／女 15.3±3.1，改採 **10–16，個體上緣偶達 18**。② 「完全恢復至少 48 小時」只有二手教練講義，48 小時是 **DOMS 峰值**的時間軸被挪用，改成可觀察判準（同條件熱身能回到正常速度且技術完整才算恢復）。③ 「速度衰退 >3–5% 停組」文獻全是槓鈴平均速度，且 3–5% 對 25 公尺衝刺只有 0.3–0.6 秒、落在手計時誤差內，改成 **max(0.5 秒, 3%)**。④ Taper 2.4% 來源是真的（Hellard 2013），但三處身分講錯：觀察性非因果、2.4±1.6% 是最佳群集而整體平均是 1.7±1.7%、負荷型態是**兩個峰**不是一個。⑤ NSCA work:rest 表來源真（Haff & Triplett 4th ed. Table 3.6）但筆記版本**四列全錯**，含一個表裡不存在的類別和一列方向寫反的有氧列，已改用逐字值。⑥ Swim Smooth 心率分區表——官方頁面明寫心率對游泳者「從來沒真正站穩」且**整頁沒有任何心率百分比**，該表另有內部矛盾（Z4 上緣 82% 與 Z5 下緣 90% 中間空 8 個百分點），刪除，只留三個逐字 CSS 配速偏移。

**最重要的一處是語意修正不是數字修正**：筆記把 CSS 寫成「能穩定維持 20–30 分鐘的有氧閾值」。數字活下來但意思整個反了——Dekerle 2010 量到的 24.3±7.7 分鐘是**力竭時間**，期間乳酸與攝氧持續爬到峰值的 95±5%，CS 落在 **severe domain**，不是可維持閾值。這直接改掉一條設計規則：不寫 CSS 連續 30 分鐘游，改寫間歇（10×400 @CS 休 40 秒是有證據的形式，總時長 53.9±2.7 分鐘可完成）；未成年更只能寫間歇（連續游會超過 sMLSS，10×200 間歇才對得上）。

**USRPT 按證據現況寫，不按主張寫**：兩份自出版非同儕審查公報；系統性回顧篩 1347 篇、評估 15 篇、**15 篇全數排除**；2024 scoping review 篩 90,612 筆只留 4 篇且全是急性反應。「1:1 work-rest」**從來沒被測量過**，那是回顧的分類語言。急性數據直接反駁低乳酸主張：20×25 賽配速 BLa 7.7±2.4 → **13.6±3.1**，3 分鐘後仍 11.3±2.6，RPE 18.0±1.6；青少年交叉試驗 USRPT 乳酸心率確實低於 HIIT，但**每划距離與划頻指數顯著更差**。採用它三件事（賽配速結構、失敗規則、可量化指標），不採用反陸訓與反次賽配速量。

**新增**：`_sources.yaml` +22 筆（836 → 858，零重複）：CSS 證據鏈 14 筆（Wakayoshi 1992/1993、Dekerle 2005/2010、Pelarigo 2011、Toubekis 2006/2011/2013、Scott 2024 分泳式信度、di Prampero 2008、Nikitakis 2019 兒童、Piatrikova 2018 3-min all-out、Zacca 2016、Rizzato 2018）、可疑數字裁決 3 筆、USRPT 5 筆。四筆 `verification_status: unverified` 照 schema v2「不確定就不要填」處理，對應主張一律只做質性使用。

**驗收**：0 ERROR／**138 WARN**（基線 140，比基線低）；索引重生為 **943 records／858 sources**／179 drills；高確定性無來源 0。`tools/build_knowledge_map.py` 的週期化檔名清單是硬編碼的，已補 `"set-design"`（沒補的話新檔在 `KNOWLEDGE_MAP.md` 裡會靜默消失）。

**寫在前面的兩個踩雷點**：`overview.steps` 原本用 `{no: 1, ...}`，YAML 1.1 把未加引號的 `no` 解析成布林 `False`，`build_indices.py` 直接 crash（`'bool' object has no attribute 'endswith'`），已改 `step_no`；`observation_basis` 不要寫成 `observation_basis_zh`，W011 認前者。

## 下一步建議（本批）

**本批已全部完成。** canonical `3ee2bac` → `55fb011` → `51b7641` → `342575b`、my-site `4f8e054` / `ee6fe09` / `845f831` 與兩次自動 sync，CI 綠，線上已驗（HTTP 200；主題 5 區段字面 `**` 0、空 `<p>`／`<td>`／`<span>` 各 0、六個診斷鍵 0 次外洩）。入口 https://hangsau.github.io/cortex/vortex/periodization/#set-design 。素材 `resources/raw/notes/游泳訓練設計完整指南.md` 已依規則刪除。

**收尾兩次結構性更正（都是使用者指出的設計錯誤，不是筆誤）：**

① **缺錨點不得拒絕出課表**（`51b7641` 之前的 `3ee2bac`）。原本 `generator.refusals` 寫「缺 T200/T400 → 不輸出」。實際上四個變項只有目標時間需要錨點，退出規則（本組最快趟 ＋ max(0.5 秒, 3%)）本身是相對的，第一趟游完就有基準——一個變項的缺失被寫成否決整張課表。改成 `anchor_tiers` 四級降級（實測／估計／外推／**自校準**）＋ `embedded_test_zh`（把計時排進當堂課表當主組的一部分，兩次後升級成精確值），拒絕只剩兩類：安全（有症狀）與結構性輸入缺失（泳式／池長／每週課數／每課分鐘／階段）。同軸規則已寫入全域記憶 `feedback_degrade_dont_refuse_on_missing_data.md`。

② **配速改用百分比，固定秒數只是輸出格式**（`51b7641`）。來源給的是固定偏移（穩定 ＋6 秒、輕鬆 ＋8–10 秒／100 公尺）。關鍵發現：固定秒數與百分比在 `CSS = 秒數 ÷ 百分比` 相等，把四個值代進去——＋6⟷×1.06、＋8⟷×1.08、＋9⟷×1.09、＋10⟷×1.10——**交叉點全部是 CSS = 100 秒／100 公尺**。四對同時交在同一整數表示固定秒數是百分比模型在 1:40／100（來源預設的休閒泳者）附近的線性化，是池邊心算的產物。我先前用 `≥80 / <80` 雙規則「補救」快泳者那一段，那是把來源的線性化誤差硬編進一半值域——已刪除，改單一模型 `steady = CSS × 1.06`、`easy = CSS × 1.09`。**生成器沒有心算限制，不應繼承來源的心算簡化**。

接線過程的三個踩雷點已寫進 `my-site/HANDOFF.md`，這裡只記對本 repo 有約束力的那條：**`tools/build_knowledge_map.py:401` 與 `my-site/tools/sync_vortex.py:66` 各有一份硬編碼的 periodization 檔名清單**，canonical 加新檔要同時改兩處，否則新檔靜默不進地圖也不出站，而且兩邊都不報錯。另外 canonical 的多行規則欄位（不縮排＝新條、縮排＝續行）在 my-site 由新的 `richlines.html` 逐行渲染，有**兩類**約束要在 canonical 這側顧好：① 接續行時不插空白，某行停在中文、續行開頭是 ASCII 就會黏成 `走decisions.yaml`（不可改成自動補空白，會破壞 `0.40` ＋ `（95% 信賴區間`）；② 粗體 regex 是 `\*\*([^*\n]+?)\*\*`，**不能跨行**，`**…\n…**` 會原樣印出星號。兩者都有一次性稽核腳本寫法記錄在本次 session。

**尚未接線（使用者未裁決）**：整條設計鏈目前**沒有任何程式讀它**。四個接點是 —— (a) `swim-coach/engine/schemas.py` 的 `SessionSetBlock` 缺 `target_time_s` 與 `rest_s` 兩個欄位（四變項只有距離有家，是結構缺口不是資料未填）；(b) 沒有 `generator.derived` 的公式求值器；(c) `decision.py` 選模板前沒有跑 `refusals`；(d) `tier_d` 自校準路徑未實作。另 `tier_c` 的距離—時間外推係數仍標 🔴 未查證。

接線過程的三個踩雷點已寫進 `my-site/HANDOFF.md`，這裡只記對本 repo 有約束力的那條：**`tools/build_knowledge_map.py:401` 與 `my-site/tools/sync_vortex.py:66` 各有一份硬編碼的 periodization 檔名清單**，canonical 加新檔要同時改兩處，否則新檔靜默不進地圖也不出站，而且兩邊都不報錯。另外 canonical 的多行規則欄位（不縮排＝新條、縮排＝續行）在 my-site 由新的 `richlines.html` 逐行渲染，**接續行時不插空白**——某行若停在中文、續行開頭是 ASCII，線上就會黏成 `走decisions.yaml`；斷行位置要在 canonical 這側顧好。

**上一批開的規劃線仍在：`plans/E組_問題索引層設計與派工.md`（W18–W25）**，下一步 W18 建 `canonical/instructional/problems.yaml` 骨架 + `validate.py` 三處註冊，微 diff 自己做。

## 上一階段狀態（2026-09-11）

外部筆記「蛙式蝶式換氣抬頭抬腳矯正」查證後整合入庫。原筆記八成內容本庫已有（`breast.err7/8/9/13` 四條抬頭換氣誤區，胸壓、Biondi、單臂蝶、低位換氣、蛙式呼吸管等 drill 都在），真正的缺口是**矯正法層**——「抬頭壓髖要怎麼斷」沒有條目，所以只補這一層。

**查證結果先行**：筆記有三處要改才收。① 它斷言頭髖連動「跟速度完全無關」——Alves 1999 逐字寫抬頭的不良效果會隨速度提高而在「技術較熟練」那組被削弱、但另一組不會，所以結論（放慢沒用）成立、機制敘述要改寫，不能寫成絕對。② 網球夾下巴 drill，筆記說「下巴縮太低球也會掉，同時避免兩種極端」——Swimming World 原文只寫抬頭會掉球，沒有這個說法，已剔除並在來源 notes 標為「整合時抓到的加料」。③ 蝶式換氣時機筆記寫「推水最後三分之一」並歸給 USMS 論壇，Lepinski 原文是 "Breathe when your arms pull under your torso"，採原文措辭。論壇討論串一律不登錄成來源（那正是 `src.swimswam-a/-b` 被立墓碑的型態），只收具名具日期的文章。

**新增**：`_sources.yaml` +5 筆（Stallman 2010 蛙式運動經濟性會議論文、Alves 1999 蝶式吸氣運動學會議論文、USMS 蛙式身體位置指南、Swimming World 網球 drill、Lepinski 2020 USMS 蝶式專欄），每筆 notes 都寫死使用邊界。`teaching-errors.yaml` +2 條：`breast.err18`「游慢一點就不會抬頭壓髖」、`fly.err17`「蝶式換氣沉臀只要調速度就會好」，兩條的 `correct_concept` 都指向同一件事——用外部限制把抬頭這個選項物理性拿掉，比口頭提醒有效。`breast.err13` 補上 🟢 證據層（原本只有 🟠 且自承「本檔未記錄觀察者、樣本與量測方式」）。Drills +3：`Br35` 網球夾下巴蛙式、`Br36` 水中步行蛙式划手、`Fl32` 憋氣對照換氣蝶式（照 Alves 實驗設計改寫成可操作的 A/B 對照），9 軸指紋齊全。

**驗收**：0 ERROR／140 WARN（與上一批同基線，未新增警告）；索引重生為 932 records／836 sources／179 drills；`Br36` 是本專案自行整理的 drill，依 2026-09-06「非來源」清查的處置方式只留 `source` 顯示字串、不掛 `source_ids`。

## 下一步建議（2026-09-11 批）

內容整合已全部完成。canonical `97c7693`；`notify-mysite` 自動跑完 `sync_vortex.py` 並推回 my-site `1cbcb66`，Pages deploy success。線上驗收：`/vortex/drills/` 三個新 drill 都在、`/vortex/breaststroke/` 有 `Br35`／`Br36` 與 `breast.err18`、`/vortex/butterfly/` 有 `Fl32` 與 `fly.err17`；三頁 grep 不到任何診斷鍵（`perception_probe`／`signal_structure`／`discriminators`／`type_diagnosis`／`contrast_question`）或 `src.` slug，公開／診斷分層與機器鍵都沒外洩。原始筆記已依 `resources/CLAUDE.md` 刪除。

**接著開了新的規劃線：`plans/E組_問題索引層設計與派工.md`（W18–W25）。**

起因是本批寫完 `breast.err18` 才發現 `movement.intervention.breaststroke-breathing.arm-driven-torso-lift` 講同一個機制、兩邊零連結。掃描確認這不是個案：teaching-errors 104 條全檔只有 2 個 drill 引用、technical-analysis 222 條只有 6 個、interventions 7 條 0 個，而 179 個 drill 沒有任何一個指回 canonical ID。drill 唯一帶問題語意的 `deficiency_fixes`（值域 1–16）是外部書本編號，專案內查不到定義，且與 `category` 不對齊（值 1 橫跨五類），無法反推重建。

規劃結論是**先接線、不寫新內容**：在 `canonical/instructional/problems.yaml` 建 `prob.*` 問題 ID 空間，一條問題把「現象 → 力學解釋 → 陸上動作 → 水中 drill」四欄接起來，Drills/ 零改動。放 `instructional/` 而非新開目錄，是因為 `validate.py` 的 `_domain_of_path()` 取 canonical 下第一層當 domain，新目錄會整批觸發 E008。介入層維持 7 筆不增厚（D組 已裁定那是證據上限），所以陸上欄會大面積是空的——用 `coverage_gap` 明標，空格本身是缺口報告的輸入。

下一步 W18：建骨架 + `validate.py` 三處註冊（`KNOWN_ENTRY_LIST_KEYS` 加 `problems`、`LINKS_ID_REF_KEYS` 加 `interventions`、docstring 一行），微 diff 自己做。

## 上一階段狀態（2026-09-10）

週期決策工具第一版已從流量中斷／重啟後的本機檔案接續完成並發布。上一階段資料、程式、執行紀錄均有保存；中斷點為 2026-09-10 08:05 的 `zones.yaml` 同步比對誤報。兩個 repo 的 29 個原始變更檔已另外備份在 `C:/claudehome/tmp/periodization-recovery-2026-09-10/`，有 ZIP 與逐檔 SHA-256。

新增 `canonical/periodization/decisions.yaml`：八個優先分支、三個情境、1–7 課次分配、共用觀察欄與兩篇新研究摘要。規則是 🔵 專案操作模型，未聲稱已驗證訓練成效。先處理症狀、當日疲勞及反覆退步，再處理近期事件、基線、轉移、進步與維持。修正 RPE／計時方向、不再將所有賽配速對到同一區，並保留疲勞學習研究的任務限制。

週期化目錄由 42 筆補齊既有 GAS／flexibility，再加入四個決策節點，共 48 個穩定 ID；地圖工具改為遞迴收集 ID，索引重生為 927 records／831 sources。my-site 共用這份資料生成互動表、靜態決策表、範例與資料庫入口。`swim-coach` 私人規則不在本批。

驗收：canonical 0 ERROR／140 WARN（原 142）；六份 YAML 經既有中文折行清理後一致。Hugo 170 頁成功；本機 21 項瀏覽器驗收、8,820 條件組合、四個新目錄落點全通過，已目視手機表單與桌面結果。詳見 `plans/periodization-planner-2026-09-10.md`；網站證據在 `my-site/research/periodization-planner-2026-09-10/`。

## 下一步建議（本批週期工具）

本批已完成：canonical `748756ffc4867767ba0399ce6f0a2ba7a655f670` 與 my-site `a37790963e2922b9f2cbd80d2017287ee67a2c90` 已推送，兩端 CI 均按完整 SHA 核對成功；正式站 21/21、8,820 組驗收通過，公開 CSS／JS 與本機一致。入口 https://hangsau.github.io/cortex/vortex/periodization/#planner 。之後依實際使用回饋調整決策，不再從零重建。功能不儲存表單，需用「複製完整安排」保存個案結果；沒有背景研究排程。下方保留其他研究線的歷史待辦。

## 先前狀態（2026-09-06）

### ✅ **Gonjo 族重建：一篇不存在的論文（錯誤 81）、一篇認錯人的論文（錯誤 82）、一個寫反的結論（錯誤 83）——外加驗證器的第二條引用通道一直是盲的**

`src.gonjo`（「Gonjo 2020; Maglischo 2003」）拆解時發現這不是一個複合鍵的問題，而是**整個 Gonjo 族的歸屬是亂的**：註冊表裡有 8 個 Gonjo 開頭的 id，橫跨四篇真論文與一篇不存在的論文，本庫在 17 個引用點上把它們互相串錯。已全族重建。

`_sources.yaml` 827 → **829**（3 筆新登錄 verified、1 筆原地升 verified、2 筆升 verified、7 筆立墓碑）。ERROR 0，WARN **144 → 142**。

**四篇真論文的分工，本來全被壓成「Gonjo 說」。** 拆完才看得出沒有任何一篇能支撐本庫掛在它們名下的多數主張：

| 來源 | 是什麼 | 量了什麼 | **沒有**量什麼 |
|---|---|---|---|
| `src.gonjo-2016`（Sanders RH, **Gonjo T**, McCabe CB, JSSM 15(1):158-166, PMID 26957939） | 數位化**信度**方法學研究，n=3 | 重複數位化的一致性 r=0.93–0.99 | **沒有速度比較**，撐不起任何「隨速度變／不變」的主張 |
| `src.gonjo-2020-upper-body-kinematics`（J Biomech 98:109452, PMID 31708239） | 十名男性**競技**泳者，自由式 vs 仰式 | 肩滾轉 52.88±4.89 vs 49.73±5.73°、髖滾轉 33.79±6.07 vs 39.83±7.25°、SL、SF、放手與恢復期時長 | **只測一個速度條件**；**沒有量手部軌跡形狀**；**沒有做個體差異分析** |
| `src.gonjo-2021-body-roll`（Sci Rep, PMID 33436944） | 同十人，四種強度（最大速度 83–100%） | 幅度隨強度的變化、峰值時點的移動 | — |
| `src.gonjo-2023`（Sports Biomech 22(12):1722-1733, PMID 34380363） | 100 m 蛙式，精英 vs 次精英 | **分段速度**（游進 7–11%、滑行約 13%、pull-out 無差異） | **沒有量划距、沒有量划頻、沒有做疲勞穩定性分析** |

**錯誤 81 — 「Gonjo 2020 個體差異研究」這篇論文不存在。** 本庫在三處（`free.err24`、`back.err2`、`back.tech.11`）寫「現代研究確認菁英自由式選手手部軌跡是相對直線的後推（Gonjo 2020 個體差異研究的核心發現之一）」，全標 🟢。Gonjo T 在 2020 年唯一的游泳運動學論文是 PMID 31708239，它量的是滾轉角與相位時長，**手部軌跡與個體差異兩件事都沒碰**。這是本專案第二次抓到「研究本身是幻覺」（前一次是錯誤 69）。三處的 🟢 主張連同 evidence 區塊已整段刪除，改標 🔵 並在原地寫下更正註記。

**錯誤 82 — `src.gonjo-2016` 認錯論文，而且被拿去撐一個它方法上不可能回答的問題。** 該登錄被用來支持「仰式在不同速度下肩旋轉與髖旋轉幅度不隨速度改變」，並被寫成「2016 的發現由 2021 延續」的一條研究脈絡。實際那篇是 Sanders 主筆的**數位化信度**研究，n=3、單一速度、沒有速度間比較——那條 2016→2021 的傳承是編出來的。已升 verified 並寫死使用邊界；本輪後它不再被任何條目引用（W008 +1），照 `src.gonjo-2018` 前例保留不立墓碑（它是真論文、id 字面值是穩定鍵）。

**錯誤 83 — 結論寫反：時序前移是自由式的特徵，不是仰式的。** `back.tech.2` 寫「仰式在增加強度時……轉移旋轉峰值至划手週期前段」。Sci Rep 2021 原文逐字：swimmers "shifted the timing of WBR and hip roll peak toward the beginning of the cycle when increasing the intensity **in front crawl**"；仰式是**維持**時序。這是錯誤 58、60、62、63、65、66、77 之後**第八次**證明引用的結論方向可能與原文相反。

**錯誤 84 — 拿速度冒充划距。** `src.gonjo-2023` 在四個點被引為「划距（SL）穩定」與「疲勞下技術穩定性」。它量的是分段速度，**划距與划頻一個都沒量**。四處全部改寫成速度語言；唯一原本就對的是「pull-out 差異反而不顯著」。`breast.tech.22` 整條從「精英優勢在划距穩定性」改成「差距在游進段與滑行段速度，pull-out 反而不是」。

**錯誤 85 — 引用自我矛盾：被引的那篇直接反對這句話。** `l-indicators:371` 寫「仰式……划距穩定」並掛 Gonjo 2021。該文 Table 1 顯示仰式划距隨強度**逐級下降**：2.59 → 2.52 → 2.29 → 2.07 m/cycle。已把「划距穩定」從指標刪除。

**錯誤 86 — 引錯泳式。** `free.L6.stability`（自由式指標）掛的是一篇**蛙式**研究。

**錯誤 87 — 「精英」灌水。** PMID 31708239 與 33436944 的受試都寫 "ten male **competitive** swimmers"，本庫多處寫成「精英」。已全數改「競技」，含 `back.tech.1` 標題與 `teaching-errors` 的一條 `cross_ref`。

**錯誤 88 — 推論冒充實測。** `back.err1` 的「高於 40° 是群體常態」是由 mean−1SD（49.73−5.73≈44）反推出來的，原文沒有這句。已刪。

**錯誤 89 — 確定性標記錯置第六例（本輪新變體）。** `back.tech.5` 的 mechanism 是兩條純幾何推導（過度旋轉的兩種代價），卻標 🟢 並掛 `src.gonjo-2020-c`——那篇**阻力與划頻一個都沒量**。前五例都是「🔵 區塊塞實測數字」，這次是反過來：**🟢 標在一段推導上，而附的來源什麼都沒測**。同型檢查應該雙向做。

**錯誤 90 — 二手引用被寫成第一手量測。** `stroke-demands` 的入水期滾轉峰值 `measurement_conditions` 把「峰值落在入水期到拉手期的交界」連同 Gonjo 2021 的方法描述一起寫成該研究的量測結果。取回 PMC 全文後解析參考文獻編號（`<ref id="…CR41">`）確認：那句在原文是**討論段引用他人**，出處是 McCabe 等人 2011（J Sports Sci 29(2):115-123, PMID 21120744）。已新登錄 McCabe 2011，並把該 `measurement_conditions` 拆成兩筆（時序歸 McCabe、強度效應歸 Gonjo）。**這個查法可複用**：`efetch db=pmc` 取 XML → 用參考文獻編號回查書目，就能分辨「這篇說 X」與「這篇引別人說 X」。

**錯誤 91 — 過度絕對。** 「仰式旋轉幅度完全不縮小」漏掉原文的但書：全身滾轉（WBRBT）幅度在**兩種泳式都**隨強度下降，不變的是肩／髖滾轉。已在三處補上但書。

**🔧 驗證器補強：`measurement_conditions[].source_id` 是第二條引用通道，過去 E015 與 W008 都看不到它。** McCabe 2011 登錄後立刻被誤報成孤兒，才暴露這件事——驗證器全程假設「引用只走 `source_ids`」。後果有兩個方向：① 只在量測條件裡被引用的來源被誤報孤兒，誘導人去刪一筆正在被用的登錄；② **掛在這裡的墓碑完全靜默**，E015 整條防線在 movement 檔上是空的。已修，並用「把一個 `source_id` 改指墓碑」實測確認 E015 會抓（1 ERROR），還原後歸零。

**三個寫進登錄的地雷。** ① **`src.gonjo-2021`（PMID 34009106）與 `src.gonjo-2023`（PMID 34380363）在同一份期刊的同一卷同一期**（Sports Biomech 22(12)）——沒有 PMID 的引用字串無法區分兩者，兩筆的 notes 都已標註。② `src.gonjo-2021` 是浮力／水動力扭矩研究（自由式比仰式大 30–40%），與 `src.gonjo-2021-body-roll`（Sci Rep）是**不同的兩篇 2021**，年份加姓氏不足以定位。③ 另有 Sanders 等人 2019/2020（PMID 31537166, Eur J Sport Sci 20(5):624-632）量到十二名熟練泳者手腕軌跡的**試次間**變異 <3 cm——它是 inter-trial 不是 inter-individual，**救不回錯誤 81 刪掉的個體差異主張**，本輪未登錄，記在此避免下次有人拿它去補洞。

**下一步建議**：複合鍵剩下三筆技術族——`src.arellano`（`teaching-errors:2896`、`:2912`，拆成 Arellano 2013 ＋ ScienceDaily 2024）、`src.pink`（`teaching-errors:536`，拆成 Pink 等人 1991 EMG ＋ 沿用既有 `src.riewald-rodeo-2015`；注意 `src.pink-1991-a`／`-b` 兩個候選 id 另在 `technical-analysis` 六處與 `movement/interventions:509` 被引，要一併對齊）、`src.hayashi`（`l-indicators:553`，拆成既有 `src.hayashi-2025` ＋ `src.strzala-2013-a/-b/-c`）。**本輪的教訓要帶進這三筆**：錯誤 81／82 都不是「引用格式不精確」，是**被引的東西根本不是那件事**，所以每筆都要先確認「這篇量了什麼、沒量什麼」再看本庫寫了什麼——先查歸屬、後查方向。另外**應該回頭做一次雙向的標記掃描**（錯誤 89）：不只找「🔵 塞數字」，也要找「🟢 掛在推導上、附的來源什麼都沒測」。**地雷照舊**：W022 剩 9 筆（全在 `l-indicators.yaml`）不可批次清空；`src.gonjo-2018` 與 `src.gonjo-2016` 都是真論文、不可因 W008 立墓碑；`tools/build_injuries.py` 不可執行；`src.race-club-b/-c/-d` 與 `src.mason-1992-a/-b` 不可憑「疑似同一來源」的 note 合併。零星未結：`teaching-errors:1172` 的 `src.swim-teach-com-a3-performance-enjoy-swimming` 三向複合鍵、`l-indicators:487` 的 `src.mason-1992-a` 行，其餘沿用下方段落清單。

---

### ✅ **水下深度這一整族來源重建：一個平台名冒充文獻（錯誤 79）、一組沒人量過的代價被寫成研究結論（錯誤 80）**

拆解 `src.lyttle`（「Lyttle 1998; Novais et al. 2012」），順帶把整個「最優水下深度」證據族一次清乾淨——這一族的三個引用點（`udk.tech.2`、`starts-turns.tech.32`、`udk.err7`）共用同一組數字，只修複合鍵那一個點會留下兩個不一致的版本。

`_sources.yaml` 825 → **827**（2 筆新登錄 verified、4 筆立墓碑）。ERROR 0，WARN 144，皆未變動。

**三篇文獻各自的位置，本來全被壓平了。** 拆完才看得出這三份研究方法完全不同、取樣深度也完全不同，本庫卻把它們的數字混在同一句裡：

| 來源 | 方法 | 取樣深度 | 能支持的 |
|---|---|---|---|
| Lyttle 等人 1998（J Swim Res 13:15-22） | 真人拖曳測力，1.6–3.1 m/s | 水面、0.2、0.4、0.6 m | 0.4 與 0.6 m 降阻 10–20%，0.2 m 降 7–14%；建議約 0.4 m |
| Vennell 等人 2006（J Biomech 39(4):664-671，PMID 16439236） | 假人拖曳 | 至 1.0 m | 波浪阻力在 1.7 m/s 佔總阻力 50–60%；壓到 5% 以下的門檻**隨速度變動**（1 m/s 需 >0.5 m、2 m/s 需 >0.7 m） |
| Novais 等人 2012（J Hum Kinet 33:55-62，PMID 23487502） | 三維 CFD 模擬 | 0–1.0 m，每 0.25 m | 阻力隨深度下降，**超過 0.75 m 後幾乎不再變化** |

**錯誤 79 — 「ScienceDirect 波浪阻力研究」不是文獻。** `src.sciencedirect-wave-drag-study` 的顯示字串只寫了內容聚合平台的名字，那上面有數十萬篇論文，這個字串無法定位任何一篇；它卻掛在一條標 🟢 的具體數值主張上。循主張回溯確認是 Vennell 等人 2006，已新登錄並立墓碑。同時修掉本庫抄它時砍掉的條件：原文的 5% 門檻是**速度相依**的（1 m/s 要 0.5 m、2 m/s 要 0.7 m），本庫寫成「≥ 0.7 m 波浪阻力 < 5%」，等於把一半的條件刪掉。

**錯誤 80 — 「過深反而增加上浮耗時、出水角度變差」沒有任何一篇量過。** 這句話在三個引用點都以 🟢 或 🔵 的姿態出現，並掛在 Novais 2012 名下（`> 0.75 m 無額外效益，反增上浮時間`）。Novais 2012 是純 CFD 阻力模擬，**沒有真人、沒有量上浮時間、沒有量出水角度、沒有量能耗**；Lyttle 與 Vennell 也都只量阻力。這是一句在物理上聽起來合理、教練也普遍相信、但在本庫引的三份來源裡完全找不到依據的話。已改寫成明說「這可以當取捨提示，不能當已證實的代價」。

**另外三項校正。** ① `0.6 m 阻力降約 20%（2.2 m/s 測量）` 的括號限定查不到出處——Lyttle 測的是 1.6/1.9/2.2/2.5/2.8/3.1 六個速度，10–20% 是跨速度的範圍不是 2.2 m/s 的單點值；② 本庫兩處把 Lyttle 的結果寫成「**波浪**阻力降低 20%」，Lyttle 用測力計量的是**總**阻力，沒有拆出波浪阻力分量，波浪佔比要引 Vennell；③ `udk.tech.2` 的 `mechanism` 標 🔵 卻塞滿實測數字（0.4 m／20%／0.75 m），是錯誤 73、74、77 同一型的標記錯置，已把數字全部下放到有來源的 evidence 行。

**合併與墓碑。** `src.novais-2012-a` 與 `-b` 的「疑似同一文獻」註記查證屬實——PubMed 以 `Novais ML[au] AND 2012[dp]` 查詢只回一筆（PMID 23487502），兩者一併立墓碑，統一改指新登錄的 `src.novais-2012-glide-depth-cfd`。`src.lyttle-1998` 由 unverified 升 verified：該刊不在 PubMed，無 PMID 也無 DOI，書目由西澳大學機構典藏、Novais 2012 全文的參考文獻條目、該刊摘要三個管道交叉確認。

**兩個寫進登錄的地雷。** ① 同一組作者另有 1999 年會議論文（Optimal depth for streamlined gliding, BMS VIII, pp.165-170）與 2000 年 J Sports Sci 論文（`src.lyttle-2000`），三篇常被混引，Novais 2012 文中就分別引了 1998 與 1999 兩篇講不同的事。② Novais 2012 有一個本庫從未提及、且與直覺相反的結果：**最低阻力出現在「水面」條件**、最高在 0.25 m。原因是該條件下模型半出水、濕表面積小，作者自己註明這種姿勢在出發轉身後「不可行」——這個數字不可被拿去論證「貼水面比較快」。

---

### ✅ **`src.benjanuvatra-2007-b` 拆解：PMCID 屬於另一篇，兩個樣本的角度被併成一個區間（錯誤 78）**

原判斷是「疑似與 `-a` 同一文獻，待合併」。取回 PMC3990873 後確認**不是合併而是拆解**：該 PMCID 對應的是 Vantorre J, Chollet D, Seifert L (2014)《Biomechanical Analysis of the Swim-Start: A Review》（J Sports Sci Med 13(2):223-231，PMID 24790473），與 Benjanuvatra 無關。原複合鍵把兩篇壓在一起，還把只屬於後者的 PMCID 掛成全鍵的識別碼，兩個引用點的 `url` 也都指向這個錯的 PMC 頁面。

**錯誤 78 — 兩個不同研究的角度被併成一個區間。** `teaching-errors` 寫「精英選手起跳角度約 **21.25–27.45°**」，看起來像一份研究的區間；實際是兩個樣本各自的均值：27.45 ± 5.99°（Benjanuvatra 等人 2007，對照非精英 39.62 ± 13.19°）與 21.25 ± 5.59°（Wilson & Marino 1983）。`technical-analysis` 同一組數字本來就分成兩行分別掛，`teaching-errors` 卻併成一行——同一份資料在兩個檔案裡呈現不一致，且併起來的版本消去了年代差（1983 vs 2007）與樣本差。已拆成兩行對齊。

**同時刪掉一句掛錯人的結論、補上綜述真正說的事。** 原文那行還附帶「入水的重心水平速度與入水距離是起跑成績的主要預測變數」，掛在該綜述名下——摘要中沒有這個說法。Vantorre 綜述實際的框架是：出發是**一連串妥協**（空中距離要長以減阻 vs 入水姿勢要正確而需要旋轉），區辨高手的因子是反應時間、蹬離期足部施力控制與方向、滑行時間、踢腿轉划手的銜接效率——**都不是角度**。已改寫成第三行 evidence，並在條目裡明說「角度越低越好」不是結論、只是精英樣本的傾向。

---

### ✅ **`src.zamparo` 拆解：作者掛錯人（錯誤 76），而且原文明寫的否定結論被反向寫成本庫的教學建議（錯誤 77）**

拆解 `src.zamparo`（顯示字串「Zamparo et al. 2009, J Biomech Eng; Rohr & Fish 2004」）。一個複合鍵裡的三個數字，實際來自**三篇不同論文**，全部查回並獨立登錄。

**錯誤 76 — 作者掛錯人。** 2009 年 J Biomech Eng 上談水下海豚踢的論文作者是 **von Loebbecke A, Mittal R, Fish F, Mark R**，不是 Zamparo。Zamparo P 2009 年的論文是《Active and passive drag: the role of trunk incline》（EJAP 106(2):195-205），主題是阻力，與 Strouhal 數無關。更麻煩的是這個鍵**同時混了兩篇 von Loebbecke 2009**：St=0.80 出自 Hum Mov Sci 28(1):99-112（PMID 18986721，22 名奧運層級選手影像分析），效率 11–29% 出自 J Biomech Eng 131(5):054504（PMID 19388788，5 人 CFD 模擬）。顯示字串的期刊名對應後者，引用的數字卻來自前者。

**錯誤 77 — 原文明寫「不相關」，本庫寫成因果並據此給訓練建議。** J Biomech Eng 那篇的摘要最後一句是 *The computed efficiency is found not to correlate with either the slender body theory or with the Strouhal number.* 本庫卻用 St 偏高解釋效率偏低，並推出 `practical_implication`「裸泳提升效率的方向是……」。連蛙鞋那篇（Nicolas 等人 2007）的作者結論也是「提高效率與降低阻力本身就會提升表現，**與這兩者如何和 St 相關無關**」。**兩篇原始文獻各自明說 St 不是可操作的槓桿，本庫把它當成了槓桿。** 已改寫：St 保留為診斷指標（偏高＝踢頻相對速度太高），但不再作為訓練目標。

**另清掉一組單位混用。** 原 `mechanism` 把「人類裸泳效率 11–29%」與「單蛙鞋可達 82%」並列。前者是 CFD 推進效率（von Loebbecke），後者是 Froude 效率 ηF=0.82（Nicolas 等人 2007，12 名國際級單蛙鞋選手）——**不是同一個量，並列比大小無意義**。同段的「monofin St ~0.34」也查回 Nicolas 2007（St 最低者同時速度最快、效率最高、阻力最低）。「魚類最優 0.25–0.35」查回 Rohr & Fish 2004，但要注意那是**預測值**：該文 248 筆鯨豚實測有 74% 落在 0.20–0.30，作者結論是實際值比預測的最適區低約 20%。三點都已寫進條目與登錄的使用邊界。

---

### ✅ **`src.pmc5260528` 拆解：一個不存在於原文的測量變數「tuck index」，散在四個檔案（錯誤 75）**

拆解 `src.pmc5260528`（一篇論文 + The Race Club + 360swim 三者壓成一鍵）。論文查回為 Wen Y, Peng Y, Zhao F, Zhen K (2016)《The effects of specific drills on the flip turns of freestyle swimmers based on a kinesiology analysis》，J Hum Kinet 52:165-173，PMID 28149404。

**錯誤 75 — 主要測量變數是編出來的。** 本庫在兩個 `technical-analysis` 條目寫「翻滾啟動時機研究**以 tuck index（腳觸牆時臀部距牆距離）為主要測量變數**」，`movement/stroke-demands` 另有五處把 tuck index 當成「素材中的量」在推論邊界。取回 PMC 全文全文檢索：**`tuck index` 零命中**。該研究的測量變數是 Kistler 系統量的分段時間、速度、膝與髖角度與施力。tuck index 是游泳生物力學裡真實存在的名詞，但不出自這份來源——這類「真名詞掛錯來源」比純捏造更難察覺，因為查證者搜到名詞存在就容易收手。五處敘述已改寫成該研究實際有的量（分段時間、速度、啟動位置），論點（空間量不能反推關節角度）本身成立故保留。

**同時，原文能支持的東西比本庫寫的多。** 兩個條目原本都標 🟠（教練觀測），但 Wen 2016 直接寫了：①訓練內容明列「加速游 10 公尺、記住頭通過距牆 5 公尺 T 線到啟動翻滾之間的划數」，結論段確認這建立了划數判距能力——本庫的「計步判距」有一手來源；②前測把「接近牆前抬頭」列為缺失，結論寫「訓練後他們不再在翻滾前抬頭，這有助於快速轉身」——「頭不抬」也有一手來源；③**全體受試者都在錯誤位置啟動翻滾**（過早或過晚），78% 翻滾時身體沒收緊。兩條 evidence 已由 🟠 升 🟢 並改寫。使用邊界寫進登錄：n=9、受試者是現代五項選手（原文自陳游泳訓練時間有限）、無對照組。

---

### ✅ **`src.andersen-2020`：PMID 掛到另一篇論文上，而真論文的結論與本庫寫的相反（錯誤 74）**

`src.andersen-2020` 登錄的 PMID 32500807 指向的是 Vila Dieguez & Barden (2022)《Body roll differences in freestyle swimming between swimmers with and without shoulder pain》——作者、年份、主題三項全不符。真正的 Andersen 2020 是 PMID **31567840**（J Strength Cond Res 34(1):20-25，13 名蘇格蘭菁英自由式選手 3D 運動學）。

**取回摘要後發現本庫的引用方向也是錯的。** 原文寫「短距離旋轉幅度明顯小於長距離（衝刺 ~37° vs 400m ~50°）」——那組數字只是**髖**旋轉（36.8° 對 49.9°）。同一份研究裡**肩旋轉沒有跟著變小**（97.7° 對 101.6°），因此軀幹扭轉範圍在衝刺時反而**更大**（78.1° 對 61.3°），三個角速度也全面更高。把髖的變化寫成全身的變化，會推出相反的教學結論：原本的 `correct_concept` 據此說「『打開肩膀』對短距離可能是干擾」，實測顯示該被檢查的是髖有沒有跟著肩一起過轉。已改寫 evidence（🟠 → 🟢）與 `correct_concept`。

另把該條 `physical_reason` 裡沒有來源的角度區間（「45–60°／35–40°」）移除——那是標 🔵 的推導段，推導不產出實測角度；具體數字統一交給下方有來源的 evidence 行承擔（與錯誤 73 同一類型的標記錯置）。

---

### ✅ **陸訓族複合鍵拆解：一個憑空的年齡下界（錯誤 71）、一個掛錯來源的成熟度區間（錯誤 72）、一組定位不到出處的介入數字（錯誤 73）**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 144 | 144 |
| `_sources.yaml` 筆數 | 813 | **820**（7 筆新登錄 verified + 4 筆立墓碑） |

拆解 `src.aap-pediatrics-2020-145-6-e20201011-nsca-you-2020`（AAP + NSCA 兩機構被壓成一個鍵）與 `src.mccullough-d`（三個不相干來源壓成一個鍵），順帶清掉 `src.mccullough-b`／`-c` 這兩筆同一篇論文的第三、第四次重複登錄。取回 NSCA 2009 立場聲明全文 PDF、Swimming Australia 陸訓教材全文 PDF、AAP 2020 摘要與家長衛教單，逐句核對 `periodization.dryland.youth` 與 `.flexibility`。

**錯誤 71 — 憑空的年齡下界**
本庫寫「多個機構建議 **5–8 歲**是引入阻力訓練的合適區間」。NSCA 2009 全文明寫的是 *no minimum age requirement*，門檻是「能接受指導、遵守指令、承受訓練壓力」，並舉「大致 7 或 8 歲」為參考；PDF 全文檢索「5 or 6」零命中。AAP 家長衛教單同樣寫 7–8 歲。再加 Swimming Australia 教材與 Europe PMC 片語檢索，**五個管道沒有任何一份給出 5 歲這個下界**。已整段刪除並在條目內留更正說明。

**錯誤 72 — 想法對，來源與數字都錯**
「同一實齡的孩子生理成熟度可差 **4–5 歲**」掛在 AAP／NSCA／Swimming Australia 這組複合鍵下。三份原文全部核對過，**沒有一份出現這個數字**。可回溯的原句是 Lindholm 等人 2024（PLoS One，開放取用）的 *somatic maturity can vary by up to 5 years within a birth year*，且該句本身是轉引 Malina 2011 的骨齡研究。已改掛實際寫出這句話的來源、區間改回原文的「最多約 5 歲」、確定性由 🟢 降 🟡（二手轉引），並在註記寫明 Lindholm 的研究對象是 69 名瑞典 12–13 歲男子冰球員，與游泳及陸訓處方無關。

**錯誤 73 — 掛在一篇不可能是出處的論文名下的介入數字**
`teaching-errors` 踝柔韌性條目寫「6 週訓練研究：柔韌性 p=0.0008、25m 踢板 p=0.40」，標 🔵，evidence 掛 `src.mccullough-c`。McCullough 2009 是 20 名女性泳者的**橫斷相關研究、沒有做任何柔軟度介入**，不可能是這組數字的出處。這組數字在文獻中定位不到，已從機制敘述中移除（機制的質性論點保留），evidence 行改寫成待查紀錄。**另注意標記本身也錯**：具體 p 值被標成 🔵（推導），推導不會產出 p 值。

**同時把可查證的部分補得更具體**：① Swimming Australia 教材原文寫負重動作設給「女生 >13 歲、**男生 >14 歲**」，本庫原本只寫「男生更晚」不給數字；該教材另有本庫完全沒收的三項處方——ASCA 分齡最低反覆次數（6–9 歲 15–18 次／9–12 歲 10–12 次／12–15 歲 8–10 次／15–18 歲 6–8 次）、**16 歲以下不做奧林匹克舉重及衍生動作**、需 4 年以上結構化課程且由合格教練直接督導。② `tools_zh` 的「自體重量 → 藥球 → 彈力帶 → 器械 → 自由重量」五段階梯被當成機構處方；NSCA 原文列的是**並列**的器材清單，只規定「簡單動作先於多關節動作」，已降為 🔵 並註明這是本庫自己的操作版本。③ McCullough 2009 的邊界補齊：n=20（10 名 NCAA 第一級校隊 + 10 名休閒泳者），r=0.509 是該研究**唯一達顯著**的變項，所有人體測量值與垂直跳功率均無顯著相關，且橫斷設計不支持「拉大蹠屈就會踢得快」。④ `src.mccullough-d` 裡的「Pink/Tibone 肩關節基線」查回為 Pink & Tibone 2000（Orthop Clin North Am 31(2):247-261），同鍵內的「通用瑜伽解剖／運動科學共識」則自始不是可定位的來源，已移除。

---

### ✅ **週期化族複合鍵拆解：抓到本專案第一組「憑空生成的統計數字」（錯誤 68）與一篇不存在的文獻（錯誤 69）**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 144 | 144 |
| `_sources.yaml` 筆數 | 801 | **813**（12 筆新登錄 verified + 5 筆立墓碑） |

拆解 5 個週期化複合鍵（`src.gonzalez-rave`／`src.seiler`／`src.hellard`／`src.mujika`／`src.pmc8607769`），12 篇構成文獻全部取回原文或摘要逐項核對。**這一輪的收穫不是拆鍵，是拆鍵逼出來的三類錯誤：**

**錯誤 68 — 憑空生成的統計數字（本專案首見，也是最嚴重的一類）**
本庫在五個引用點寫「González-Ravé 2021 系統回顧的 **162 筆 TID** 資料中：金字塔型 89 筆、極化型 65 筆、閾值型 8 筆」，並以此推出「游泳金字塔型比極化型更常見」這個載重結論。查證結果：該文摘要明寫「識別 3487 篇 → 篩到 17 篇 → 全文審查後**最終納入 9 篇**」，全文為 IJSPP 付費牆（Europe PMC、OpenAlex 皆確認無開放版本）。而 `162／89／65／8` 這組數字在 PubMed、Europe PMC 全文檢索、引用該文的論文全文、以及全網精確字串搜尋中**都找不到任何出處**。89+65+8 恰好等於 162 這種內部自洽，正是憑空生成最典型的特徵——它不是抄錯，是生出來的。已整組撤除。

**錯誤 69 — 引用了一篇不存在的文獻**
「衝刺項目選手仍約 87–90% 訓練量落在 Z1（Barbosa et al. 2019）」。以作者、年份、主題交叉檢索 PubMed 全部落空。更關鍵的是：目前唯一查得到的衝刺者 TID 實測（Papadimitriou 2026, PMID 41590965，50 自菁英 n=1）各期 Z1 為 80/60/40/50% 與 85/60/30/40%，**與 87–90% 相距甚遠**，所以這不只是來源查無，連數字方向都站不住。已撤除，改掛可核對的替代來源。

**錯誤 70 — 二手轉引標成一手實測**
「4×50／6×50／8×50 m 可誘發 12–18 mmol/L 血乳酸」掛在 PMC8607769 名下標 🟢。取回全文後確認該數字出現在**該文引言**、且明確標注引自 Kabasakalis 2014/2019/2020 與 Nikolaidis 2016。Terzi 等人自己測的是 4×50 m 與 100 m 的比較。已降為 🟡 並標明轉引。

**修掉錯誤之後，結論反而站得更穩。** 「游泳不吻合極化模型」這個判斷本身是對的，只是原本靠一組假數字撐著。取回 Hellard 2019 全文（PMC6470949，127 名法國菁英泳者、20 個賽季、289 個泳者-賽季）後找到真憑據：86–90% 的量在 ≤4 mmol，但拆開來是 40–44% 在 <2 mmol、**44–46% 就落在 2–4 mmol 這個極化派主張要壓低的閾值區**，而作者自己指出其他耐力運動在該區通常只有 2–16%。原文還給了機制解釋——游泳在 <2 mmol 的速度與划頻遠低於實際比賽，久待該區等於練不像比賽的動作。這比原本的計數更有力，因為它說得出「為什麼游泳不一樣」。

**另外修正三處被放大的敘述**：① Seiler & Kjerland 2006 的受試者本庫寫「11 名**菁英**越野滑雪青少年」，原文是 well-trained／nationally competitive junior（全國賽層級），標題裡的 elite 指的是拿來對照的文獻族群；② `macrocycles_per_year: 2–4` 掛 Hellard 2019 名下標 🟢，但該文只看賽季最佳前 **25 週**，給的是窗內型態（兩個約 14–15 週長 macrocycle／兩個 12–13 週／單一平坦），**未給年度數量**，已降為 🔵 並註明是回推；③ González-Ravé 2022 個案的週量本庫壓成單一「24–90 km」，原文是三個 macrocycle 各 25–79／24–87／25–90 km，已分段呈現。

**零誤差的一組**：`src.mujika` 族三篇（1996 模型化減量 +2.90±1.50%／+3.20±1.70% N=18；2002 雪梨 +2.18±1.50%、男 2.57／女 1.78、99 筆）逐字比對全中，是本輪唯一數字完全正確的族。順帶補上原本沒寫的一句：那 99 筆裡有 8 筆是**變慢**的。

---

### ✅ **W027 歸零：教學網站殘樁族 18 筆一次清完，18 個裡 16 個找得回真身；查出一個編造的年資（錯誤 65）與一個被換算過的推進比例（錯誤 66）**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 179 | **144** |
| W027 | 34 | **0** |
| `_sources.yaml` 筆數 | 791 | **801**（10 筆新登錄 verified + 14 筆就地升級 + 6 筆立墓碑） |

**上一輪修正的方針（先檢索找單篇，找不到才立墓碑）在這一輪被數據證實是對的：18 個殘樁裡 16 個找得回真身，只有 1 個確認查無、1 個是站台層級無單篇。** 若照原計畫一律立墓碑，會丟掉 16 個可用來源。

**同時修正了機構族前例的一個細節**：殘樁若只對應**一篇**文章，就**就地升級**（改 `title`／`authors`／`identifier`／`verification_status: verified`），不立墓碑再造新 id——id 是不透明的把手，換 id 只製造引用改動而不增加資訊。只有殘樁**拆成兩篇以上**時才立墓碑＋建新 id。這一輪 6 個墓碑裡有 5 個是後者（`src.360swim`、`src.swim-like-a-fish`、`src.myswimpro`、`src.enjoy-swimming-com`、`src.yourswimlog-b` 各拆成 2 篇），第 6 個 `src.eatsleepswimcoach` 是真的查不到。

**錯誤 65：`fly` 教學順序條目的「超過 40 年的英國游泳教學經驗」是編造的，而且那個主張本身不在來源裡。** 原引用掛 swim-teach.com，說「先教腿再教全身更容易造成膝蓋過度彎曲、臀部幾乎沒有起伏」。逐頁取回該站四篇（`butterfly-stroke-body-movement`、`butterfly-stroke-kick`、`breaststroke-timing`、`how-to-swim-breaststroke`）——**沒有任何一頁提出這個教學順序主張**，而且作者 Mark Young 在站上自述的是 **over 30 years**，不是 40 年。數字與主張都無出處，已撤下引用改標教練觀測並補 `observation_basis`（更正紀錄寫在該欄位內，沿用錯誤 62／63 的就地更正慣例）。該站另一處引用（起伏過大那句）查得到逐字出處，`src.swim-teach-com` 因此就地升級為那一篇。

**錯誤 66：`src.swim-like-a-fish-2025` 背書的三條裡有兩條講的不是原文的事。** ① `fly.tech.9` 寫「**兩踢**合計推進比例約 80%」，原文說的是 *Up to 80% of the propulsion generated in Butterfly & Breaststroke can be created from the **waist down***——那是**腰部以下（含全身波動）**的比例，被靜默換算成兩次踢腿的比例，而且 `public.summary` 也照抄了這個數字（讀者可見），已一併改寫並加 `caveat` 註明那是教練站台未附出處的估計值。② `fly.tech.6` 寫「把兩踢當同一動作做兩次是最常見的訓練錯誤」，原文說的是泳者**忽略或不重視第二踢**（有些人為了省力乾脆不踢第二下），是完全不同的錯誤類型。③ 第三條（`fly.tech.8`）方向對但措辭偏，一併改寫成原文的說法。

**另外三筆是誇大而非錯置，都以 `caveat` 或改寫處理：**
- `src.hall-sr-2020`（`free.tech.9`）原寫「The Race Club **PDM 測試確認**……；三個物理原因（形狀、速度、拳頭測試）**均支持此結論**」。取回全文：該文**沒有 PDM 測試**，只有一句教練論述 *Most of the propulsion from the pulling arm is coming from the hand, not the forearm.*；三個物理原因散見該機構其他 Aqua Notes，不在本文內。該機構另處的「約 90% 來自手掌」是自家估計值，本庫不採用。
- `src.danswim` 原寫「從膝蓋啟動是**常見初學者問題**……動作看起來會是**抖動的**」。原文是純正面指導語（*Starting the kick from your hips helps to send the wave across the entire body*），**沒有錯誤框架、也沒有「抖動」這個描述**，引用文字已改寫成原文實際說的內容。
- `src.swimming-science-livio-cocozza` 只支持一半：*The legs support the undulation created by the head movement* 對應「腿是起伏的結果而非原因」；併寫在同一句的「要等學員能流暢做出全身波浪動作後才加入腿的主動施力」是本庫自己的教學順序推論，已從引用文字拆出、在引用處以 `caveat` 標明。

**唯一查不到的：`src.eatsleepswimcoach`。** 它替同一句話背書兩次（「過度起伏造成游泳者動作緩慢、深沉且低效」），取回該站唯一一篇蝶式教學文全文，**全篇沒有這句話也沒有討論過度起伏的負面效果**，站上無其他候選。已立墓碑，兩處引用改標教練觀測補 `observation_basis`。

**網路可達性（本環境實測，接續前一輪的紀錄）**：可達 = `swimoutlet.com`、`360swim.com`、`blog.myswimpro.com`、`meltonswimming.com`、`swimcoachingblog.com`、`traindaly.com`、`danswim.com`、`enjoy-swimming.com`、`swim-teach.com`、`eatsleepswimcoach.com`、`theraceclub.com`、`usms.org`。**不可達的四種模式**：`swimlikeafish.org`／`yourswimlog.com`／`gomotionapp.com` 回 **403**（機器人阻擋）、`swimmingscience.net` 回 **503**、`swimswam.com` 轉址付費牆回 **402**、`swimsmarttoday.com` 回**空 body**。這四類全部改用檢索索引的摘錄比對，並在各自登錄的 notes 逐筆註明「未能逐字讀完全文，作者與發表日期留空」——**不假裝是全文核對**。特別記一筆：`swimmingscience.net` 那筆刻意**沒有**登錄成 `unverified` + 給 identifier，因為那正好會複製錯誤 64 的 fail-open 型態（有 identifier 就永久通過 W027）。

**過程錯誤（我自己的）**：24 個登錄的 `notes:` 欄位漏寫 YAML 收尾雙引號（Python 三引號字串以 `。"""` 結尾，Python 把那個引號吃掉了）。腳本第一次跑完回報成功，實際檔案已壞——未封閉的雙引號純量會靜默吞掉後續行數。靠 `yaml.safe_load` 抓到（ParserError @ 1094）。因為 `git status` 確認只有該檔被改、整份異動可由腳本重現，用 `git checkout --` 還原後在腳本裡加一道收尾正規化＋assert 再跑。**教訓：批次產生 YAML 純量時，收尾字元要由程式斷言，不能靠人眼。**

**順帶抓到兩個新缺陷（不在 W027 名單內）**：① `l-indicators.yaml` 的 `fly.L5.two-kick-differentiation` 有一列 `text` 內容**就是來源名**（`text: Swim Like A Fish 2025`），標 🟢 卻指向一個教練站台——已改寫成真正的主張並降為 🟠（W022 因此 13 → 12）。**同區塊另一列 `text: Mason 1992` 是同型缺陷但先不動**，因為 `src.mason-1992-a`／`-b` 帶著「疑似同一文獻」的 note、屬於明文禁止逕行合併的那類，要跟單姓氏族一起處理。② `teaching-errors.yaml:1172` 的 `src.swim-teach-com-a3-performance-enjoy-swimming` 是**三方複合鍵**（swim-teach.com＋A3 Performance＋enjoy-swimming），沒被 W027 抓到是因為該列自帶 `observation_basis`。留給複合鍵批處理。

**下一步建議**：W027 已歸零，接下來是**單姓氏族**（`src.gonjo`、`src.arellano`、`src.zamparo`、`src.pink`、`src.hellard`、`src.mujika`、`src.lyttle`、`src.hayashi`、`src.andersen-2020`、`src.benjanuvatra-2007-b`、`src.mccullough-d`、`src.gonzalez-rave`、`src.pmc5260528`、`src.pmc8607769`、`src.aap-pediatrics-2020-145-6-e20201011-nsca-you-2020`、`src.seiler`；**`src.seiler` 與 `src.hellard` 被 `schools_overview` 引用，拆時一併改指**），以及上述兩個複合鍵。這族最貴：錯誤 58、60、62、63、65、66 已經**六次**證明引用的**結論方向**可能與原文相反或被換算過，每筆都必須取回原文核對主張本身，不能只確認「這個人寫過這個主題」。**地雷照舊**：W022 剩 12 筆（全在 `l-indicators.yaml`）不可批次清空；`src.gonjo-2018` 不可在未重新定義 W008 基準前立墓碑；`tools/build_injuries.py` 不可執行；`src.race-club-b/-c/-d` 不可憑「疑似同一來源」的 note 合併。零星未結沿用下一段落清單，另加：來源 `type` 的受控詞彙表仍未登錄進 `_taxonomy.yaml`（現用值已達 `conference_abstract`／`web_guide`／`web_article`／`conference_paper`／`thesis`）。

---

### ✅ **W027 教學網站批（第一輪）：一位生物力學者的立場被本庫記成相反（錯誤 62）、一句引言掛錯作者與出版方（錯誤 63），以及一個「有連結但連結講的是別的事」的來源（錯誤 64）——最後這個同時暴露 W027 本身的設計盲點**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 202 | **194** |
| W027 | 57 | **49** |
| `_sources.yaml` 筆數 | 784 | **791**（7 筆新登錄 verified + 8 筆立墓碑） |

這批的共同特徵是：登錄本身看起來像「教學網站殘樁」（無作者、無年份、`type: other`），但**實際上背後有一篇具體、可取得的文章**。回原文之後，8 個殘樁裡有 7 個找回真身，1 個確認查不到而刪除引用。找回真身的過程逼出三個內容錯誤。

**錯誤 62：`breast.err7` 把 Rod Havriluk 的立場記成相反。** 本庫原本引他說「頭部是跟著肩胛骨移動的……頭部隨脊柱移動而非獨立仰起」。實際查 Havriluk 在 Swimming World 的 2015、2017、2020 三篇專欄，他一貫把**「蛙式換氣時不該改變頸部角度」列為技術誤區**——他要求頸部在完整活動範圍內伸展，判準是下巴維持在水面高度，並引 Jon Urbanchek 的話形容錯誤版本像「頸部和肩膀打了石膏」。本庫等於拿他當權威去背書他本人點名反對的做法。已改寫 `physical_reason`、`correct_concept`、`perception_impact` 與該 evidence 列，並在條目內留下更正紀錄。污染範圍經 grep 確認只限 `breast.err7`。

**錯誤 63：`starts-turns.err8` 的「放錨」引言掛錯人。** 原標「Coach Jozsef Nagy / SwimSwam, The Breaststroke Turn」。實際出處是 **McCauley, W. (1998)〈The Complete New Breaststroke Turn〉, U.S. Masters Swimming**（原文：目標是把腿踢進牆、絕不是把自己拉進牆，拉進去會讓髖部下沉「就像放了錨一樣」）。作者錯、出版方錯。另有一句「選手最常見的錯誤是在接近牆之前減速」掛在 `src.swimswam-b` 下，換三組關鍵字都找不到出處，**直接刪除該列**（沿用錯誤 59 的處置：留白比留一個查不到的數字誠實）。

**錯誤 64：`src.swimming-world-magazine` 是雜誌層級的殘樁，唯一的 identifier 是一篇 2011 年談自由式入水的文章，卻被 4 條主張引用、其中 3 條是蛙式。** 那篇是 Mullen, G. J. (2011)〈Science of Performance: Hand Entry〉，全篇自由式，「One size fits none!」那句確實出自它——所以 `free.err8` 的引用是合法的，已獨立登錄為 `src.mullen-2011-swimmingworld-hand-entry`。但另外三條蛙式主張（外划不需加速、外划寬度取決於肌力、insweep 結束時開始上踢）跟這個 URL 沒有任何關係。

> **這一條是驗證器層的發現，不只是資料錯誤。** W027 的判準是 `resolvable_source_ids()` = 「非 retracted 且有 identifier」——它只問「這個 id 指不指得到一份文件」，**不問「那份文件講的是不是這件事」**。所以一個掛著真實但主題無關 URL 的殘樁，可以永久地通過 W027。這是 fail-open，不是誤判：驗證器沒寫錯，是它的語意邊界就到這裡。目前無自動化解法（要判斷主題相符需要讀原文），**處置是把它記錄成已知盲點，並在清理殘樁族時一律回原文核對主題，不以「有 identifier」為通過條件**。

**七筆新登錄（皆 verified，含逐字引文與使用邊界）**：`src.havriluk-2020-breaststroke-head-timing-delay`、`src.havriluk-2017-breathing-misconceptions-revisited`、`src.mccauley-1993-usms-modern-breaststroke`、`src.mccauley-1998-usms-complete-new-breaststroke-turn`、`src.marr-2018-tritonwear-push-off-strength`、`src.mullen-2011-swimmingworld-hand-entry`、`src.swimswam-golden-method-butterfly`。

**順帶修掉的兩個引用衛生問題**：① `breast.err6` 原本寫「外划最重要的目標是在保持手肘伸直的前提下，讓手掌盡量移離肩胛骨」，回 McCauley 1993 原文查無此句，刪除（原文只說寬度取決於個人力量）；② `breast.err11` 有一列標 🔵 的推導卻掛著 `source` + `source_ids`——🔵 依證據契約不需要來源，掛了反而讓讀者以為那是文獻結論，兩個鍵都拿掉。

**網路可達性補記**：`swimswam.com` 在本環境**不可直接取得**——302 轉址到 `tollbit.swimswam.com` 後回 HTTP 402（付費牆）。`src.swimswam-golden-method-butterfly` 的內容只能由檢索索引的段落取得，已在引用處註明「未逐字覆核全文」。`usms.org`、`blog.tritonwear.com`、`swimmingworldmagazine.com` 三者可達。

**一個被推翻的猜測**：`src.swimswam-a` 與 `src.swimswam-b` 的 note 原本寫「疑似與 -b 同源，待合併」。實際查證後兩者**不同源**——`-a` 是〈My Golden Method for Teaching/Improving Butterfly〉，`-b` 查無出處。這個案例值得記著：殘樁族裡 `src.race-club-b/-c/-d` 也帶著「疑似同一來源，待合併」的 note，**不可據此直接合併**。

**下一步建議**：W027 剩 **49 筆**，主體仍是教學網站殘樁族（約 25 個 id）。**這批的處置方針要按本輪的結果修正**：原本計畫是「一律立墓碑 + 給引用區塊寫 `observation_basis`」，但本輪 8 個殘樁裡 7 個其實找得回真身，直接立墓碑會把可用的來源當垃圾丟掉。**改成：先花一次檢索確認「這個站是否有對應的單篇文章」，找得到就升 verified 並回填逐字引文與使用邊界，找不到才立墓碑轉 `observation_basis`。** 有 URL 的站優先（`src.360swim` 3 筆、`src.train-daly` 3 筆、`src.swim-like-a-fish-2025` 3 筆、`src.swimoutlet` 2 筆、`src.myswimpro` 2 筆、`src.race-club-ch-18`／`-ch-23-7`／`-ch-13-14`／`-ch-23` 這組 Race Club 章節編號看起來直接對應影片單集）；`src.elite-video-consensus`（2 筆）與 `src.swim-smart` 這類本來就不是文章的，直接走 `observation_basis`。**每一筆回原文時一併核對主題是否相符**——錯誤 64 證明「有 identifier」不等於「講的是這件事」，而 W027 抓不到這種。

W027 在 `teaching-errors.yaml` 以外的殘留：`free.tech.9`、`free.tech.15`、`fly.tech.6`、`fly.tech.8`、`fly.tech.9`、`starts-turns.tech.19`（`technical-analysis.yaml`），`free.L5.coupling-timing`、`free.L5.lift-phase-duration`、`back.L4.head-stillness`、`fly.L5.glide-elimination`（`l-indicators.yaml`）。

殘樁族清完之後才輪到**單姓氏族**（`src.gonjo`、`src.arellano`、`src.zamparo`、`src.pink`、`src.hellard`、`src.mujika`、`src.lyttle`、`src.hayashi`、`src.andersen-2020`、`src.benjanuvatra-2007-b`、`src.mccullough-d`、`src.gonzalez-rave`、`src.pmc5260528`、`src.pmc8607769`、`src.aap-pediatrics-2020-145-6-e20201011-nsca-you-2020`、`src.seiler`；**`src.seiler` 與 `src.hellard` 被 `schools_overview` 引用，拆時一併改指**）。這族最貴，且錯誤 58、60、62、63 已經四次證明**引用方向可能與原文相反**，每筆都必須取回原文核對結論方向，不能只確認「這個人寫過這個主題」。

零星未結沿用：`_taxonomy.yaml` 仍缺來源 `type` 的受控詞彙表（已新增 `conference_abstract`／`web_guide`／`web_article`／`conference_paper`／`thesis` 五個值）、`src.adductor-loading-return-to-sport-practice-co` 未立墓碑、`src.liee-methods-bompa-ch11-table-11-1-swim-magl-2012`（`zones.yaml:218`）、`FrEC1` 的 W002（需《Total Immersion》原書頁碼）、Chatard 等（1990）未登錄。

---

### ✅ **W027 真文獻批：兩個 84% 的引用都掛錯人（錯誤 60）、一個書目細節是編造的（錯誤 61），另外抓到一個讓 9 筆真來源被誤判成「查不到」的 schema 漂移**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 208 | **202** |
| W027 | 63 | **57** |
| `_sources.yaml` 筆數 | 782 | **784**（2 筆新登錄 + 4 筆立墓碑 + 2 筆從 unverified 升 verified） |

W027 的 63 筆分成兩批：**能追到真文件的**（本批）與**教學網站殘樁**（下批）。本批 6 筆全部處理完，過程逼出兩個內容錯誤和一個驗證器層的資料問題。

**schema 漂移：9 筆帶真 PMID／DOI 的登錄，因為鍵名寫成複數而被當成「查不到」。** `resolvable_source_ids()` 只認單數的 `identifier`，但 `_sources.yaml` 裡有 9 筆寫成 `identifiers:`（Coyle 1984、Mujika & Padilla 2000 Part I/II、Izquierdo 2007、Mujika & Padilla 2003、Bosquet 2007、Aiello 2025、Kitamura 2020、Nicol 2022），對 422 筆單數而言是少數派。這 9 筆本身完全合格，卻在 W027 的計數裡當了假陽性。**修法是把資料改成單數，不是在驗證器加相容層**——多認一個鍵名等於把漂移合法化，下次還會漂。

**錯誤 60：「水下佔起跳時間 84%」被引了兩次，兩次都掛給 Cossor & Mason 2001，但那不是這篇的數字。** `starts-turns.tech.1` 與 `starts-turns.tech.39` 都寫這句。ISBS 的會議論文原文取不到（`ojs.ub.uni-konstanz.de` 從本機連不上），改從 **Tor（2015）維多利亞大學博論**（232 頁，全文已取回）追，第 73 頁逐字是：「The percentage time contribution of each sub-phase is approximately 11%, 5% and 84% respectively (**Slawson, Conway, Cosser, Chakravorti, & West, 2013**)」——**注意 `Cosser`，那是 Cossor 的誤拼**（Jodi Cossor 正是 Slawson 那篇的共同作者），本庫的誤植極可能就是從這個拼錯衍生的。真正的出處是 **Slawson 等（2013），J Sports Sci 31(5):468-478，PMID 23131017**，已新登錄；Tor 博論也一併登錄，因為 11/5/84 這組數字**不在 Slawson 的摘要裡**，本庫是循 Tor 的歸屬取得、未能開啟 Slawson 全文逐字確認，屬**二手歸屬**——這件事寫進兩筆登錄的 notes 與引用列的使用邊界，不假裝是一手。Cossor & Mason 真正支持的是另外兩件事（出發佔全程 0.8%–26.1%；水下距離與水下時間是最顯著的決定變數，水下距離與 15 公尺時間負相關），已改寫成引用列的正文。同時 `starts-turns.tech.1` 原本還有一句「不同起跳方式在精英層級結果不顯著」——**在任何可取得的原文裡都查不到，已撤除**，並在該列明寫「不要再據以宣稱精英層級無差異」，因為這句話正在替 tech.1 的 practical_implication 背書。

**錯誤 61：`src.ward-2018` 的顯示字串宣稱「亦見 Journal of Swimming Research Vol. 26」，那一期不存在。** 取回 Ward（2018）夏威夷大學碩士論文全文，該論文引用到的 JSR 只有 13(1)、13(4)、21(1) 三筆，沒有 Vol. 26。已從登錄與 `breast.tech.8` 的讀者可見字串撤除。

**Ward 那筆順帶把一條「只有結論方向、沒有數字」的引用補成可查核的，也翻出一個本庫自己講反的原則。** 原文數據（n=9 NCAA 第一級，單一受試者設計）：%VDO 傳統 91.2±4.9／晚踢 86.8±5.0／延遲晚踢 82.5±5.2；%VR 91.1±11.8／96.3±11.6／97.3±10.2；手產生與腿產生的髖部峰值速度**三組間都不顯著**。三條使用邊界都寫進引用列：① 量的是**週期內髖部速度起伏，不是游速也不是成績**，摘要的 “may be achieved” 是推論；② n=9、單次施測、受試者是被口頭提示改時機、不是慣用晚踢者；③ **越晚越好的趨勢到 DU2 仍在持續**，所以「多晚才是最好」沒有已知答案。第三點直接打到 `breast.tech.8` 原本寫的「兩個推進峰值盡量接近但不重疊」——DU2 是把踢腿推到划臂回復早期、兩個峰值**分得更開**，卻拿到最好的 %VDO。另一邊 Nicol 2022 的系統性回顧報告的是**推進重疊型**協調與較低的週期內速度變異相關、且距離越短越常見。兩邊量的不是同一件事（髖部速度起伏 vs IVV），時間間隔的定義也不同（Nicol 表 10 的 T1b 是「腿內划結束 → 手開始推進」，與本庫講的「insweep 啟動時才踢腿」不是同一個間隔）。**處置是把爭議寫出來、把原則降級成方向**，不挑一邊寫成定論。這也是刻意避開錯誤 58 的同型陷阱——差一點就把 Nicol 拿去替一個它其實不支持的間隔定義背書。

**其餘 3 筆是純結構問題。** `src.ward-2018-b`（重複殘樁）、`src.ward-2018-c`（把 Ward 2018 與「Peaty 技術」黏成一個 id 的複合鍵）、`src.how-to-use-backstroke-flags-in-swimming-u-s`（與已 verified 的 `src.usms-bay-2024-backstroke-flags` 是同一篇）都立墓碑；重複登錄的害處是**在反向索引裡看起來像兩份獨立支撐**。`src.coach-andrew-sheaff-2022`（只有教練姓名＋年份）也立墓碑，它掛的那一列（`fly.tech.5`）只是把區塊 mechanism 重述一次、而 mechanism 已自帶完整 observation_basis，整列刪除——同 `starts-turns.tech.31` 的前例。`l-indicators.yaml` 的 `breast.L4.undulation` 那列 Ward 殘樁，`text` 內容就是「Ward 2018 研究」（是引用字串不是主張），區塊另有可解析的 Colman 1998，直接刪；`breast.L5.late-kick` 那列是該區塊**唯一**的證據列，改寫成帶完整數字的 🟢 列。

**下一步建議**：接著清 **W027 剩下的 57 筆**，主體是**教學網站殘樁族**（約 30 個 id）——全部 `unverified`／`type: other`，notes 都是同一句樣板「顯示字串未給出單一明確年份……S3c 須回原文脈絡重建」。處置照機構族前例：**立墓碑 + 替引用它的 🟠 區塊寫自己的 `observation_basis`**，因為這批的實質內容本來就是教學觀察，不是文獻。清單：`src.360swim`(3)、`src.train-daly`(3)、`src.swim-like-a-fish-2025`(3)、`src.swimoutlet`(2)、`src.swim-like-a-fish`(2)、`src.race-club-ch-18`(2)、`src.swimswam-a`(2)、`src.myswimpro`(2)、`src.swim-teach-com`(2)、`src.eatsleepswimcoach`(2)、`src.swimcoachingblog-com`(2)、`src.enjoy-swimming-com`(2)、`src.yourswimlog-b`(2)、`src.race-club-ch-23-7`(2)、`src.elite-video-consensus`(2)，其餘各 1 筆。**其中 4 個值得先各花一次檢索再決定**，因為單篇文章很可能真的存在：`src.usms-wayne-mccauley`、`src.coach-jozsef-nagy-swimswam-the-breaststroke`、`src.building-the-perfect-turn-push-off-strength`，以及兩筆 Rod Havriluk 的 Swimming World 專欄。另注意 `src.race-club-b/-c/-d`、`src.swimswam-a/-b`、`src.yourswimlog-b` 的 notes 自陳「疑似與……為同一來源，待查證後合併」，是合併候選，別各自立墓碑製造更多殘樁。單姓氏族（`src.gonjo`、`src.arellano`、`src.zamparo`、`src.pink`、`src.hellard`、`src.mujika`、`src.lyttle`、`src.hayashi`、`src.andersen-2020`、`src.benjanuvatra-2007-b`、`src.mccullough-d`、`src.gonzalez-rave`、`src.pmc5260528`、`src.pmc8607769`、`src.aap-pediatrics-2020-145-6-e20201011-nsca-you-2020`、`src.seiler`；**`src.seiler` 與 `src.hellard` 被 `schools_overview` 引用，拆時一併改指**）維持原判斷：每筆都要取回原文核對**結論方向**，錯誤 58 與錯誤 60 都證明了「這個人確實寫過這個主題」不等於「他說的是本庫寫的那件事」。另有一筆該做的整理：`_taxonomy.yaml` 至今沒有來源 `type` 的受控詞彙表，這幾輪已經新增了 `conference_abstract`／`web_guide`／`web_article`／`conference_paper`／`thesis`，再不登錄就會開始各寫各的。零星未結沿用上一段落清單（`src.adductor-loading-return-to-sport-practice-co` 未立墓碑、`src.liee-methods-...`、`FrEC1` 的 W002、Chatard 等 1990 未登錄）。

### ✅ **機構／網站族 18 筆：查出一條「引用的研究其實反駁自己」（錯誤 58）與一個編造的數字（錯誤 59），並新增 W027 堵住 W011 的最大逃生口**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 142 | **208**（W027 新增 63 筆，W002 1 → 4） |
| `_sources.yaml` 筆數 | 778 | **782**（18 筆立墓碑 + 4 筆新登錄） |
| 檢查條數 | E001–E017 / W001–W026 | **＋W027** |

**這族原本以為是機械工作**（照既有前例：文章層級 `verified`、機構層級 `retracted`），實際讀完 19 處引用脈絡後長出三件事。

**W027：W011 的逃生口比想像中大得多。** `has_source_info()` 一路以來只問「有沒有字串」，E014／W023／E017 各堵掉一種形式（「教練觀測」、自己的草稿路徑、本專案的名字）。但最大的一種沒堵：**🟠 區塊掛一個「解析得到 id、id 卻指不到任何文件」的來源**，就能合法跳過「交代誰觀察、什麼族群、外推到哪裡」。量過了——動手前 184 個 🟠 區塊裡 **126 個（68%）是靠這個逃生口過關的**。新增的 `resolvable_source_ids()` 把「可解析」定義成「非 retracted 且帶 identifier」，不滿足就落 W027。**沒有直接把 W011 改嚴**，因為 W011 的 0 是真的賺來的（每個完全沒來源的 🟠 都確實寫了 observation_basis），而且兩者的修法不同：W011 要補交代，W027 要去查證來源到底是什麼。本批修掉 6 筆，**剩 63 筆是新的積欠清單**。

**錯誤 58：`udk.tech.22` 與 `udk.err11` 拿來當證據的那份研究，結論明文反駁它們自己。** 兩條互為 cross_ref 的內容都主張「仰式 UDK 效率高於俯式」，都引「WKU Digital Commons Kinematic Comparison」（而且同一個殘樁被登錄成 `src.swimswam-koga-wku-kinematic` 與 `src.swimswam-wku-kinematic` 兩筆，在反向索引裡看起來像兩份獨立支撐）。查到真身是 **Scharborough 等（2017），International Journal of Exercise Science 會議摘要 2(9):81**，原文已取回：n=6，俯臥與仰臥全力海豚腳的**水平速度（p=0.774）與踢頻（p=0.730）都沒有差異**，關節活動度也不受體位影響（p=0.36），結論逐字是「Despite some recent suggestions that a supine dolphin kick may be more effective than a prone dolphin kick, no kinematic difference were observed in this sample of swimmers.」而本庫寫的是「俯臥峰值超 2 m/s、波動達 0.5 m/s；仰臥曲線明顯更平緩」——**這兩個數字原文裡沒有**。處置：兩條都重寫，標題從「仰式 UDK 效率高於俯式的物理原因」改成「推導講得通，但唯一直接對照的研究沒測到差異」；浮力幾何那段保留為 🔵（它成立的只有「兩個體位的幾何關係不同」），效率結論撤回；並在新列註明 n=6 的會議摘要**沒測到差異也不等於證明相等**，它能推翻的只有「已有證據支持仰式較優」。下游污染一併清掉：`udk.tech.23` 的逐式水下距離策略原本寫「仰式可能較長（UDK 效率機制較優）」，`udk.tech.30`（體位翻轉的命名）的 cross_ref 也複述了「仰式效率高於俯式」，兩處都已改寫；`udk.tech.30` 原本自陳「本專案的游泳文獻集在此主題沒有可用篇目」，現在有了，已改成「已取得一份 n=6 直接對照，但它只報告活動度總量、沒報告角度軌跡與相位時間分配，所以問題仍然開著」並把新來源加進 source_ids。`stroke-demands.yaml` 只在 `derived_from_ids` 列了 `udk.tech.22`（純 ID 參照、沒有複述結論），不需要改。

**錯誤 59：`udk.tech.4` 的「核心力量提升使踝關節力量增加 25%」在所引文章裡查無此數字。** 取回 phantomlattice.com 全文（21,745 字元）逐字比對，`25%` 一次都沒出現，踝的段落全是質性描述；該站導覽分類是「生活／教育科技／科技汽車」，是綜合型內容農場。整列刪除，並在 mechanism 裡明寫「核心訓練對水下海豚腳推進的量化效果，本庫目前找不到可引的來源」——**留白比留一個查不到的數字誠實**。

**三筆殘樁重建成功、兩筆改掛既有登錄。** 新登錄 `src.usms-flip-turns-complete-guide`、`src.bay-2017-usms-flip-turn-fundamentals`（Scott Bay，2017-08-14，原文明寫「轉體要在蹬牆之後」）、`src.wolf-2012-usms-backstroke-pointers`（Lisa Wolf，2012-12-21，踢腿段逐字對上）、`src.scharborough-2017-dolphin-kick-prone-supine`。另外 `src.train-daly-*` 的旗標規格改掛既有的 `src.usms-bay-2024-backstroke-flags`、UDK1 改掛 `src.usms-sheaff-2022-how-to-do-underwater-kicks`。

**Wolf 那筆順帶抓出一個層級錯標**：`back.err`（腿要打直）的兩處引用標 🟡「舊文獻」，但真身是一篇 2012 年教練撰寫的教學文章，不是研究——已改 🟠 並補 observation_basis，同時標明**原文只寫「髖驅動＋膝微屈」，沒有描述上踢末端的鞭打**，鞭打是本專案自己接的力學讀法。同理 `free.err25` 的 physical_reason 標 🟢 掛「Race Club PDM；通用菁英研究」，但那整段是幾何與流體阻力推導 → 改 🔵、拿掉來源；它的 evidence 列宣稱「深拉水的上臂阻力代價已在多項菁英研究中量化」，本庫沒有任何這樣的研究 → 整列刪除。

**W002 從 1 升到 4 是刻意的。** `UDK2`／`UDK5`／`starts-turns.err5` 的來源確實指不到文件，改成散文署名 + 無 `source_ids`，讓它落進 W002 被追蹤——**比掛一個假 id 讓它看起來合格好**。

**下一步建議**：先清 **W027 的 63 筆**，那是這次量出來的最大單一積欠，而且它與複合鍵剩下的 **16 筆**高度重疊（同一批「只有站名／只有姓氏」的登錄同時是兩張清單的成員），一起做比分開做省事。複合鍵剩下的主體是**單姓氏族**：`src.gonjo`、`src.arellano`、`src.zamparo`、`src.pink`、`src.hellard`、`src.mujika`、`src.lyttle`、`src.hayashi`、`src.andersen-2020`、`src.ward-2018`、`src.ward-2018-c`、`src.benjanuvatra-2007-b`、`src.mccullough-d`、`src.gonzalez-rave`、`src.pmc5260528`、`src.pmc8607769`、`src.aap-pediatrics-2020-145-6-e20201011-nsca-you-2020`、`src.seiler`（**`src.seiler` 與 `src.hellard` 已被 `schools_overview` 引用，拆時一併改指**）。這族比機構族貴：姓氏＋主題要靠引用脈絡去反查論文，且很可能出現與錯誤 58 同型的問題——**引用方向與原文相反**，所以每一筆都要取回原文核對結論，不能只確認「這個人確實寫過這個主題」。零星未結：`src.adductor-loading-return-to-sport-practice-co`（display 已標【佔位字串】但沒立墓碑）、`src.liee-methods-bompa-ch11-table-11-1-swim-magl-2012`（`zones.yaml:218`）、`FrEC1` 的 W002（要讀《Total Immersion》原書核對頁碼）、Chatard 等（1990）仍未登錄。

### ✅ **Rushall 族：一個殘樁、一個複合鍵，回原文核對後查出兩個錯誤（錯誤 56–57）**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 142 | 142 |
| `_sources.yaml` 筆數 | 773 | **778**（2 筆立墓碑 + 5 筆新登錄） |

**兩筆一起做，因為它們指向同一個人。** `src.brent-rushall-sdsu` 的 display 只有「Brent Rushall, SDSU」——人名加機構，指不到任何一份文件，是「看起來有來源」的最低成本偽裝。`src.specificity-of-practice-usrpt` 則是把兩個東西黏成一串。

**錯誤 56：`src.specificity-of-practice-usrpt` 黏的不是「兩個概念」，是兩個不同領域的同名概念。** 動作學習有一個「specificity of practice」（Proteau 一系，講的是**練習當下的感覺條件**會被綁進技能裡），訓練學有一個「Principle of Specificity」（講**刺激特異性**）。`free.err23` 的證據列寫「特異性原則：慢速習得的神經動作模式不能自動遷移至比賽速度」，語感像前者、內容是後者。回 Rushall 的 Swimming Science Bulletin 49 原文核對（PDF 已下載逐句讀）確認 USRPT 援引的是後者，而且他自己標明的依據是「stroke technique is specific to the velocity of swimming (Chatard et al., 1990; Craig & Pendergast, 1979)」——**游速與技術的關係，跟 Proteau 那一系毫無關係**。

**同一列還有第二層外推。** Craig 與 Pendergast（1979，PMID 522640，摘要已核）量的是**運動學**：划頻、每划距離與速度的關係（四式都是提速＝提划頻＋降每划距離，蝶式的加速幾乎全來自划頻，蛙式每划距離掉最多）。它撐得起「慢游練的參數不等於快游的參數」，撐不起「神經動作模式無法遷移」——後者沒有任何量測。已把該列拆成兩列：一列 🟡 Craig & Pendergast 講運動學並自己標出外推邊界，一列 🟢 講 Rushall 的主張。

**主動補登一筆反證。** 原複合鍵只掛倡議者本人的說法，沒有任何獨立檢驗——這種單邊引用比缺來源更難察覺。已登錄 Nugent 等（2019，PMID 31632163）的系統性回顧：檢索 1347 篇、全文評估 15 篇後**15 篇全部排除，因為介入措施並不是 USRPT**，結論是 USRPT 目前並未建立在同行評審文獻上；同一份回顧也指出 USRPT 反對分解式 drill 這一點缺乏證據。**本庫是 drill 密集的系統**，引用 USRPT 支撐「速度不是訓練分界線」時，不能只取對自己有利的一半，新寫的那一列把這件事寫進正文。

**殘樁重建成功。** 回到 `teaching-errors.yaml` 兩處引用的上下文，用英文原句去找，查到真出處是 **Rushall（1996）. Breathing Actions in Butterfly Swimming, Carlile Coaches' Forum 2(6)**，原文已下載，兩句逐字對上（"Since an adult head weighs at least 7 kg…"／"Breathing below the water line results in very little head movement…"）。**兩處引用的 certainty 從 🟠 升成 🟡**——原本標教練觀測，其實有文件；但它是 Rushall 自編自行發行的教練通訊、非同行評審，所以寫「Rushall 主張」不寫「研究顯示」。同一篇還有一個時代陷阱：文中說側向換氣「未完全符合蝶式規則」而裁判容忍，那是 **1996 年**對對稱性規則的詮釋，已在正文標明不可當現行規則讀。

**錯誤 57：`fly.err12` 的「成人頭部至少 7 公斤」是 Rushall 沒有出處的斷言，而且偏高，卻被本庫寫成 🔵 推導。** 🔵 代表物理／解剖推導、不需要來源，但頭部質量是量測值不是推導值——這個標記本身就用錯了。查 Winter 的人體測量表（Table 4.1 原文節錄已下載，逐行核對）：**頭頸段合計 = 體重的 0.081**，70 公斤成人約 5.7 公斤。要到 7 公斤得體重 86 公斤以上，而且那還是頭**頸**合計、單獨頭部更輕。處置：🔵 那列拿掉數字只留機制（機制本身沒問題——抬頭的反作用力確實得由手臂下壓或踢腿抵消），數字改由新登錄的 Winter（2009）以 🟡 承擔，並在 Rushall 那列明寫「機制成立、數字不要照抄」。**這條的通則是：一個數字被反覆轉引久了會長出 🔵 的外觀，但推導不出來的東西就不是推導。**

**新登錄 5 筆**：`src.rushall-1996-butterfly-breathing-actions`、`src.rushall-2016-usrpt-defined-bulletin-49`、`src.craig-pendergast-1979-stroke-rate-distance-velocity`、`src.nugent-2019-usrpt-systematic-review`、`src.winter-2009-biomechanics-anthropometric-table`（ISBN 978-0-470-39818-0，DOI 10.1002/9780470549148）。前四筆全部下載原文或核對 PubMed 摘要後才登。

**下一步建議**：複合鍵剩 **34 筆**。下一批是體量最大的**機構／網站族** 17 筆：`src.usms-*`／`src.u-s-masters-swimming-*`／`src.race-club-*`／`src.yourswimlog-*`／`src.swimswam-*`／`src.360swim-*`／`src.competitor-swim-*`／`src.getphysical-*`／`src.myswimpro-*`／`src.train-daly-*`。這族的難點不是查不到，是**要判斷網站頁面算不算來源**——專案自己已有前例可循，**照走即可、不必重新決策**：文章層級的登錄是 `verified`（`src.the-race-club-freestyle-hand-entry`、`src.usms-bay-2024-backstroke-flags` 都指到單篇文章＋URL），**機構層級的一律 `retracted`**（`src.the-race-club`、`src.usms`、`src.u-s-masters-swimming` 已立墓碑）。接著是最貴的單姓氏族（`src.gonjo`、`src.arellano`、`src.zamparo`、`src.seiler`、`src.hellard`、`src.mujika`、`src.pink`、`src.lyttle`、`src.hayashi`、`src.andersen-2020`、`src.ward-2018`、`src.benjanuvatra-2007-b`、`src.pmc5260528`、`src.pmc8607769` 等；**`src.seiler` 與 `src.hellard` 已被 `schools_overview` 引用，拆時一併改指**）。另有三筆非複合但同樣要處理：`src.adductor-loading-return-to-sport-practice-co`（display 已標【佔位字串，非真實文獻】但還沒立墓碑）、`src.liee-methods-bompa-ch11-table-11-1-swim-magl-2012`（`zones.yaml:218`）、`FrEC1` 的 W002（要讀《Total Immersion》原書核對「閉眼超人趕上」是否在書中，才登得了書＋頁碼）。**還欠一筆**：Chatard 等（1990）是 Rushall 指的另一個游速—技術特異性依據，本次未解析、未登錄。

### ✅ **自述族：註冊表裡有 11 筆「來源」的內容是本專案自己的名字（E017，新增檢查）**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 141 | 142（W002 0 → 1，見下） |
| `_sources.yaml` 筆數 | 771 | **773**（11 筆立墓碑 + 2 筆新登錄） |
| 檢查條數 | E001–E016 | **E001–E017** |

**問題**：`_sources.yaml` 裡有一族登錄，display 扣掉括號補語後只剩「Vortex 整理」「作者綜合」或「通用游泳教學法」——`src.vortex-a`、`src.vortex-b`、`src.vortex-pressure-mapping`、`src.vortex-proprioception-spatial-axis`、`src.vortex-proprioception-wave-undulation`、`src.vortex-pulldown-proprioception`、`src.vortex-vertical-kick-proprioception`、`src.switch-drill-warmup-variant`，共 8 筆純自述，加上 3 筆混合型（見下）。它們指不到任何外部作品，卻散在 14 處引用裡當機器鍵用。

**這是第三種自證，前兩種已經有檢查了**：E014 抓「教練觀測」（四個字的觀察行為登錄成來源），W023 抓 `Research/心理/03_….md#凍結反應`（自己的草稿路徑登錄成來源）。這一族是同一種病的第三種寫法——**自己的名字**。三者共用同一個 fail-open 機制：`has_source_info()` 只問「有沒有字串」，所以一句「Vortex 整理」就能讓 W002 判成「已有顯示層、只差遷移機器鍵」，並把 W011（🟠 必須交代 `observation_basis`）的逃生口打開。

**處置不是去找一篇文獻來補。** 這些內容本來就是本專案自己整理的，說「Vortex 整理」是誠實的；錯的是把這句誠實話**登錄成來源**。所以：11 筆立墓碑、14 處引用拿掉 `source_ids`、讀者看得到的 `source` 顯示字串原樣保留（讀者看到「Vortex 整理（pressure mapping 系列）」是有意義的資訊，看到一個點不進去的 `src.*` 不是）。

**驗證器同步收三個口**（`tools/validate.py`）：新增 `is_self_attribution()` + **E017**（登錄即 ERROR）；`has_source_info()` 不再把自述算成來源資訊（W009／W011 的逃生口關上，來源繼承也不再讓帶自述的祖先替整棵子樹擋掉 W009）；W002 跳過自述（沒有機器鍵可以遷移過去，掛 W002 等於永遠修不掉的待辦）。清空後才升 ERROR，所以沒有存量赤字。

**三筆混合型另外判**：
- `src.vortex-l0-l6` 同時是複合鍵。拆的時候發現 `periodization.structure.perception_periodization_bridge` 的散文裡**早就把兩篇真文獻的完整 DOI 寫出來了**，只是從沒登錄，機器索引完全看不到——已補登 **Branscheidt 等 2019**（eLife 8:e40578，PMID 30832766，疲勞損害的是動作技能的「學習」本身、影響延續到隔天）與 **Otte、Millar 與 Klatt 2019**（Front. Sports Act. Living 1:61，PMID 33344984，PoST 技能週期化框架），Crossref 與 PubMed 雙向核對，引用處改指這兩筆。真正 🔴 的「水感知（L0–L6）專屬層」本來就是假設，不需要來源。
- `src.vortex-paralympic-visually-impaired-tapper-s`：括號裡的 paralympic tapper system 是**類比**（原文寫「類似」），本專案沒讀過任何描述該制度的文件，不登。
- `src.total-immersion-terry-laughlin-vortex`：指的是一個**訓練傳統**加自述，不是書裡某條 drill。Terry Laughlin 的《Total Immersion》是真書（1996；2004 修訂版 ISBN 0-7432-5343-4），但本專案未取得原書、未核對書中是否有「閉眼超人趕上」；直接登上去等於宣稱一件沒查過的事（同 SW 6.4 錯誤的形態）。**因此 W002 從 0 變 1**——`FrEC1` 的 display 指名了一部真作品卻沒有機器鍵，這筆 W002 是正確的、要留著，它就是「該去讀原書核頁碼」的待辦。

**`src.vortex-a` 那一處是 🟠**（`free.err6` 入水點的「現代共識」列），拿掉 `source_ids` 後改寫 `observation_basis`：交代誰觀察、哪些族群、並明說「約肩寬、距頭部 30–45 公分」是教學上拿來對齊的操作範圍、不是量測結果（沒有研究測過這個距離），外推邊界排除競技衝刺配速。

（本段的「下一步建議」已由上方 Rushall 族段落接手，不重複。）

### ✅ **競賽規則族：`src.fina-sw64-usas-usms` 拆解時下載規則原文核對，查出引用的條號說的是反話（錯誤 55）**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 141 | 141 |
| `_sources.yaml` 筆數 | 769 | **771**（1 筆立墓碑 + 2 筆新登錄） |

**錯誤 55：`starts-turns.tech.29`（背→蛙轉身規則）掛在「FINA Swimming Technical Rules SW 6.4」名下，但 SW 6.4 講的是仰式→仰式的轉身，而且最後一句要求的正好相反。** 官方規則書 PDF 已下載逐條讀過（World Aquatics Swimming Technical Rules 2023–2025），SW 6.4 原文結尾是「The swimmer must have returned to the position on the back upon leaving the wall」——**離牆時必須回到仰臥**。內容拿它來支撐「離牆時已轉至俯臥」。2026-03-13 版官方 Reference Card 條號一致（6.4 那格印的是「Not on the back upon leaving the wall after the turn」），不是舊版問題。

**真正的出處是 USA Swimming 101.6.3.B(2)**：「觸牆時必須在仰臥；完成合法觸牆後可用任何方式轉身，但離牆時肩部須位於或超過垂直面轉向俯臥，且第一次划手前須成蛙式姿勢。」**World Aquatics 的規則書根本沒有等價明文**——它是 SW 9.4（各段依該式完成規則）接 SW 6.5（仰式須以仰臥觸牆）推出來的，只規範觸牆、不規範離牆。「兩個獨立時間點」這個說法本身是 USA Swimming 體系的規定，不是國際規則。內容與 `stroke-demands.yaml` 的 `measurement_conditions` 都已改指，並在兩處明寫這個體系差異。

**≥90° 這個數字活下來，但理由換了。** 原本寫「規則文字寫作『肩部旋轉』」——World Aquatics 沒有這句。USA Swimming 寫的是「shoulders at or past the vertical」，等同從仰臥往俯臥滾 ≥90°，所以數字站得住，改的是它憑什麼成立。順帶注意 SW 6.2 裡也有一個 90°（「roll movement of the body up to, but not including 90 degrees from horizontal」），那是**定義什麼還算仰臥**，不是轉身門檻——兩個 90° 意義完全不同，混用會得出相反結論。

**順手補一筆無來源的規則主張**：`starts-turns.tech.24`（仰式轉身俯臥觸牆不違規）原本整條沒有 source_ids，規則主張只靠一句 🔵 推導撐著。既然規則書已登錄，補上 SW 6.4 原文的 evidence——順便講清楚它的兩個限制（轉為俯臥後必須「立即連續」划手啟動轉身、離牆時要回到仰臥），這兩點原文有、原本的敘述沒有。

**USMS 未登錄**：顯示字串只寫機構名，沒有指向任何文件。USMS 規則沿用 USA Swimming，要登必須指到具體條號，否則就是編。

新登錄用了 `type: standard`（原本註冊表只有 `journal-article`／`book`／`guideline`／`report`／`other` 等）。`type` 這個欄位在 `_taxonomy.yaml` 裡**沒有受控詞彙表**，所以沒有東西可以對照登錄；選 `standard` 而不是併進 `guideline`，是因為 `guideline` 目前那 9 筆是臨床／教練指引（非強制），競賽規則是強制條文，混在一起會讓這個欄位失去篩選價值。**要收緊的話該做的是替 `type` 建詞彙表，不是把規則書塞進最接近的既有值。**

### ✅ **Maglischo／Toussaint 族：同一本書被登了八次（W025 完全看不見），拆解時查出一條敘述與它自己引用的作者原文相反（錯誤 52–54）**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 142 | **141** |
| `_sources.yaml` 筆數 | 764 | **769**（10 筆立墓碑 + 5 筆新登錄） |
| 內容條目 | 923 | 923 |
| W022 | 14 | **13**（見下方說明，這是真的補上內容，不是把警告藏掉） |

**同一本書有八個分身，重複偵測完全看不見。** `Swimming Fastest`（Maglischo 2003）在註冊表裡有兩組各四筆：`src.maglischo-2003-a/b/c/d`，以及 `src.maglischo-swimming-fastest-breaststroke-padd`／`-butterfly-paddle`／`-paddle-catch-isol`／`-paddles-for-s-pat`。W025（重複來源偵測）靠共用識別碼比對，這八筆**一個 ISBN、一個 DOI 都沒有**，所以彼此不相識。找得到它們是因為第一組的 `notes` 自己寫著「疑似為同一文獻，待 S3c 查證後合併」，順著人名 grep 才撞出第二組。

**第二組的命名方式是問題本身：用途被寫進 id。** 四筆各自綁一個 drill（蛙式手掌板、蝶式手掌板、自由式捕水隔離、仰式壓力圖），id 與 display 都帶著「這次拿它來做什麼」。**引用場合不是書目的一部分**——同一本書被四種用途各登一次，就是四筆重複。第一組裡另有兩筆把**使用邊界**寫進 display（「屬定性方向參考，量化數字待現代研究更新」「量化區間屬歷史參考」），同樣是引用者的判斷不是書目；合併時移出，且確認那兩句話原本就已經寫在引用它的 `back.tech.15`／`back.tech.19` 內文裡，沒有資訊損失。

**合併與拆解是相反操作，判準只有一個：這串字指向幾部作品。** 八筆全指同一部 → 合併成 `src.maglischo-2003-swimming-fastest`（ISBN `0736031804`，經 OpenLibrary 核對）。`src.toussaint` 與 `src.toussaint-colwin-1990-maglischo-2003-swimmin` 各指多部 → 拆。兩件事在 `notes` 裡長得很像（都是「一個主題多個 id」），所以判準寫進了每一筆墓碑的 `notes`，避免下一輪憑印象處理。

**新登錄 5 筆**：Maglischo 2003（ISBN 0736031804）、Toussaint & Hollander 1994（PMID 7886354）、Toussaint 等 2002（PMID 11828242）、Toussaint & Beek 1992（PMID 1553457）、Rodríguez & Mader 2011（**unverified**）。

**Rodríguez & Mader 2011 查不到，所以 `container` 刻意留空。** PubMed 查 `Rodriguez FA[au] AND Mader A[au]` 零筆，Crossref 也無此共同著作。網路上最常見的說法是它出自 Seifert／Chollet／Mujika 編《World Book of Swimming》（Nova, 2011，ISBN 9781616682026）的能量系統章——該書本身在 OpenLibrary 存在，但「這一章由這兩人寫」本專案沒有任何一手證據。這條線索寫進 `notes` 並明標**不得當成已查證**；填 container 就是把推測寫成事實。

**三處錯誤（錯誤 52–54）：**

| # | 位置 | 原本 | 實際 |
|---|---|---|---|
| 52 | `error.back.06`（S 形划水）的 `physical_reason` 與第一條 evidence | 「流體力學研究指出划水中升力推進效率低於阻力推進」，掛 Toussaint 名下 | **與被引用者本人的原文相反。** Toussaint & Beek 1992 的回顧明寫「與高水準表現相關的共同技術元素，是用複雜的手部撥水動作**特別去產生升力**」（菁英 61% vs 鐵人 44% 推進效率）。Toussaint 等 2002 挑戰的是 **quasi-steady 升力／阻力分解模型**（流場非定常、手臂大幅旋轉、存在沿臂軸向流），不是宣告阻力推進較有效率。兩處敘述已重寫成「S 形的理由建立在一個被質疑的計算模型上，不是升力沒有用」，並把 1992 那篇當**反證**一併登錄引用，讓下一個讀到這條的人看得見矛盾 |
| 53 | `Drills/drills_backstroke.yaml` 的 `BkPad1`（手掌板仰式拉手） | `purpose_zh` 寫「幫助找到 **S 路徑的甜蜜點**」 | 與 `error.back.06`（刻意 S 形是過時誤解）**直接衝突**。drill 的實際操作沒問題（壓力地圖、肘部收近身體、回報最有壓力的點），問題只在框架語言與 source 顯示字串。改寫為「讓泳者說得出整段拉水裡哪一段最有壓力」——**這是 drill 本來就在做的事**，S 路徑是硬套上去的解釋 |
| 54 | `periodization.zones.swim_energy_by_distance` | 🟢，掛 Toussaint & Hollander 1994 ＋ Rodríguez & Mader 2011 | Toussaint & Hollander 1994 的摘要主體是**游泳能量成本模型與推進效率**（10% 推進效率提升的效益大於 10% 有氧或無氧能力提升），**沒有列出各距離的有氧供能百分比**；另一半來源查不到。整表（含各列）降 🟡，`caution_zh` 補上使用邊界並明講「本專案尚未回到任何一篇原文核對過具體值」。數字本身沒改——它們在游泳訓練文獻裡流傳很廣、方向也與生理常識一致，改的是它憑什麼標綠 |

**W022 從 14 降到 13，這是實際補內容不是清警告。** `back.L2.up-kick` 的 evidence 原本 `text: Maglischo 2003`、`source: Maglischo 2003`——**引用字串被當成內容寫**，等於沒說。合併 id 時差點就這樣過去：W022 的判定是 `_norm_citation(text)` 去比對 `source` 與註冊表 `display`（`tools/validate.py:1503–1519`），**只要把 display 正規化成標準書目，這筆警告會自動消失而缺口原封不動**。所以先讀了驗證器再動手，把 `text` 真的寫出來（上踢是仰式踢水主推進、足背蹠屈形成推進面；70–80% 佔比屬歷史量化不採用）。基準線因此位移，記在這裡免得下次被當成無故變動。

**下一步建議**：複合鍵剩 **40 筆**。zones.yaml 裡另外撞見兩筆新的：`src.liee-methods-bompa-ch11-table-11-1-swim-magl-2012`、`src.pmc8607769`。接著做機構／網站族（`src.usms-*`、`src.race-club-*`、`src.yourswimlog-*`、`src.total-immersion-terry-laughlin-vortex` 等 15 筆——這族的難點不是查不到，是**要判斷網站頁面算不算來源**）與單姓氏族（`src.gonjo`、`src.arellano`、`src.zamparo`、`src.seiler`、`src.hellard`、`src.mujika` 等；**`src.seiler` 與 `src.hellard` 已被 `schools_overview` 引用，拆時一併改指**）。另有 `src.adductor-loading-return-to-sport-practice-co`，display 已標【佔位字串，非真實文獻】但還沒立墓碑。

**依舊不要碰的三件事**：不要整批清 W022（剩 13 筆全在 `l-indicators.yaml`，刻意保留）；不要在重新定義 W008 基準前把 `src.gonjo-2018` 立墓碑；**不要跑 `tools/build_injuries.py`**（產出物與 drafts 已漂移約 75 行，跑了會靜默回退）。

### ✅ **複合鍵軸開工：週期化書目族 5 筆拆成 13 筆真登錄（751 → 764）。過程逼出五處錯誤（錯誤 47–51），其中一處是「整個區塊沒有任何 layout 讀，讀者從來沒看過」**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 142 | **142** |
| `_sources.yaml` 筆數 | 751 | **764**（5 筆立墓碑 + 13 筆新登錄） |
| 內容條目 | 923 | 923 |
| W008／W022／W026 | 2／14／0 | 2／14／0 |
| `periodization.structure.gas` 線上可見 | ❌ 無 layout 讀 | ✅ 已接上 |

**上一段把這 6 筆描述成「每段都是完整書目，最好拆」——只有 3 筆是。** `src.bompa-ch5-ch11-mcardle-exercise-physiology-s`、`src.selye`、`src.toussaint-colwin-1990-maglischo-2003-swimmin` 根本不是書目，是把教科書名、一個「見另一區塊」的內部指標、教練書共識混在一起的散文句，沒有任何識別碼。**「複合鍵」這個分類名稱本身會讓人以為裡面是結構化的東西**，實際上要先判斷「這串字裡到底有幾個可解析實體」才談得上拆。

**拆不合併，這條規則在這裡是硬的。** `src.bompa-buzzichelli-6th-ed-issurin-2008-2010-2` 一個 id 綁 6 部作品；合併成任何一部，另外 5 部就永久不可達——它們不會變成「待補」，會變成「看起來已經有來源了」。5 筆全部立墓碑（`verification_status: retracted` + display 標【複合來源鍵，已拆解】+ `notes` 寫清楚拆出了什麼、拆的過程暴露了什麼錯），引用端逐一改指真 id。

新登錄 13 筆，識別碼全部逐筆解析：Selye 兩本（ISBN 0397010265／0407985107）、Buckner 2017（PMID 28377133）、Kiely 2012（PMID 22356774）、Issurin 五筆（書 ISBN 9780981718002；PMID 18212712／20199119／26573916／30411234）、Mølmen 2019（PMID 31802956）、Olbrecht 2000、McArdle 教科書、Sweetenham & Atkinson 2003（ISBN 0736045430）。

**三次拒絕補造，都寫進 `notes`：** ① McArdle 只登「書」不登版次年份 ISBN——本專案從來沒記錄過查的是第幾版，寫一個版次就是編的；它因此只能撐「教科書共識」層級的敘述，**不能撐任何具體數字**。② Olbrecht 登錄不帶 ISBN——OpenLibrary 有這部作品但沒有 ISBN 記錄。③ Breil 2010 **刻意不登錄**——沒有任何內容引用它，登了就是製造一筆 W008 孤兒；該修的是歸因錯誤本身（見錯誤 50）。

**同理拒絕把 Olbrecht 的二手網摘登成來源**（Scientific Triathlon EP#198／TMR Coaching／lactate.com／INSCYD）。那些是閱讀路徑不是可回溯的權威；登進去只會讓讀者以為那幾個數字有出處。正解是保留現有的 🔴 caveat，明講原書未取得、內容由二手摘要重建。

**五處錯誤（錯誤 47–51）：**

| # | 位置 | 原本 | 實際 |
|---|---|---|---|
| 47 | `periodization.structure.gas` | 🟢，定位成「週期化的生物學底層」 | GAS→週期化的外推**在文獻上被直接挑戰**（Buckner 2017 指 Selye 用的是毒性劑量刺激、受試不是運動員；Kiely 2012 指各家模型共用一套已站不住的規劃假設）。降 🟡，新增 `controversy_zh` 欄位寫清邊界，並在 `why_periodization_works_zh` 明寫「這是類比不是證據」 |
| 48 | 同上（呈現層） | — | **整個 GAS 區塊沒有任何 layout 讀它**，讀者從來沒看過。查法是拿四份 periodization data 的 top-level key 逐一去 `vortex-periodization.html` grep `$st.<key>`／`$zn.<key>`——Hugo 的 `index` 查不到 key 回空字串且不報錯，所以「同步了」跟「渲染了」是兩件事。掃完確認 GAS 是唯一一個內容型漏接，其餘未命中的都是 `domain`／`schema_version` 這類 metadata |
| 49 | `src.issurin` 的 DOI | `10.2165/11319770` | Crossref 404。Adis 時期的 DOI 帶後綴，真值是 `10.2165/11319770-000000000-00000` |
| 50 | `structure.yaml` 的 `limitations_zh` ＋ 檔頭註解 | 把 PMID 31802956 歸給「Breil」 | 是 **Mølmen, Øfsteng & Rønnestad (2019)**。這筆同時錯在讀者看得到的散文和給維護者看的註解——**兩個地方各改一次才算修完** |
| 51 | 同一段 `limitations_zh` | 「統合分析證實板塊週期化有優越表現」 | 效果量是 SMD 0.40（CI 0.02–0.79）與 0.28（CI 0.01–0.54），CI 下界貼著 0；作者自己標 PEDro 平均 3.7/10 提醒證據品質低。現在寫成「有小幅優勢、證據品質低，不能講成已被證實」。**這段話原本就寫在一個叫 `limitations` 的欄位裡**——欄位名不會讓內容自動變成限制 |

**收尾**：`structure.yaml` 的 `general_adaptation_syndrome`／`schools_overview`／`school_block`／`limitations_zh`、`zones.yaml` 的 `energy_systems_primer`／`olbrecht_model` 全部改指真 id；my-site 的 `vortex-periodization.html` 在「三大階段」後新增「因 · 為什麼要有節奏（GAS）」面板，`controversy_zh` 走 `vx-pz-warn`（左框線 + 警示底）確保 🟡 邊界不被讀成背景說明。

**下一步建議**：複合鍵剩 **42 筆**，接著做 **`src.toussaint-colwin-1990-maglischo-2003-swimmin` ＋ `src.toussaint` ＋ 四筆重複的 `src.maglischo-2003-a/b/c/d`**（同一本書登了四次，因為彼此沒有共用識別碼所以 W025 看不見）。Maglischo《Swimming Fastest》2003 的 ISBN 已解析完成：`0736031804`，可直接用。之後是機構／網站族（`src.usms-*`、`src.race-club-*`、`src.yourswimlog-*` 等 15 筆）與最貴的單姓氏族（`src.gonjo`、`src.arellano`、`src.zamparo`、`src.seiler`、`src.hellard`、`src.mujika` 等——**注意 `src.seiler` 與 `src.hellard` 已被本輪的 `schools_overview` 引用，拆的時候要一併改指**）。

**依舊不要碰的三件事**：不要整批清 W022（14 筆全在 `l-indicators.yaml`，刻意保留）；不要在重新定義 W008 基準前把 `src.gonjo-2018` 立墓碑；**不要跑 `tools/build_injuries.py`**（產出物與 drafts 已漂移約 75 行，跑了會靜默回退）。

### ✅ **「(已驗證)」display 軸歸零：49 筆登錄 + 121 條讀者可見字串重寫，逐筆對回 PubMed／Crossref 後 12 筆對不上（錯誤 35–46）。新增 W026 擋回頭路**

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 142 | **142** |
| W026 自證查驗狀態 | 49 + 121 | **0**（本輪新增的檢查） |
| W008 | 2 | 2（`src.gonjo-2018`、`src.lee-2008`） |
| W022 | 14 | 14（`l-indicators.yaml`，刻意保留） |
| W023／W024／W025 | 0 | 0 |
| `_sources.yaml` 筆數 | 751 | 751 |
| 內容條目 | 923 | 923 |

**「(已驗證)」不是查驗紀錄，是查驗劇場。** 一個 display 寫「Thoracic outlet syndrome in athletes systematic review (Frontiers 2022) (已驗證)」，三個層次同時出事：① 讀者看到的是**主題詞不是書目**，查不到那篇；② 三個字讓後面每個人都跳過複查；③ **主題詞根本沒對過篇名**——這才是真正的傷害。本輪把 49 筆逐一對回 PubMed esummary／Crossref，**12 筆對不上**。

display 一律重寫成 `作者 (年). 篇名. 期刊.`，**只用已查證欄位組**（`authors`／`year`／`title`／`container`），卷期頁數沒存就不寫——不補造。期刊名做顯示層正規化（PubMed 給的是句首大寫加限定語：`PloS one` → `PLoS ONE`、`NPJ` → `npj`，並剝掉 ` : official publication of…` 與 `(Auckland, N.Z.)` 這類尾巴）。

**同一句錯字串活在兩個地方。** 登錄端改乾淨不夠——這些字串當初是從 display **複製**進內容檔的 `source`／`sources`／`citation`，各自獨立存在，網站渲染的是內容檔那一份。實測 121 條（`injuries.yaml` 60 ＋ `health/drafts/` 61），全部同步替換。

**十二筆歸因錯誤（錯誤 35–46）**，樣態分三類——**期刊／年份錯**、**研究類型錯**（把回顧當原始研究、把翻譯驗證當流行病學）、**族群或介入範圍錯**：

| # | 來源 | display 宣稱 | 實際 |
|---|---|---|---|
| 35 | `src.pmc7340704` | TOS in athletes systematic review, Frontiers 2022 | Ohman & Thompson (2020), *Curr Rev Musculoskelet Med*，是**治療建議回顧**。期刊、年份、研究類型三項全錯 |
| 36 | `src.pmc3435931` | Competitive swimmers spine degeneration | 篇名是 Epidemiology of injuries and prevention strategies…；裡面的脊椎退化數字是**二手轉述** |
| 37 | `src.pmc6092370` | EIB in competitive swimmers 回顧 | **一般族群** EIB 回顧，不是游泳專屬 |
| 38 | `src.pmc6137694` | Chloramine 眼刺激機制研究 | Water related ocular diseases，廣泛回顧，**沒有量氯胺劑量—反應** |
| 39 | `src.pmc9658102` | Menstrual dysfunction in swimmers | **跨項目 rapid review**；rapid review 的證據強度不足以撐 🟢 |
| 40 | `src.pmc12847173` | 2025 | 卷期年是 **2026** |
| 41 | `src.pmid-40783351` | JSAMS 2025 | 卷期年是 **2026** |
| 42 | `src.pmc6464216` | 日本大學女泳者流行率 | **OSTRC 問卷翻譯與效度驗證**研究；它的流行率是樣本描述，不是代表性流行病學 |
| 43 | `src.pmc11642080` | FAI 復健與重返運動 | **髖關節鏡術後**復健；不能拿來談非手術 FAI 的訓練處置 |
| 44 | `src.pmc11531034` | Swimming low back pain by stroke | 篇名是 Swimming Anatomy and Lower Back Injuries…: A Narrative Review；**分泳式的數字屬於它引用的那些研究，不屬於它** |
| 45 | `src.pmc9724109` | RED-S 與骨應力傷害風險 | 廣泛的女性運動員 RED-S 回顧；骨折倍率是**二手** |
| 46 | `src.pmc10713671` | 對照組是划船選手 | 對照組是**非游泳者** |

**處置：改字串、補使用邊界，不改主張。** 動手前逐筆讀了引用區塊，多數 `caveat` 其實已經寫對範圍（例如 FAI 那筆已註明「流行率數據來自水球／同步游泳，非蛙泳特定」）。**主張本身沒被這 12 筆假書目污染**，被污染的是讀者的查證路徑。所以每筆在 `notes` 補一段講明「宣稱什麼、實際是什麼、因此不能拿來支持什麼」，主張留原樣。

**新增 W026**（登錄端 + 引用端各一支）：抓 display 與 `source`／`sources`／`citation` 裡的**肯定式**自證查驗狀態（`已驗證`／`已查證`，可帶 `URL`／`全文`／`DOI` 短限定語）。**刻意不抓「待驗證／未查證」**——後者在散文裡是正當敘述（`src.vortex-l0-l6` 的「感知專屬層仍待驗證」就是），一起抓會製造假陽性，而真正誤導讀者的是肯定式。W026 上線當下就抓到 7 個我肉眼 grep `(已驗證)` 漏掉的變體：`(已驗證，全文)`、`(已驗證 URL)`×2、`，已驗證)`×3、`(已驗證 doi:…)`。

**⚠ 錯誤編號更正**：本檔的錯誤編號**早已撞號**——`a87590a` 那一段的「錯誤 22–34」與上一段的「錯誤 15–25」是兩條各自起算的序列。我上一段接著 `2047de8` 寫「錯誤 25」時沒查全檔最大值就續號。本輪起改為**全檔取最大值再往上接**（故從 35 開始）。舊的撞號不回頭改（引用它的 commit message 已固定），但後續一律先 `grep -o "錯誤 [0-9]\+" HANDOFF.md` 取最大值。

**🔴 新地雷：`tools/build_injuries.py` 會靜默吃掉手改。** `canonical/health/injuries.yaml` 是產出物、`canonical/health/drafts/` 是來源，但**兩邊已經漂移約 75 行**——有一批修正只改在產出物上，從來沒回填 drafts。本輪我改完 drafts 後照流程重生 `injuries.yaml`，WARN 直接 142 → 150：

- 2026-09-05 那筆 Kitamura 2020 的解決被還原，`src.kitamura-2020-dolphin-kick-lumbar-extension` 變孤兒
- Aiello 2025 的 AK 統合分析（105 篇／91,951 眼／每百萬 2.34 眼）被還原成舊的 `PMC11424229` 版本句子，`src.aiello-2025-ak-incidence-meta` 變孤兒（W008 2 → 4）
- 數個 `caveat` 裡已清掉的原始 PMID（`31141446`／`27824234`／`16596112`）與 `src.*` slug（`src.pmc8147101`／`src.pmc2858141`）**全部長回讀者可見的散文裡**（W024 0 → 6）

**處置**：`git checkout canonical/health/injuries.yaml` 還原，再把本輪的 60 筆改動直接改在產出物上（drafts 的修正保留，本身是對的）。**在漂移回填完成前不要跑 `build_injuries.py`。** 回填是一件獨立的工作：要逐行 diff `injuries.yaml` 與「由當前 drafts 重生的版本」，把只存在於產出物的修正搬回 drafts，然後才恢復「改 drafts → 重生」的正常流程。

**下一步建議**：接續下一節第 1 項的 **47 筆複合鍵**（清單與分群見下），先做「書目複合」那 6 筆（每段都是完整書目，最好拆）。第 2 項「(已驗證) 軸」本輪已完成。

---

### ✅ **W025 歸零：重複登錄與複合／誤標鍵全部處理完，逼出十一處內容錯誤（錯誤 15–25）**

三個 commit（`750671a` 驗證器 E016／W025 ＋ 19 筆合併／`7c03d43` 三筆合併與 takai、mckenzie 拆解／`2047de8` dryland、仰式出發、蛙式轉身三組拆解）。`notify-mysite` 三筆都確認觸發。

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 154 | **142** |
| W025 同篇多登錄 | 11 | **0** |
| W008 孤兒來源 | 2 | 2（`src.gonjo-2018`、`src.lee-2008`） |
| W022 | 14 | 14（`l-indicators.yaml`，刻意保留） |
| W023／W024 | 0／0 | 0／0 |
| E016 同 id 重複 | — | 0（本輪新增的檢查） |
| `_sources.yaml` 筆數 | 734 | **751** |
| 內容條目 | 923 | 923 |

**這輪的核心區分：來源鍵的病有三種，處置完全不同，混在一起做會毀資料。**

| 病 | 樣態 | 正確處置 | 錯誤處置的後果 |
|---|---|---|---|
| **重複登錄** | 同一篇文獻掛兩個以上 id | 合併，引用改掛存活者，死鍵立墓碑 | — |
| **複合鍵** | 一個 id 綁好幾篇不同著作 | **拆**：每篇獨立登錄、每個主張改掛真正支撐它的那篇 | **合併會把其他篇整個吞掉**——鍵能解析，驗證器就閉嘴，那些文獻永遠不會被讀到 |
| **誤標鍵** | `display` 指甲文獻、`identifier` 指乙文獻 | 回權威登錄查出真正是哪一篇，重新登錄 | 顯示層與機器層各講一篇，讀者與索引拿到不同答案 |

**`_sources.yaml` 裡既有的「疑似同一文獻，待 S3c 查證後合併」註記不可信，必須從識別碼重新推導。** 本輪三組被這樣標記的，實際全部是複合鍵或誤標鍵：`src.mckenzie-2023-a`／`-b` 若照註記合併，會吞掉兩篇 RCT；`src.pmc4234766-a`／`-b` 會吞掉 de Jesus 2013；`src.pmc8960438-a`／`-c` 掛的 PMCID 根本是別篇的。**它們共用識別碼只是因為複合鍵的第一段剛好就是那篇。**

**W025 歸零不等於複合鍵清空。** W025 只抓「共用 PMID／PMCID／DOI」的群集；成員之間沒有共用識別碼的複合鍵它完全看不見（`src.fphys-2024-1406518` 就是這樣漏掉的）。目前唯一還能用的訊號是 `notes` 裡的「顯示字串疑似含多筆文獻（以 ; ／ ； 分隔）」——**扣掉墓碑後還有 47 筆**，清單見下方「下一步建議」。

**十一處內容錯誤（錯誤 15–25）**，其中後三處是本 commit 抓到的，共同樣態是**主張與它自己引用的來源方向相反**：

- **錯誤 15–19（`750671a`）**：我自己在前一個 commit 重複建了 `src.pmid-32119507`（StatPearls 章節已登錄）；`src.masters-maxwell-2008-reinvestment-theory` 同一個 id 登錄兩次、下游 dict 收合讓其中一筆靜默失效（已由新增的 **E016** 擋住）；`src.sanders-1995-c` 的 display 篇名與刊名雙錯；`src.mccullough-a` 寫「(2009/2010)」兩個年份；`src.mccabe-2022` 把主題改寫句當成原篇名。
- **錯誤 20–22（`7c03d43`）**：`periodization.dryland.injury` 以 🟢 把 8 週 Kabat D2 彈力帶方案寫成處方——實查該 RCT（PMID 38028779）n=22 全男性、**p > 0.05 未達顯著**、作者自述效果輕微、且量的是肌力與活動度**沒有量傷害發生率**；同一區塊的讀者可見 `source` 字串外洩了 PMCID 與 ScienceDirect 的 PII；`src.mckenzie-2023-a` 的 display 掛著「（DOI 待 WebFetch 驗證）」，而它自己的 notes 早已寫明查證完成。
- **錯誤 23（`2047de8`）**：`periodization.dryland.methods` 的 caveat 以 🟢 寫「增強式『有效』指的多半是出發與轉身，不是讓你游每一趟都更快」——**與它引用的系統回顧結果相反**。Ramirez-Campillo et al. 2022（26 篇、618 人）量到的是：水中垂直跳與水中敏捷**完全無效果**（ES −0.15 至 0.03，p 0.477–0.899），計時泳段速度**反而有小幅但顯著的效果**（ES 0.42，p = 0.005），而且它**根本沒有量出發或轉身的分段時間**。
- **錯誤 24（`2047de8`）**：`starts-turns.err4` 以 🟢 寫「起跳角度越大，仰式成績越差」。該複合鍵綁的兩篇都不支持：de Jesus 2013 比的是腳位，**起跳角度較大的那組 5 m 時間並沒有比較差**；de Jesus 2014 是方法學回顧，不報告角度—成績關聯。
- **錯誤 25（`2047de8`）**：`starts-turns.tech.17` 與 `starts-turns.err5` 都寫「進牆速度是轉身成績的（首要）預測變數」。實查 Blanksby et al. 1998 摘要：逐步迴歸留下的預測項是出水距離、身高、出水水平速度、pivot time、離牆峰值水平速度——**五項全在離牆側，沒有一項是進牆速度**。並補上族群限制（23 名分齡蛙式泳者、25 m 池），年份 1998 屬舊文獻，確定性由 🟢 降為 🟡。

**新增兩個驗證器檢查**：`E016`（同一個 id 在 `_sources.yaml` 出現兩次——YAML 解析成 dict 時後者覆蓋前者，完全靜默）、`W025`（同一篇文獻登錄成多筆，靠共用 PMID／PMCID／DOI 偵測）。

**一條可重用的處置紀律：無法識別的引用字串要刪，不要補一個近似的頂上去。** 本輪的「簡短回顧 (Redalyc 3010)」，3010 是 Redalyc 平台的**期刊代號不是文章代號**，不指向任何一篇特定文獻；讀者拿它查不到東西，本專案也無從核對它說了什麼。**補一篇看起來合理的上去就是製造來源**，正確處置是承認它不成立、移除引用、把理由寫進墓碑的 notes。

**另一條：出版社 PII 與 DOI 帶的常是線上先行年，不是卷期年。** 本輪兩次踩到（`jbmt.2025.12.002` → 2026 年第 46 卷；`scispo.2018.07.003` → 2019 年第 34 卷）。**本庫一律記卷期年。** 解 PII 的方法是 Crossref 的 ISSN ＋ 書目查詢，PII 會出現在 `alternative-id`。

**⚠ 更正本檔下一節（`a87590a` 那節）的兩個過期宣稱**：

1. 該節標題寫「**複合來源鍵這條軸做完了**」——**錯**。那個結論建立在肉眼掃 `display` 字串上。改用識別碼分群後又找出五組，而 `src.fphys-2024-1406518` 連識別碼分群都看不見（成員之間不共用任何識別碼）。**目前的正確說法是：W025 這個可機檢的子集歸零，靠 notes 標記還看得到 47 筆待拆。**
2. 該節的「W008 孤兒來源 3」與地雷欄的「撤掉 `src.gonjo-2018` 會讓 W008 掉到 3 以下」——**數字是過期的，HEAD 版報告本來就是 2 筆**（`src.gonjo-2018`、`src.lee-2008`）。`src.gonjo-2018` 仍然不要立墓碑（它是標錯名的孤兒，實際是 Nicol, Ball & Tor 2021 轉身生物力學，PMID 30694108，0 條引用），但理由是「處理它要連同 W008 的基準一起重新定義」，不是為了守一個不存在的 3。

**下一步建議（依成本由低到高）**

1. **剩下的 47 筆複合鍵**（notes 標「顯示字串疑似含多筆文獻」、非墓碑）。重掃指令：切到 repo 根，用 `re.split(r'(?=\n  - id: src\.)')` 逐塊比對 `notes` 是否含該句且不含 `verification_status: retracted`。分三群：
   - **書目複合**（最好處理，每一段都是完整書目）：`src.bompa-buzzichelli-6th-ed-issurin-2008-2010-2`、`src.bompa-ch5-ch11-mcardle-exercise-physiology-s`、`src.toussaint-colwin-1990-maglischo-2003-swimmin`、`src.olbrecht-2000`、`src.issurin`、`src.selye`。
   - **機構／網站族**（沒有 DOI，靠 URL 與擷取日期登錄）：`src.usms-*` 五筆、`src.race-club-*` 三筆、`src.u-s-masters-swimming-*` 三筆、`src.yourswimlog-*` 三筆、`src.total-immersion-terry-laughlin-vortex`、`src.myswimpro-2022-coachsci-sdsu-edu-2022`、`src.swimswam-koga-wku-kinematic`、`src.competitor-swim-udk-drills-swimswam-udk-sets`、`src.360swim-usms-swimming-world`、`src.fina-sw64-usas-usms`、`src.getphysical-strengthmatters-alactic-power-in`、`src.specificity-of-practice-usrpt`、`src.train-daly-u-s-masters-swimming-5yd-m`、`src.vortex-l0-l6`、`src.vortex-paralympic-visually-impaired-tapper-s`。
   - **單姓氏族**（`src.gonjo`、`src.arellano`、`src.toussaint`、`src.zamparo`、`src.pink`、`src.hellard`、`src.mujika`、`src.seiler`、`src.lyttle`、`src.hayashi`、`src.andersen-2020`、`src.ward-2018`／`-c`、`src.benjanuvatra-2007-b`、`src.mccullough-d`、`src.gonzalez-rave`、`src.pmc5260528`、`src.pmc8607769`、`src.race-club-ch-14`、`src.aap-pediatrics-2020-145-6-e20201011-nsca-you-2020`）。**這群最貴**：一個姓氏可能對到同一作者的好幾篇，必須逐條讀引用它的主張才知道指的是哪一篇。
2. **「(已驗證)」display 軸 49 筆**（見上方更正）。多數是機械改寫（把「主題詞 + PMID + (已驗證)」換成書目），但已知有約 9 筆的主題詞與實際篇名對不上，要當誤標鍵處理：`src.pmc7340704`（display 寫 Frontiers 2022，實際是 Ohman & Thompson 2020, *Curr Rev Musculoskelet Med* 13(4):457–471）、`src.pmc6092370`、`src.pmc6137694`（display 寫「Chloramine 眼刺激機制研究」，實際篇名是 Water related ocular diseases）、`src.pmc9658102`、`src.pmc3435931`、`src.pmc11531034`、`src.pmc12847173` 與 `src.pmid-40783351`（display 寫 2025，PubMed 的卷期日期是 2026 年 1 月）。
3. **`src.adductor-loading-return-to-sport-practice-co`**（display 已標【佔位字串，非真實文獻】但還沒立墓碑）。
4. **`notes` 帶「待 S3c」的還有 196 筆**——這是個統計數字不是待辦清單，多數是已完成查證但沒清掉的過期註記（`src.mckenzie-2023-a` 與 `src.pmc4234766-a` 都是這樣，本輪順手清掉）。**不要當成 196 件工作估**，正確做法是併進上面各軸順手清。

### ⏸ **（以下為前一段落，標題已於上方更正）複合來源鍵：四筆「一個 id 綁多篇文獻」拆開，逼出九處內容錯誤（錯誤 6–14）**

三個 commit（`a87590a` PMID 族誤植與重複／`732d700` 呼吸章兩筆複合鍵／`09cf424` 安全章與 LTAD 兩筆複合鍵）。`notify-mysite` 三筆都確認 success。

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| 總 WARN | 143 | **143**（全程持平） |
| W008 孤兒來源 | 3 | 3 |
| W022 | 14 | 14（`l-indicators.yaml`，刻意保留） |
| W023／W024 | 0／0 | 0／0 |
| `_sources.yaml` 筆數 | 734 | **744** |
| `retracted` 墓碑 | 123 | **125** |
| 內容條目 | 923 | 923 |

**這條軸的核心發現是驗證器的一個結構性盲點，值得單獨記住。** `E005` 只檢查 `source_id` 能不能解析到一筆存在的登錄。它看不見四件事：① 同一篇文獻被登錄成兩個不同 id；② 一筆登錄的 `display` 指的是甲文獻、`identifier` 指的是乙文獻；③ **一個鍵綁了好幾篇不同的著作**；④ 散文裡點名了某篇文獻但它根本沒有登錄。複合鍵是其中最惡性的一種，因為**它讓鍵上綁的其他文獻永遠不會被讀到**——鍵能解析，驗證器就閉嘴了，而那些沒被讀過的文獻裡就藏著本輪這九處錯誤。

**兩筆複合鍵的 `identifier` 區塊裡，`doi` 和 `pmid` 指向的是不同的論文**（`src.pmid-39351143` 的 doi 是 Liu 2025 的、pmid 是 Carvajal-Tello 2024 的；`src.pmid-24421735` 的 doi 是 de Asís-Fernández 2022 的、pmid 是 Kapus 2013 的）。這是往後稽核可以直接掃的訊號：**同一筆登錄的兩個識別碼各自解析到不同文獻＝複合鍵**。

**九處錯誤依 commit 分列：**

- **錯誤 6–7（`a87590a`）**：`src.pmid-1194152` 把文獻歸給 Konno & Mead，實際是 Sharp, Goldberg, Druz & Danon (1975)。**誤植的來歷可以指認**——該摘要第一句就是「By use of the **method of** Konno and Mead」，用了誰的量測法被讀成了作者是誰。這是一個可重用的診斷樣態：**摘要開頭的「method of X」極易被抄成作者欄**。連帶撤下掛在它下面的「直立時胸廓貢獻可達 74%、範圍 47–91%」——摘要與所有可取得的紀錄裡都沒有這組數字，改以摘要真正支持的內容（n=81、男女與老少無顯著差異、直立胸廓主導／仰臥腹部主導）重寫，論證反而比原本那個孤立數字更站得住。
- **錯誤 8（`a87590a`）**：`src.pmid-28605694` 的 display 寫「Gonjo et al.」，它自己的 `authors` 欄卻正確寫著 Yamakawa。本庫另有多筆真正的 Gonjo 文獻，留著會把兩者混在一起。
- **錯誤 9–10（`732d700`）**：`breathing.training.imt` 斷言「目前沒有任何依距離分層的證據」，而 Chen 2026 正是一篇 50／100／200m 分層的統合分析——它就綁在同一個複合鍵上，所以從沒被讀過。結論方向沒變，但理由從「沒有人分析過」改成「分析過了，三段都是 null」。同節的 Cunha 2019 在 `source` 顯示字串與 `null_zh` 散文裡都被點名，卻**完全沒有登錄**——這是複合鍵掩蓋的第三種失效樣態。
- **錯誤 11（`09cf424`）**：安全章「美軍同期也有數十起相關溺斃」在 MMWR 原文中無據（該文只有一名「為考海豹部隊而訓練」的個案）。查證時定位到這句話極可能的原型 Craig (1976) 58 例彙整，但**不是美軍、也不是同期**（1976 年，早 MMWR 的 1988–2011 一個世代）。撤句，改以 Craig 1976 據實補上。
- **錯誤 12（`09cf424`）**：`periodization.structure.swim_youth_ltad` 把跨項目通用的 Canadian Sport for Life 分齡表標成「Swimming Canada 分齡」。四段全部吻合通用表；Swimming Canada 游泳專項文件的實際分齡是 T2T 女 11–14／男 12–15、T2C 女 14–16／男 15–18、Compete to Win 女 16+／男 18+。兩套在青少年後段差到五、六歲。
- **錯誤 13（`09cf424`）**：同節稱「查無 Swimming Canada 原始數據表」而不收分齡週泳量，但原文逐階段列有（L2T 8–14；T2T 24–30 建立到 40–50；T2C 與 Compete to Win 40–50+ km/wk）。已補為 `volume_zh` 並標 🟡。
- **錯誤 14（`09cf424`）**：`policy_zh` 把 USA Swimming 對教練的規範寫成「任何缺氧訓練只能在水面做」的絕對禁令，原文是「**generally** conduct this activity on the surface of the water (**except dolphin kick training**)」。新增 `policy_boundary_zh` 把機構立場與本庫立場分開。**本庫可以比機構更嚴，但不能把別人的規範轉述得比原文更絕對**——聽起來更安全，實際是引用不實，讀者一查原文整段可信度一起賠掉。

**內容層的實質收穫（不只是修錯）**：安全章的訊息從「這會發生」改成「**這殺的是泳技好的人，而且就發生在有人看著的泳池裡**」——MMWR 四名死者全是 17–22 歲男性、全為進階至專家等級泳者、全部刻意過度換氣；Craig 1976 的 58 例中約八成發生在有救生員的泳池。另補 YMCA 系統 2008 年後至少 5 死、至少 18 人獲救（**獲救數才是真實頻率，死亡數只是浮出水面的一小截**）。呼吸訓練節新增 `reconciliation_zh`，用「FEV1 只在吸吐合併訓練下才改善（SMD 0.78 vs IMT-only 0.19，P_diff=0.03）」化解了三份統合分析的表面衝突，並直接推導出器材選擇建議。

**兩條可重用的查證紀律：**

1. **書目一律回權威登錄查，不信草稿自帶的識別碼。** PubMed esummary／efetch、Crossref by DOI；非 PubMed 索引的期刊（如 *Strength & Conditioning Journal*）走 Crossref 書目查詢。**curl 直接 pipe 進 python stdin**，不要中轉 `/tmp` 檔。
2. **PDF 原件優先於搜尋摘要。** 本輪 Swimming Canada LTAD 的分齡與泳量、USA Swimming 簡報的教練條文，都是抓 PDF 用 `fitz` 抽文字才拿到的，搜尋摘要一概給不出。反面案例同樣重要：CS4L LTAD 2.1 的分齡數字在原件正文裡抽不出來（疑似只在圖表影像），因此**不登錄、也不在公開散文裡當成有出處的事實引用**，只把線索留在 `_sources.yaml` 的 `notes`。

**⚠ 下面這段的「8 筆」是錯的數字，已於 2026-09-06 更正為 49 筆——見本檔最上方那一節，動手前以更正後的清單為準。** 當時我只掃了 `src.pmid-*` 這一個前綴，但「display 尾巴掛著 (已驗證)」的反模式跨遍整個註冊表：實際 **49 筆**（本輪合併掉 4 筆後的現況，原為 53），其中只有 **7 筆**是 `src.pmid-*`。**把它估成 8 筆會讓下一輪以為是半小時的雜務，實際是一條完整的軸。**

**建議下一步（模糊登錄軸，複合鍵已清空，剩下的是「登錄得到但看不出是哪一篇」）**：先做 `src.pmid-*` 裡 display 尾巴掛著「(已驗證)」的那 8 筆（`-25443755`、`-30485006`、`-30521295`、`-32310515`、`-33010194`、`-39500300`、`-40783351`、`-7673417`）——它們的 display 是「主題詞 + PMID + (已驗證)」的機器味字串，不是書目，而且「已驗證」寫在 display 裡與 `verification_status` 欄位重複，屬同一種反模式，成本低。接著是機構／網站族：`src.swim-like-a-fish-2025`（4 條引用）、`src.race-club-pdm-data`（4）、`src.race-club-pdm-elite-general`（2）、`src.usms-backstroke-kick-guide`（2）、`src.u-s-masters-swimming-backstroke-body-positio`（id 被截斷且 display 是複合的）、`src.usms-masters-teaching-article`、`src.swim-smart`、`src.swim-teach-com`、`src.usa-swimming-foundations-*` 兩筆；再來是兩筆書目複合登錄 `src.bompa-buzzichelli-6th-ed-issurin-2008-2010-2`、`src.bompa-ch5-ch11-mcardle-exercise-physiology-s`，以及 `fundamentals-of-fast-swimming-*` 重複族與 `src.gonjo`／`-2016`／`-2020-a/b/c`／`-2021-a/b/c`／`-2023`、`src.gonzalez-rave` 這幾串。

**兩個不要動的地雷**：① **W022 的 14 筆全在 `l-indicators.yaml`，是刻意保留的，不要批次清掉**；② `src.gonjo-2018` 是一筆標錯名的孤兒（id 寫 Gonjo，實際是 Nicol, Ball & Tor (2021) 轉身生物力學，PMID 30694108，0 條引用）——**現在不要立墓碑**，因為 W008 排除 `retracted`，撤掉它會讓 W008 掉到 3 以下、破壞這個不變量。要處理它得連同 W008 的基準一起重新定義。

### ✅ **模糊登錄軸再收三族：Nicol 2022、Olstad 2017、週期化書目。整合本身不是重點，重點是整合過程逼出的內容錯誤**

三個 commit（`7377c3c` Nicol／`43c9ff9` Olstad 內容更正／`d843e61` 週期化），共同的機制是：**把一筆來源的多個模糊登錄併成一筆已驗證來源時，被迫回原文；一回原文，掛在那些登錄下的主張就露餡了。** 所以每一族的產出都分兩層——來源層（可追溯）與內容層（說法與原文相符）。

| 指標 | 段落起點 | 現在 |
|---|---|---|
| ERROR | 0 | 0 |
| W008 孤兒來源 | 3 | 3（全程持平） |
| W022 | 15 | 14 |
| W023／W024 | 0／0 | 0／0 |
| 總 WARN | 144 | **143** |
| `_sources.yaml` 筆數 | 717 | **727** |
| `retracted` 墓碑 | 95 | **118** |

**Nicol 2022（`7377c3c`）**：同一篇系統性綜述被登錄成 `-a`／`-b`／`-c` 三筆未驗證 stub，共 23 條引用。`-b` 的期刊寫成 *Sports Biomechanics*，實際是 *Sports Medicine - Open* 8(1):75（PMID 35674850、DOI 10.1186/s40798-022-00467-2）。**驗證器抓不到這種錯**：它只檢查 id 存在，不檢查 display 追不追得回一篇論文。順帶抓到跨式誤引——`fly.tech.13`（蝶式）引了一篇純蛙式綜述，該篇全文只提到蝶式一次而且是拿來對比的，已改寫成 🔵 並把檢索過程寫進條目。Nicol 確實另有一篇真的在 *Sports Biomechanics*（時序分析、性別 × 距離），**刻意不登錄**，因為沒有條目會引用它，登了就是 W008 孤兒。

**Olstad 2017（`43c9ff9`）**：這是刻意拆成第二個 commit 的內容更正（來源層先落地，內容層後補）。`breast.tech.5`／`breast.tech.23`／`breast.err5` 三處有三筆與原文不符的敘述——① 寫「精英更早啟動 insweep（含肱二頭肌）」，原文報的是**胸大肌活化時間較長**（71% 對 50%，是時長不是起始），肱二頭肌根本不在區辨指標裡；② 寫「較短的共同收縮」，原文寫的是世界冠軍脛前肌與腓腸肌**完全沒有**共同收縮；③ 寫「腓腸肌踢腿末端更強、股直肌滑行初期更早」，原文是兩條肌肉都在**滑腿相一開始**就活化，而踢腿推進相的差異是**肱三頭肌活化較少**。三處都已改回原文，並在 `practical_implication` 標明 n=4 對 4 屬個案級對照、不宜當群體常模。

**週期化書目（`d843e61`）**：`structure.yaml`／`taper.yaml`／`zones.yaml` 共 28 條引用，指向 20 筆「章節代號」或「PMID 字串」型登錄（`src.ch8`、`src.pmid-12840640-a` 這類）。同一本書被登錄了 17 次；讀者看到的 `source` 欄位就是「Ch8」「Ch11 Table 11.2」這種對外無意義的字串，其中一條甚至外洩了本庫內部檔名 `zones.yaml`。全部改指 `src.bompa-buzzichelli-2019`，display 改寫成人看得懂的形式（「Bompa & Buzzichelli 2019，第 8 章表 8.2」）。

**最有價值的一筆是 detraining 表**：整張表原本掛在 Mujika & Padilla 2000 一篇下。**去讀本機書本語料**（`C:/claudehome/resources/books/Periodization__Theory_and_Methodology_of_Training/`）的第 8 章正文才發現，四個 VO2max 數字分屬 Viru 1995／Coyle 1984／Mujika Part I／Mujika Part II 四個來源，肌力功率數字出自 Izquierdo 2007。五篇原始文獻連同 Mujika & Padilla 2003、Bosquet 2007 全部逐一查證後新登錄（7 筆，全部有條目引用，W008 未動）。**誠實的限制**：Mujika & Padilla 2000 兩篇的摘要裡沒有那些百分比，數字只在全文，這點寫進了登錄的 `notes` 而不是含混帶過。

**本機書本語料是一等驗證來源**，這輪是它第一次決定性地推翻既有歸因。使用要點記在此：`00_Title_Page.md`／`01_Copyright.md` 給版次與 ISBN；`NN_Chapter_N.md` **只有參考文獻列表**，正文在 `NN_Summary_of_Major_Concepts.md`（第 8 章正文＝`14_...`）；表格不在擷取出的 markdown 裡。

**兩條可重用的操作紀律（都是本輪踩到才學到的）**：

1. **repoint 腳本的字串替換必須由長到短排序，並用 regex 邊界。** 新 id 可能把舊 id 當子字串包住——`src.nicol-2022-b` 是新 id `src.nicol-2022-breaststroke-systematic-review` 的前綴，直接 `replace` 造出了 `...reviewreaststroke-systematic-review` 這種爛 id。正確寫法：`re.sub(r'(?<![\w.-])' + re.escape(oid) + r'(?![\w-])', NEW, s)`，並 `sorted(OLD_IDS, key=len, reverse=True)`，每一步 `assert count == n`。
2. **YAML 的 `>-` folded scalar 內絕不可按固定字元寬度斷行。** 它以空格接合各行，會把英文單字從中間切開（`Met`／`hodology`）。**而且 YAML 照樣 parse 得過，驗證器不會叫**——只能靠寫完回頭看。長 `notes` 一律寫成單行雙引號字串。

**建議下一步**：這條軸的下一族有兩個候選，優先做後者——`_sources.yaml` 還有 **25 筆 `src.pmid-*`**（本輪只解掉 3 筆，是同一種「機器鍵當 id」的反模式）；以及 **`src.the-race-club`（19 條引用，剩下最大的單一模糊登錄）**、`src.usms`（15）／`src.u-s-masters-swimming`（6，疑似重複）、`src.swim-like-a-fish-2025`（4）、`src.race-club-pdm-data`（4）與兩筆複合登錄（`src.bompa-buzzichelli-6th-ed-issurin-2008-2010-2`、`src.bompa-ch5-ch11-mcardle-exercise-physiology-s`）。

### ✅ **W023 與 W024 雙雙歸零。八章心理草稿的自證來源全部換成真文獻，過程中抓出三十餘筆草稿識別碼錯誤——這才是這條軸的實際產出**

**這條軸做完了。** `Research/心理/01`–`08` 八章逐章審計，把 `_sources.yaml` 裡 `display` 是本專案自己草稿路徑的登錄（W023，自己引自己＝自證，而且那串路徑會原樣印在讀者的「來源」欄）全部換掉，最後兩章（07 心流／08 心理感知生理交互）於本輪收尾。

| 指標 | 起點 | 現在 |
|---|---|---|
| W023 自證來源 | 26 | **0** |
| W024 機器鍵外洩散文 | 23 | **0** |
| W008 孤兒來源 | 3 | 3（全程持平） |
| ERROR | 0 | 0 |
| 總 WARN | 193 | **144** |
| `_sources.yaml` 筆數 | 676 | 717 |
| `retracted` 墓碑 | 69 | 95 |

**真正的產出不是 WARN 數字，是校正。** 逐節回原文用 PubMed esummary／Crossref／OpenLibrary 解析每一個識別碼後，八章草稿累計抓出**三十餘筆歸因錯誤**，第 07、08 兩章就佔 14 筆（逐條指名寫在 `72466b8`、`243d06f`、`9f78fda` 三個 commit message 裡，不在此重複）。錯誤的形態高度一致，值得記住：

- **DOI 解析到完全不同的論文是最強的診斷訊號**——這一輪出現 5 次。Swann 2017 的 DOI 指向 Ryba 的文化運動心理學；Flow-Clutch Scale 的 DOI 指向 Dineen 的自我調節效能 RCT；焦慮 EMG 的 DOI 指向 Pixa 的 HD-tDCS 研究；Olstad 蛙式的 DOI 指向 Dos'Santos 的等長中大腿拉。**不要相信草稿自帶的 DOI／PMID，一律重解析。**
- **作者名可以是憑空的**。第 08 章的焦慮 EMG 一節寫「Barreto et al. (2017)」，真正那篇的作者群是 Langlet／Hainaut／Bolmont——**Barreto 這個名字不在作者列表裡的任何位置**。DOI 錯與作者名錯同時發生，兩者互相「佐證」，單看任一項都不覺得可疑。
- **數字會脫離來源獨立漂流**。injuries 的棘阿米巴角膜炎「全球年發生率 23,561 例（2.9/百萬）」掛在一篇 Cureus 敘事綜述下，而那篇摘要**一個數字都沒有**；真正的統合分析（Aiello 2025, Ophthalmology）給的是每百萬 2.34 眼、2023 年基準 12,953 眼。數字與出處都要各自查。

**方法上可重用的兩件事**：

1. **不登錄沒有條目引用的來源。** 查證途中一定會撈到相關但用不到的文獻（本輪跳過了 Lee-Shi & Ley 2022、Loehr、Jackson & Marsh 1996、Marcora 的 brain endurance training 等）。登錄它們會立刻製造 W008 孤兒——W008 全程守在 3 就是靠這條紀律。
2. **誠實的限制寫進 `notes`，不寫進 commit 就沒了。** 例：Pageaux 2014 其實是 2 頁 letter 不是綜述（notes 註明不當系統性證據）；Harris 2021 的統合分析**反對而非支持**「練心流以提升成績」；Noakes 1997 是講座不是實驗，canonical 把 Marcora 與 Noakes 並陳、不宣告誰贏；Paciorek & Skora 的迷走神經刺激外推到呼吸 drill 屬過度延伸。這些是下一個人接手時唯一能看到的判斷依據。

**建議下一步**：這條軸沒有殘留待辦。**不要**去清 W022（15 筆，全在 `l-indicators.yaml`，理由見下一段，是刻意保留）。仍有實料的方向有兩條——

- **內容缺口（本輪查證途中浮現）**：OPTIMAL theory（Wulf & Lewthwaite 2016, *Psychon Bull Rev*, DOI 10.3758/s13423-015-0999-9）橫跨注意力焦點與動機兩章，Vortex 目前兩章都沒有接到它。這是**內容工作不是登錄工作**，開工前先讀 `KNOWLEDGE_MAP.md` 的 psychology 章確認沒有近似條目。
- **模糊登錄的殘餘族群**：`src.the-race-club`（機構層，1 條追不到）、`src.swim-like-a-fish-2025`（4 條引用）、`src.ch8`（display 就是「Ch8」，4 條引用）、`src.usms`／`src.u-s-masters-swimming`（疑似重複）、`src.race-club-pdm-data`、`src.nicol-2022-c`（**21 條引用、無任何 identifier**，是剩下最大的一筆）、`fundamentals-of-fast-swimming-*` 重複族。方法沿用「把它掛的每一條主張拿去原文找」，見下方 The Race Club 那兩輪的紀錄。

### 🟡 **W022：evidence 的 `text` 就是它自己的來源名稱。15 筆，全在 `l-indicators.yaml`**

`{certainty: 🟡, text: Mason 1992, source: Mason 1992, source_ids: [src.mason-1992-a]}`——這條宣告的是「有 Mason 1992 這篇」，不是「Mason 1992 顯示了什麼」。前者 `source_ids` 已經記了，證據列的作用是後者。**W021 抓不到**：`text` 非空，所以「區塊有內容欄位」成立，只是那個內容的資訊量是零。兩條規則問的是不同問題——W021 問「有沒有欄位」，W022 問「欄位裡是不是只有來源名」。

15 筆全部集中在 `l-indicators.yaml`，是該檔 `evidence` 欄位的系統性寫法（當成裸來源清單用）：`free.L2.kick`／`free.L4.roll-coupling`／`free.L5.serratus`／`back.L2.up-kick`／`back.L3.pull`／`back.L4.roll-stability`／`back.L5.roll-invariant`／`fly.L2.kick`／`fly.L3.undulation-integration`／`fly.L4.outsweep`／`fly.L5.two-kick-differentiation`（2 筆）／`breast.L4.undulation`／`breast.L5.undulation-stability`（2 筆）。

**不是線上缺陷**：`vortex-levels.html` 根本沒有渲染 `evidence`，這 15 筆讀者看不到（動手前先開了 layout 確認，不是用推的）。

**刻意不批量補**：要寫出「這篇顯示了什麼」得逐篇讀 15 個來源；從來源名稱反推內容正是專案規則點名的幻覺路徑（「人名歸因是高風險幻覺區」）。現在規則會叫，防止這個寫法擴散到別的檔；補內容留成研究工作。

總 WARN 因此從 129 變 **144**。

### ✅ **「The Race Club + 器材名」那一族模糊登錄全部清掉，順帶抓到一個錯的秒數和兩組查不到出處的數字**

拆完機構層之後，同一個 repo 裡還有一整族長得一樣的東西：`velocity-meter-a`／`velocity-meter-b`／
`vm-a`／`vm-b`／`velocity-meter-pressure-meter`，五個登錄的 display 都是「機構名 + 量測器材名」。
**這種字串定位不到任何一篇**——velocity meter 是 The Race Club 幾十篇文章共用的器材，寫「The Race
Club VM 量測資料」等於沒寫。逐條回原文查證後全部改指單篇，五個登錄改 `retracted` 墓碑
（不刪除，因為要擋同型字串再長回來），**W008 維持 3**。

查證過程抓到三件原本看不到的事：

1. **一個來源在替它沒說過的模型背書**。`udk.tech.17` 的 mechanism 講「流線滑行／UDK／水面自由式
   三條淨力—速度曲線的交點就是切換速度」，掛了 Takeda 2026 + Race Club 兩個來源。回讀 Race Club
   原文，**該文從頭到尾沒有談 force–velocity curve 或 crossover speed**，它只做了「立刻起踢比滑行快
   0.1／0.18 秒」的計時對照。移除，只留 Takeda。
2. **一個線上的錯誤秒數**。`starts-turns.tech.43` 的 observation_basis 寫「抬頭比低頭遠 0.32 m 且
   12 m 快 0.12 秒」。原文（Improving Your Starts: Head Lift）的表格是 5.41 vs 5.56，差 **0.15 秒**，
   內文也寫 .15。距離值 2.96／2.64 相符，秒數錯。已更正。
   （另記一筆：原文表格差值是 0.32 m，內文卻寫「.28 meters（11%）」，**原文自身不一致**。
   本專案採表格值並把這件事寫進登錄，不替原文選一個。）
3. **兩組人名 + 小數點的數字，公開頁面一個字都查不到**。同條的 Niko Obrovac（大圓 vs 小圓：
   peak acceleration 30.14 vs 19.09 m/s²）與 Isabella Arcila（圓背 vs 平背：23.46 vs 22.48）。
   站上談**同一個對照**的公開文章換的是**另一位選手** Zane Grothe（快 2%／0.1 秒），Obrovac 和
   Arcila 都不在裡面。**沒有證據說這些數字是錯的**（可能出自 Hall & Murphy 那本書或會員牆後），
   但「人名 + 小數點 + 無出處」正是本專案 CLAUDE.md 點名的高風險組合。
   處置：降 🔴 保留、不刪除、不拿它支撐建議，`caveat` 寫明查了什麼、找到的是什麼；
   `practical_implication` 裡依賴 Arcila 的「背要圓不要平（5%／3%）」那句撤掉。

新增 4 個 verified 單篇登錄：`starts-head-lift`、`start-arm-swing`、`sensors-update`、
`freestyle-kick-knee-bend`（既有，接手 vm-a 的引用）。

**這一輪的方法可以重用**：模糊來源字串不是靠「看起來像不像文獻」判斷的，是靠**把它掛的每一條主張
拿去原文找**。找得到就改指單篇，找不到就把「查了什麼、為什麼沒有」寫進登錄——後者才是這輪真正的
產出，因為它讓下一個人不用重跑同樣的搜尋。

驗證：0 ERROR，W008 = 3，總 WARN 144（無新增缺陷）。

### ✅ **機構層 `src.the-race-club` 剩下的 4 條，追回 3 條到單篇；第 4 條確認追不到，寫進登錄不補造**

上一輪把 `src.the-race-club` 拆成不帶 identifier 的機構層登錄後，還有 4 條主張掛在上面。這輪逐條回原文查證：

| 條目 | 主張 | 結果 |
|---|---|---|
| `free.err18` | 換氣時一邊護目鏡留在水裡 | → `src.the-race-club-3-breathing-tips`（2018 專欄） |
| `udk.err8` | 流線滑行速度掉很快、彎膝減速量與時間點無關 | → `src.the-race-club-turn-when-to-start-dolphin-kick` |
| `udk.err9` | 多數選手踢腿速度低於游泳速度 | → `src.the-race-club-flip-turn-kick-count` |
| `breast.tech.15` | 每度髖旋轉推進 +5% | **追不到**，維持掛機構層 |

**順手併掉一個模糊字串**：`udk.err8` 上方那條 Aaron Greenberg 的 0.1／0.18 秒實測，原本掛
`src.the-race-club-velocity-meter-b`（display 是「機構名 + 器材名」，定位不到任何一篇）。查證時發現
它和 `udk.err8` 那兩句根本是**同一篇文章的相鄰段落**，一併改指同一個新登錄。`velocity-meter-b`
改成 `retracted` 墓碑——不是刪除，因為 velocity-meter-a／vm-a／vm-b 還有一整批同型模糊字串，
墓碑是用來擋這個方向再長回來的。**W008 因此維持 3，沒有因為孤兒登錄變 4。**

**追不到就說追不到**：breast.tech.15 的 5% 數字，站上唯一談蛙式髖旋轉的公開文章
（Building Better Breaststroke Tools: Hip Internal Rotation）正文在會員牆後，公開段落沒有這個數字，
換三組關鍵字也沒有。該條已有 `observation_basis`，維持 🟠 掛機構層。登錄的 notes 直接寫下
「查了什麼、為什麼查不到」，下一個人不必重跑一次同樣的搜尋。

**順帶消掉一個自我懷疑**：上一輪把 udk.tech.9 的膝屈曲從 30–40° 更正成 55–75°，這輪搜尋時
跳出另一篇說「膝彎超過 60 度」是問題寫法，一度看起來像我改錯。回讀原文確認：那篇講的是踝活動度
不足時的代償，而 Getting the Freestyle Kick Right 明講 “freestyle **and dolphin kick**” 共用
55–75° 這個區間——海豚踢條目引它成立，上一輪的更正不需要再更正。已寫進該登錄的 notes。

驗證：0 ERROR，W008 = 3，總 WARN 144（與上一輪同，本輪沒有新增缺陷）。

### ✅ **一個 URL 替 6 條無關主張背書，順帶查出一個線上的錯誤角度（30–40° → 55–75°）**

`src.the-race-club` 的 display 是「The Race Club」（機構名），identifier 卻是**單篇文章** URL（自由式入水常見錯誤）。它被 9 個區塊引用，其中只有 3 條真的在講入水手型；另外 6 條是海豚踢膝屈曲、滑行減速、水下距離、蛙式髖旋轉、護目鏡換氣指標——**那個 URL 支撐不了任何一條**，但因為登錄看起來「有 identifier」，這 6 條在資料上長得像已查證。機構名 + 單篇 URL 的組合是最糟的：機構名讓它可以被任何主張引用，URL 讓它看起來有出處。

查證時撞到更嚴重的東西：**`udk.tech.9` 寫「最優膝屈曲約 30–40°」，與它自己掛的來源相反。** 回讀 The Race Club 原文（*Getting the Freestyle Kick Right*），寫的是理想範圍 **55–75°**，且明講「低於 55° 無法在下踢產生足夠推進」。也就是說這條不只數字錯，方向還錯——它把讀者往「推進不足」那邊推。30–40° 追不到任何來源（另查了 UDK 運動學文獻也沒有支持）。該數字原本還標 🟢（近期文獻），但 theraceclub.com 的 aqua_note 是教練專欄不是文獻，一併改 🟠。更正寫在條目的 `caveat` 裡，沒有靜默改掉。

拆法：
- `src.the-race-club-freestyle-hand-entry`（原 URL，verified）→ free.err6、free.err7 ×2。這兩條本來就在 block 裡帶著同一個 `url:` 欄位，是唯一名副其實的使用者。
- `src.the-race-club-dolphin-kick-deceleration`（*More on the Dolphin Kick*，verified）→ udk.err2、udk.tech.9 的減速那條。**讀原文確認過該文沒談滑行速度衰減、也沒談延長水下距離划不划算**，所以 udk.err8／udk.err9 刻意不掛這篇。
- `src.the-race-club-freestyle-kick-knee-bend`（*Getting the Freestyle Kick Right*，verified）→ udk.tech.9 的角度那條。
- `src.the-race-club` 留機構層、**刻意不帶 identifier**，剩下 4 條（free.err18、udk.err8、udk.err9、breast.tech.15）掛在這裡等逐條回原文脈絡重建。

**下次做這類事的教訓**：機構層登錄不要掛單篇 identifier——寧可沒有 identifier（誠實地不可查證），也不要有一個錯的（看起來可查證）。前者會被 S3c 掃到，後者不會。

### ✅ **「教練觀測」被登錄成來源，同時騙過讀者與驗證器。已撤下（E014／E015）**

`_sources.yaml` 裡有兩筆登錄，內容就是觀察行為本身：`src.coach-observation`（display 只有「教練觀測」四個字，被引用 4 處）與 `src.2024-2025`（「教練觀測 2024–2025」，2 處）。兩層傷害：

1. **讀者那端**：它長得像引用，點進去沒有作者、沒有機構、沒有可回溯的對象。這正是專案規則說的「顯示名稱或『文獻／教練觀測』等級不能代替來源」。
2. **驗證器那端（比較嚴重，因為它 fail-open）**：W011 規定「🟠 必須寫 `observation_basis`」，但它有一個逃生口 `if has_source_info(block): continue`（原意是「已經引了 Race Club 的影像觀察 → 依據可追」）。這兩筆登錄剛好滿足那個逃生口——於是「你必須交代觀察基礎」被一個**內容就是「教練觀測」的登錄**擋掉。循環自證：用「我觀察到的」證明「我交代了觀察基礎」。三個 `teaching-errors` 區塊就是這樣一直維持 W011 綠燈。

處理：6 處引用全部改寫成真的 `observation_basis`（誰觀察／族群／外推邊界）。觀察者一律不編造——本檔沒記錄就寫「本檔沒有記錄觀察者」；外推邊界老實分開「畫面看得出來的」與「對它做的解釋」（例：踢腿拍數數得出來，「六拍製造不必要腿部疲勞」是解釋，沒有代謝或肌電量測）。

**用墓碑不用刪除**。原本直接把兩筆刪掉，後來發現專案自己已有 `retracted` 墓碑機制，用途正是「擋住同一筆被重新登錄」——刪掉等於允許它靜默長回來。改成轉墓碑（W008 不受影響，仍是 3）。

順帶修掉一個**墓碑機制自己的 fail-open**：墓碑仍留在 `_sources.yaml` 裡，所以它**仍在 E005 的合法集合中**，引用一筆已判定不可引用的來源會完全靜默。現在 E015 擋。查了一遍現行資料，實際以 `source_ids` 引用墓碑的區塊是 **0**——注意先前用純文字 grep 掃出 1 筆（`breaststrokers-knee.yaml:89` 的 `src.swimmers-knee-epidemiology-sr`），那是**寫在 `flags.pending_verification` 散文裡的說明**，不是引用；而且 `sync_vortex.py` 會整段剝掉 `pending_verification`，線上實測該 slug 出現 0 次。**掃引用要走 parsed `source_ids`，不要 grep 原文。**

另外補掉一個機器鍵外洩：`technical-analysis.yaml` 的 `fly.tech.30` 把 `src.2024-2025` 寫進了 `observation_basis` 散文，而 `observation_basis` 在 `public` 底下是會上線的。

**三條規則都實測過會叫**（延續 W021 那次的教訓，「0 筆」也可能是「規則沒接上」）：E014 塞一筆 `教練觀測 2019–2021` → 1 筆；E015 把某條 `source_ids` 指向現有墓碑 → 1 筆；W011 逃生口把其中一個區塊還原成舊寫法（`source: 教練觀測`、無 `observation_basis`）→ W011 從 0 變 1。全部驗完即還原，`git diff` 確認 `injuries.yaml` 回到 0 行差異。

E014 判準是**整串相等**（扣掉年份與標點後）：「教練觀測 2024–2025」算，`Aaron Peirsol / Ryan Murphy 水下影像分析（教練觀測）` 不算——後者指名了被觀察的對象與媒材，回得去。全庫掃過只有這一筆帶括號的，不誤傷。

`validate.py` 原本**沒有 module 層的 `import re`**（只有函式內局部 import），這次一併補上。

### ✅ **W021：標了 certainty 卻沒有任何內容欄位。現行資料 0 筆，這條是純攔截用**

「有標題沒內容」在 my-site 那側是 layout 把標籤綁在**區塊存在**上而不是綁在會印出來的欄位上（已修四處）。同一個根因在 canonical 這側長成另一個樣子：**證據標記還在，內容不見了**。真實案例是 `beece5a`——刪一個多行 `text:` 鍵時只刪了鍵和第一行，續行被下一個鍵吸收，一次弄壞 20 條 `physical_reason`，因為證據欄位完好所以看起來完全正常，撐到四個月後才被肉眼發現。

判定用**中繼欄位黑名單**不用內容鍵白名單：內容鍵在各網域名字都不一樣（`text`／`prevalence`／`summary`／`one_line`／`data`／`description`…），白名單一定會漏；中繼欄位（certainty、evidence_grade、source_ids、caveat、tags…）是有限且穩定的。`caveat` 歸中繼——它談的是這筆資料可不可信，不是這筆資料在講什麼。

**已實測會叫**：塞一個只剩 `certainty + evidence_grade + caveat` 的探針檔進 `canonical/`，validate 回報 1 筆後移除。第一次探針取名 `_w021probe.yaml` 沒被抓到，因為 `is_excluded()` 會排除底線開頭的 meta 檔——**驗新規則時檔名不要用底線開頭**，不然會把「規則沒生效」誤判成「資料很乾淨」。

### ✅ **讀者看得到 13 處機器鍵（source_id slug、schema 欄位名）。改在 drafts/ 不是 injuries.yaml**

線上稽核抓到 10 處未渲染的 markdown 反引號，全部是同一類問題：**內部機器鍵寫進了面向讀者的散文**。來源健檢紀錄本身是有價值的內容（解釋某個數字為什麼被撤除），但它用 source_id 的 slug 稱呼文獻——讀者看到的是一串 `src.` 開頭的 slug，不是「Akkurt et al. 2017」。另有一處把 schema 欄位名（`fatal_acute: true`）當成論述用語，和一個早已不存在的內部檔案路徑 `Technica/自由式水感框架.md`。一律改成人看得懂的指稱，結論與語意完全不動。

**動手前先確認要改哪一份檔**：`canonical/health/injuries.yaml` **是產出物，不是來源**。`tools/build_injuries.py` 從 `canonical/health/drafts/*.yaml` 提升生成，檔頭自己寫著「Promoted artifact……勿手改，改 drafts/ 後重跑」；`validate.py` 也把 `drafts/` 排除在 E002 重複 ID 檢查外。所以 13 處改在 12 個 drafts 檔（12 處 `caveat` + 1 處 `prevalence`），再重跑 `build_injuries.py`。

**重生後 `injuries.yaml` 的 diff 恰好 10 行對 10 行**——這是刻意去核對的：產出物重生最怕夾帶無關改動（欄位順序、引號風格、時間戳），diff 行數與預期改動數一致才能確定沒有。

### ✅ **`water-sense-levels.yaml` 的破折號是 pandoc 轉檔殘留，讀者看到的是 `耳朵入水------這些訊號`。91 + 64 處已還原**

這份檔是從 Word／pandoc 轉來的：em dash 落地成**六個半形連字號**，數字區間落地成兩個。線上實測 **82 處出現在讀者看得到的正文裡**（水感發展地圖 37、仰式頁 25、查資料頁 20）。

- `------` → `——`：91 處，**全部**在散文中間，沒有例外。
- `--` → `–`：64 處，左右**全部**是數字或 `L`（`57--67秒`、`L2--L4`）。

**兩種樣式各自一致是先做完 pattern 盤點才敢批次取代的**：先按 `(前一字, 連字號串, 後一字)` 分組數過，確認只有 `--` 與 `------` 兩種長度、且用途不重疊，才動手。取代式左側用 `(?<=[^\s-])` 排除 `# ----` 這種註解分隔線（本檔剛好沒有，但其他檔有 23 條，之後要對別的檔動手時這條 lookbehind 不能拿掉）。

**全庫只有這一份檔中鏢**（`canonical/` + `Drills/` 全掃）。其他檔的破折號本來就是 `——`。

### ✅ **canonical 的 `>-` 折行在網站上變成 1995 個句中空格。修在 my-site 的 sync 層，canonical 的寫法不用改——但要知道界線在哪**

YAML 規範把摺疊純量（`>-`）的每個折點接成一個空白，那是為空白分詞的語言訂的規則。中文沒有詞間空白，所以**canonical 每一次為了可讀而折行，讀者就會在句子中間看到一個空格**：線上 `psychology-read` 單頁 848 處、`database` 頁 1244 處，全庫 1995 處。

**已在 my-site 的 `sync_vortex.py` 接掉**（新增 `dump_yaml()`，13 個輸出點全走它），**canonical 這邊不用改、也不要改**——折行是為了讓 YAML 好讀好 diff，空白是序列化副產物。這跟上一輪那條 `|-` 規則不衝突，兩者管的是不同東西，別混：

- **內容自己有行結構（列點、需要保留的換行）→ 必須 `|-`**。`>-` 會把換行折掉，結構在 layout 拿到字串之前就不存在了，那是**資料層的破壞**，下游救不回來。
- **內容本來就是一整段、只是在檔案裡折行 → `>-` 可以留**。那只是**呈現層的雜訊**，sync 層接得掉。

**已補上（2026-09-05）**：`indices/*.json` 與 `KNOWLEDGE_MAP.md` 是 canonical 這側自己產的、沒經過 sync，同一套接合規則已抽成 `tools/textfold.py`，兩個 builder 各自在**唯一的寫檔點**套用。

> **錯誤更正**：上一段把這件事寫成「仍帶著折行空白」，語氣像是一片都是——**錯**。實際套上去只改了 **2 處**（都在 `content_index.json` 的 `l-indicators` 標題），`KNOWLEDGE_MAP.md` **0 處**。原因是這兩個產出物存的多半是 id、標題、標籤，不是整段散文，折點本來就少。修法留著是為了結構上關掉這個洞（往後新增欄位不會再漏），不是因為當時真的壞了 1995 處——那個數字是**網站**的，不是這裡的。

**沒有一起接掉的**：`。 L4`、`IVV （週期` 這種「中文標點 + 空白 + 英數」目前留著（產出物裡 3 處）。規則跟 my-site 的 `sync_vortex.py` 保持一致，兩邊都只認「空白兩側都是中文」——中文夾英文本來就該留空白（`泳鏡平衡 drill`），放寬字元集會把作者有意的排版一起吃掉。要動就兩邊一起動。

### ✅ **`fly.tech.23`（四式疲勞崩潰對比）四項主張裡有三項跟它自己要總結的 🟢 條目互相矛盾。已重寫，並補上 `evidence_from` 讓矛盾在下次能被機器擋住**

這是一條 🔵、無來源的跨式對比表，職責是總結四式各自的崩潰序列。但逐條比對它引用的四個來源條目，**四項裡三項寫反了**：

| | `fly.tech.23` 原本寫的 | 來源條目實際寫的 |
|---|---|---|
| 自由式 | EVF 崩潰是首環 | **SL 先掉**，泳者本能提高 SR 補速度感把問題蓋掉；EVF 排第三（`free.tech.24`） |
| 仰式 | 旋轉幅度縮小 | **髖旋轉增加、肩旋轉維持**——代償本身就是首環的可見形式（`back.tech.24`） |
| 蛙式 | 手腳銜接時機失準 | **insweep 腳速下降**（推進力直接損失），提早划手是接著才發生的（`breast.tech.27`） |
| 蝶式 | 第二踢力量下降 | 一致（`fly.tech.22`） |

三項都不是措辭差異，是**把序列中後段的環節說成首環**，而且方向相反（仰式尤其：原文說「縮小」，來源說的是「增加」）。這種錯誤在教學上直接誤導觀察端——盯錯指標會在真正的首環已經失守之後才察覺。

**重寫後四項全部改對，並且明確寫出「EVF 崩潰在自由式排第三、蝶式排第四，是兩式共同的中後段環節，不是任何一式的首環」**，把原本的錯誤反過來當成一條要防的誤讀。`practical_implication` 同步改成四式各盯各的指標，仰式那條特別標「**不是**肩旋轉是否縮小」。

**兩個結構性改動比內容改動更重要**：

- **補 `evidence_from: [free.tech.24, back.tech.24, breast.tech.27, fly.tech.22]`**。原本這條是 🔵 無來源，證據靠四個子條目承擔卻沒有任何機器可讀的宣告，所以「總結跟被總結的內容矛盾」沒有任何一層會發現。宣告之後 E011 會檢查可解析性，下次改動子條目時這條的依賴關係是看得見的。
- **補 `also_strokes: [free, back, breast]`**。一條四式對比原本只掛在 `stroke: fly` 上，等於**只有蝶式頁的讀者看得到**，其他三式的讀者永遠遇不到它。`also_strokes` 之前只用在 `category: joint`，但 `vortex-stroke.html` 的 `$techs` 累積邏輯（line 18）只看 `.stroke`／`.also_strokes`、不看 category，「跨式通則」chip 也是自動掛的，所以不需要改 layout 就會出現在四式頁。

**同時把 `vortex-stroke.html` 技術卡的 `.summary` 從 `<p>` 直印改成 `richblock.html`**：多數 summary 是單句、輸出跟舊版一模一樣，但這種對比型條目的摘要本身就是四條並列，需要列點結構。

### ✅ **20 條誤區的「物理原因」在網站上是空的——不是渲染 bug，是 `beece5a` 那次補 `observation_basis` 時把 `text:` 一起刪掉了。已逐筆從 `beece5a^` 還原**

線上頁面印出 `<span class=vx-label>物理原因 🟠</span><p></p>`：一個有標題、底下什麼都沒有的區塊。查 canonical，**20 條 `teaching-errors.yaml` 條目的 `physical_reason` 只剩 `certainty` 與 `observation_basis`，`text` 整個不見了**（`free.err3`、`free.err9`、`back.err3/6/9/11/12/15/17`、`breast.err3/9/13/14/16/17`、`fly.err15/16`、`udk.err10`、`starts-turns.err10/13`）。

**根因是 commit `beece5a`（「W011 63 → 42：teaching-errors 21 筆補 observation_basis」）的一個機械性編輯錯誤，20 條全是同一個模式**：那次編輯要把 `text: >-` 換成 `observation_basis: >-`，結果**只刪掉了 `text:` 鍵和它的第一行內容**，第二行以後的續行留在原地，被新插入的 `observation_basis` 收編成尾巴。所以損壞同時是兩面的——`text` 消失，而 `observation_basis` 末尾多出一截不屬於它的殘句。以 `free.err3` 為例，`observation_basis` 結尾掛著「離身體應更寬。用這個 drill 的感覺直接對應到正式游泳，反而是錯誤的遷移。」，讀起來像外推邊界寫到一半跳題。

**還原方式是機械比對不是重寫**：從 `beece5a^` 取出舊檔，逐條抓回 `physical_reason.text` 的原始行，並驗證「舊 text 的第 2 行以後」逐字等於「現行 `observation_basis` 的末 k 行」——**20 筆全部精確吻合**，確認損壞模式單一、內容可完整回復，沒有任何一筆需要我補寫。接著把殘尾從 `observation_basis` 移除、把 `text` 插回 `certainty` 之後。修完全庫 102 個 `physical_reason` 區塊 **0 個空 text**。

**同時在呈現層加了防線**（`vortex-stroke.html` 與 `vortex-database.html`）：標題改成綁在 `.text` 上，不綁在區塊存在上。原本 `{{ with .physical_reason }}` 只要區塊在就印標題，`observation_basis` 是給維護者看的證據基礎、不對外輸出，於是「有區塊但無內容」直接變成讀者眼中的內容漏失。

**這件事的教訓不在這 20 筆，在偵測方式**：這是 2026-05 的損壞，撐到 2026-09 才被發現，而且是靠肉眼看線上頁面看到的，不是靠檢查抓到的。`validate.py` 現有規則檢查的是「有沒有來源」「標記合不合法」，**沒有任何一條檢查「宣告了 certainty 的區塊有沒有實際內容」**。同一類的空殼在別的鍵底下同樣不會被擋。值得加一條「區塊有 `certainty` 就必須有非空的內容鍵」的檢查——注意內容鍵逐檔不同（`text` / `prevalence` / `summary` / `one_line` / `data` 都出現過），寫成硬編 `text` 會製造一整排誤判。

### ⚠️ **本機 `hugo` 建置不能用來驗證列點與分段結構——`core.autocrlf=true` 會讓它跟線上結果不一樣**

追一個「每個列點各自包一個 `<ul>`」的疑似 layout bug 時，發現 template 是對的，錯的是本機環境。`data/vortex/*.yaml` 的**工作目錄副本是 CRLF**（4032 個 CRLF、0 個純 LF），**committed blob 是 LF**（0 CRLF、3996 LF）——`core.autocrlf=true` 造成的。而 **Hugo 的 YAML 解析器把引號純量裡的 `\r` 和 `\n` 當成兩個獨立換行**，k 個折行會變成 2k−1 個換行而不是 k−1 個，於是每個列點之間都多出一個空行、被 `richblock.html` 正確地判成「段落結束」而各自封一個 `<ul>`。CI 在 Linux 上讀 LF，輸出是正確的單一 `<ul>`（抓線上蛙式頁確認過，HTTP 200）。

**通則：凡是與換行、分段、列點有關的呈現驗收，一律以線上頁面為準，本機建置只能用來看有沒有 build error。**

### ✅ **canonical 散文的 `**粗體**` 標記在網站上全部原樣印給讀者看，690 個；已修完上線。連帶抓出 16 個欄位的列點被壓成一整段，其中 2 個是 YAML 純量寫法造成的資料層破壞（已在 canonical 修）**

canonical 的散文欄位一直用 `**粗體**` 做句內強調，這在資料層是對的——它是純文字欄位的既有慣例，不是誰寫錯。**問題出在呈現層從來沒有人轉換它**：my-site 的 vortex layout 全部用 `{{ . }}` 直印，於是讀者看到的是「\*\*核心原則\*\*：感覺先於效果」這種帶星號的句子。實測範圍：**11 個頁面、690 個字面標記、697 個粗體區間、橫跨 93 個 canonical 鍵**。不是零星漏網，是整條呈現路徑缺一個轉換。

**已修（my-site commit `486ac7c` + `d37c81d`，CI 綠、線上實測 0 個字面標記）**，兩件事要記給 canonical 端：

- **沒有用 `markdownify`**，改寫共用 partial（行內 `rich.html`／區塊 `richblock.html`）只認 `**粗體**` 一種標記，先 `htmlEscape` 再換。理由有二：① **這些欄位不是 markdown 文件**，丟給 Goldmark 會讓 `1.`／`#`／`---`／`_` 被重新解讀，等於憑空改寫 canonical 內容；② **Goldmark 對 CJK 的 `**` 閉合本身就有 bug**（右側前一字是全形標點、後一字是 CJK 時判定失敗），拿它來修這個 bug 修不掉。
- **兩處真正該在來源修的已在來源修**：`my-site` 的 `content/vortex/technica/freestyle-water-sense.md` 與 `data/temperament/frameworks.yaml` 各有一句踩中上述 Goldmark CJK bug，照紀律把冒號／括號移到粗體外面，**不在 layout 補救**。

**驗收截圖翻出第二層問題**：16 個 canonical 欄位（`correct_concept`／`mechanism.text`／`practical_implication`／L 級的 `four_problems` 等四個區塊）內嵌了 `- ` 列點，被印成一整段，讀者看到的是句子中間插著孤立的破折號。逐筆掃過 canonical，**根因分兩類、修在兩層**：

- **14 筆換行完好**，純粹是呈現層沒處理區塊結構 → 新增 `richblock.html`（在粗體規則上多認空行分段與行首 `- `，自帶 `<p>`／`<ul>`）。呼叫端的 `<p class="vx-correct">` 一併改成 `<div>`，否則 `<ul>` 巢在 `<p>` 裡是非法結構（線上實測 `badnest=0`）。
- **2 筆的換行在 YAML 解析階段就被吃掉**——`canonical/instructional/teaching-errors.yaml` 的兩處 `correct_concept`（回臂高度、蛙式風格）用了折疊純量 `>-`，**`>-` 會把換行折成空白**，列點結構在 layout 拿到字串之前就已經不存在，改 layout 救不回來。**已改成 `|-`，並用空行圍住列點區塊。**

**這是 canonical 端要長期記住的一條規則**：**散文欄位只要內含列點或需要保留換行，純量寫法一律用 `|-` 不用 `>-`**。`>-` 只適合「原本就是一整段、單純在檔案裡折行好讀」的欄位；一旦內容自己有行結構，`>-` 就是**無聲的資料破壞**——它不報錯，只讓下游看起來像渲染 bug，實際上資料早就壞了。目前全庫只有這 2 筆踩到，下次加散文欄位時值得順手 grep 一次 `>-`。

### ▶️ **`action_status` 升級軸開工：真正的候選是 4 筆不是 51 筆，逐筆查完文獻後 0 筆可升**。實質改動 1 筆（把「還沒去找的文獻」改寫成「這份文獻不存在」）。0 ERROR、235 tests + 8 subtests OK、W003 仍 126、W020 仍 0

**錯誤 33（本輪開工盤點當場抓到，是我上一輪寫進本檔的框架錯誤）：上一版把下一步寫成「A（`action_status` 升級，51 筆 demand 缺 `measurement_conditions`，是查文獻的工作）」——數字對，但當成工作佇列是錯的。** 51 只套了 W020 的 (b)（缺 `measurement_conditions`），沒有同時套 (a)（`ready` ⟹ `claim_status: supported`）。兩條都是**必要條件**，真正的候選是交集。實際跑交叉表：

| | 有 `measurement_conditions` | 無 |
|---|---|---|
| `supported`（可過 (a)） | **0** | **4** |
| `partially-supported` | 15 | 43 |
| `disputed` | 0 | 4 |

**66 筆 demand 全部是 `provisional`，而兩個必要條件在現有資料裡互斥**：有 `measurement_conditions` 的 15 筆全是 `partially-supported`（被 (a) 擋），能過 (a) 的 4 筆全都沒有 `measurement_conditions`（被 (b) 擋）。**同時滿足兩條的是 0 筆。** 另外 47 筆就算把 `measurement_conditions` 補滿也一筆都升不上去——它們卡在上游的 `claim_status`，那是證據軸不是行動軸。**這條軸的佇列長度是 4，不是 51**；把 51 當工作量會讓接手的人去補完全不會改變 `action_status` 的欄位。

**四筆候選逐筆查完文獻，0 筆可升，其中三筆的 `assessment_note` 經外部查證確認寫得是對的**（沒有可修的東西，這本身是驗收結果）：

- **`back.up-kick.hip-flexion-with-knee-extension`**、**`back.catch.shoulder-rotation-reversal`**、**`back.pull.forearm-orientation-over-path-shape`**：仰式專項的相位化關節角度查不到。唯一一份仰式 3D 運動學是 Edinburgh 博士論文（Ferreira Dias 2022，n=7／n=12 國家級，相位切成 entry／pull／push／release，有報告肘角與相位時長）——**但它的肩內外旋是等速肌力測試（陸上），不是水中肱骨軸向旋轉追蹤**，正好不承載 `back.catch` 要的那一項。它對 `back.pull` 的作用是**佐證而非升級**：支持划手路徑的個體差異，也就是支持該筆「不建立單一肘角門檻、不以固定曲線作處方」的立場——**佐證一個「不要開處方」的主張，不會讓它變成可開處方**。
- **`fly.arm-catch.elbow-flexion-with-rotation-reversal`**：兩篇 2025 蝶式論文都不供給。Pinto 等 2025（*Bioengineering* 12(8):797，n=8）**完全沒量關節角度**，只有速度計、動作頻率與壓力槳推力。Morais 等 2025（*IJSSC*，n=10）比的是**內划期**「直臂 vs 屈臂」的速度，相位與本筆的抓水期不同，且全文在 Sage 付費牆後、無法確認肘角是實測還是只做分類——**因此不據以改動任何 canonical**。這篇留成線索不留成內容。
  - ⚠️ 搜尋摘要裡出現過「抓水期肘由完全伸展屈到約 40°」，**沒有採用**：它來自一份臨床／教學 PDF 而非量測研究，照 CLAUDE.md「來源數字若出自教學模型而非量測就整條不寫數字」的紀律直接棄用。

**唯一的實質改動：`udk.up-kick.hip-flexion-supine` 的 `diagnostic.assessment_note`**。原句「現有來源沒有水下海豚腳專項運動學……維持 provisional」**沒有錯**（「現有來源」指本筆引用的來源，不是世界文獻；細讀後確認不是誤述，**不列為錯誤**）。但它把本筆留在「待查文獻」狀態，而查證結果是**那份文獻根本不存在**：Veiga 等 2022 的水下蝶式打腿運動學系統性回顧明文寫「There are no studies examining the kinematic determinants of UUS in the dorsal body position」，納入的 25 篇有 23 篇只做俯臥。已寫進該筆，並補上該回顧轉引的兩篇俯臥／仰躺對照**彼此矛盾**（一篇報告兩體位打腿參數無統計差異、另一篇報告仰躺垂直振幅與踝伸展較大），所以連「能不能拿俯臥數據外推到仰躺」都沒有定論。**這筆因此從「待辦：去找文獻」變成「已封閉：等原始研究被執行」**，下一個人不必重跑同一次搜尋。

`src.veiga-2022` 本來就 verified 且被四處引用，不需動來源登錄表。加進 `source_ids` 時附註解說明它**只承載 diagnostic 層的證據缺口宣稱**，`public` 敘述仍全部出自解剖來源，故 `evidence_profile` 維持 `anatomy`（已確認 `validate.py` 沒把 `evidence_profile` 與來源型別綁在一起——這是查過的判斷，不是繞過）。

**順帶確認一件沒出錯的事**：udk 章已經有 `up-kick.hip-extension-prone` 與 `up-kick.hip-flexion-supine` 成對存在，體位翻轉處理正確；Veiga 的俯臥／仰躺差異**不構成對既有內容的反駁**，兩筆的 `limitation_context` 本來就明寫運動學與流體量測不在該層來源範圍。

**這條軸的正確定性**：不是「補 51 個欄位」，是**「4 筆各自等一份特定的原始研究」**，其中至少 1 筆等的研究學界已明文說沒人做過。**上一輪試點的結論在本輪重現且更強**——查文獻的產出是校正與封閉，不是升級。**建議下一步不要再排 `action_status`**（4 筆已逐筆查完，短期不會有新文獻），改做仍有實料的 psychology 70 筆內容軸——**但開工形態見下方錯誤 34，不是接線**。

### ⚠️ **錯誤 34：我上一段（同一輪、前一個 commit）把下一步寫成「psychology 70 筆的內容軸」，方向對，但沒寫出它第一步卡在哪——照字面開工的人會先去把 `l_levels` 轉成邊，那會同時踩到錯誤 18 和「不要為了數字造關聯」**

寫完上一段後實際去把 `psychology.yaml` 攤開盤點，結論要補上：**心理層 70 筆（8 個 theme ＋ 62 個 concept）整檔沒有 `links:`，也沒有 `cross_ref_ids:`**——不是「有欄位但空著」，是連承載邊的鍵都不存在。這就是 70 筆全數掛在孤兒名單上的原因，也代表**這一章不存在「漏接」這種東西可撿**。

檔裡確實有三種看起來像關聯的東西，逐一查過，**三種都沒有合法目標**：

- **`bridge_zh`（7 個 theme 有）不是引用，是章與章之間的敘事轉場。** 實際內容長這樣：`psych.fear` 的是「恐懼這道門過了，可是真到水裡，很多人還是會發現……下一章講這個。」——它講的是**閱讀順序**，而閱讀順序已經由 `order` 欄位承載了。把它當邊會憑空造出一條「主題 A 引用主題 B」的假宣稱。
- **`l_levels`（32 個 concept 有，值是裸的 `L0`–`L6`）沒有對應實體可指。** 已把 `canonical/technica/water-sense-levels.yaml` 整檔的 id 列出來核對：**26 個 id 全部是泳式專屬**（`free.L0`、`free.L1`…、`back.L0`…、`breast.pre`、`breast.L2`…），**全庫不存在裸的 `L0` 條目**。這跟 injuries 那批的 `perception_link`「可接 L0 呼吸感知」是**同一個死路**——差別是 injuries 那三筆在 `canonical/breathing/` 找到了真正的目標，心理層這 32 筆的 `l_levels` 是**跨式的能力帶，本來就不對應任何單一泳式的 L 級條目**。
- **`diagnostic.abc_link`（值是 `A`／`B`／`C`）指向的東西沒有 `id`。** 三型的定義躺在 `water-sense-levels.yaml` 的 `three_types` 底下，A／B／C 是**三個 dict 鍵**，各自帶 `name`／`core_problem`／`manifestation`／`development`，**沒有任何一個帶 `id:`**——不是合法的邊目標。

**錯誤 34 訂正（寫完上面那段後、同一輪內查出來的，我自己前一句是錯的）：**

- **「三型只掛在 `free:` 之下」——錯。** 我當時只掃到巢狀路徑就下結論。實際上 `three_types` 是**頂層鍵**，底下四式齊全（`free`／`back`／`breast`／`fly`），每一式都有完整的 A／B／C `definition`（`back` 另有 `note`，`free`／`breast`／`fly` 另有 `quick_card`）。所以**不存在「三型只寫了自由式、與 CLAUDE.md 跨式適用矛盾」這回事**，那句推論整個作廢。**沒有 `id:` 這件事仍然成立**（四式的 A／B／C 全部沒有），結論不變，但理由只剩這一條。
- **「`l_levels` 沒有對應實體可指」——講法不準，要改。** 更準的說法是：`levels` 那 26 筆各自帶 `stroke` 與 `level` 兩個欄位，`level` 的值域正好是 `L0`–`L6` 加一個 `pre`，`stroke` 是四式。也就是說 **`L0` 在這個資料模型裡是一個「面向值（facet）」，不是一個實體**——心理層寫 `l_levels: [L0]` 並不是指著一個不存在的 ID，而是在宣告「本概念落在 L0 這個能力帶」，它會解析成四式的四筆 `*.L0`。**這不是壞掉的指標，是刻意的跨式面向。** 因此把它展開成「每個概念連四條邊」**正是錯誤 18 要擋的東西**（詞彙／面向歸屬不是邊），而且會讓 W003 憑空掉幾十筆卻沒有增加任何真實關聯。`abc_link` 同理，是跨四式的面向值。

另外直接 grep 過 `*.tech.N` 與 `<泳式>.L<n>` 兩種形態在 `psychology.yaml` 裡的出現次數：**零**。也就是說連散文點名 ID 這條後路都沒有（前幾批清孤兒靠的就是這條）。

**所以心理層的結論收斂成兩句**：① **這 70 筆的 W003 不是接線缺口**——`l_levels`／`abc_link` 是面向不是斷掉的指標，硬展開就是錯誤 18；② 真正缺的是**框架層實體**：L0–L6 這條帶與 A／B／C 三型，目前只有「四式各自的實例」，**沒有「這一帶／這一型本身是什麼」的條目**。要不要補這一層是登錄表決策（與錯誤 17 同類），**但它的正當性不來自 W003 的數字**——見下一節的使用情境檢驗。

### ✅ 使用情境檢驗的結果不是「開新實體」，是**「已寫好的 39 句公開內容，讀者一句都看不到」**（已修，已上線）

照「建新結構前先回答 Who／When／Goal」去驗，**驗出來的答案是不要建新實體**——因為真正的缺口在更前面一層。逐步查到的：

1. **`l_levels` 與 `l_note` 不在概念的頂層，而在 `public` 之下**（我前面寫「32 個 concept 有 `l_levels`」時把位置與數字都講錯了：實際是 `themes[].concepts[].public.l_levels` **37 筆**、`public.l_note` **39 筆**）。**它們是公開層內容，本來就是要給讀者看的。**
2. **`abc_link` 在 `diagnostic` 之下（22 筆）**。所以它連「該不該當公開連結」都不必討論——**照分層契約它就不能出站**，已確認 `data/vortex/psychology.yaml` 裡 `abc_link`／`reading_signals`／`probe` 全部是 **0**，剝離正確。我前面把它列為「候選邊」是第二個錯誤。
3. **`sync_vortex.py` 一直有把 `l_levels`／`l_note` 同步出站**（my-site 的 `data/vortex/psychology.yaml` 裡分別是 37／39 筆），**但全站沒有任何 layout 讀過這兩個鍵**（`grep -rn "l_levels\|abc_link\|three_types" layouts/` 回傳空）。讀頁只渲染了 theme 層的 `l_band`，概念層那 39 句一句都沒出現在畫面上。

**這才是這一章真正的缺口：不是缺連結，也不是缺內容，是已經寫好且已經同步的內容沒有被渲染。** `l_note` 是完整的解釋句（例：`psych.fear.control_loss` 的是「恐懼閘門落在 L0——在呼吸與漂浮感知建立之前就把學習擋住。」），正好承載「這個心理概念為什麼落在那一段水感發展」——也就是站主要的那條 L0–L6 脊椎。

**已修並上線**（my-site `edfb009`）：概念標題後加一枚 L 段落 chip（沿用章節 `l_band` 既有的 mono ＋方框語言，不新造視覺），`l_note` 收進既有的「想深一點」展開層、標籤「落在哪一段水感發展」，讀頁預設收合的密度不變。**37 筆 `l_levels` 已先驗證全部是連續遞增區間**（11 種形態，無跳號）才敢用「首–末」呈現，單一級只印一個。建置後實測：37 枚 chip、0 枚空字串、39 個 note 區塊。

### 🔎 **同一把稽核尺再往下查，抓到 12 筆內容線上是空白列**（已修）

`dimension`／`experience` 這兩個各 12 筆的鍵沒有任何 layout 讀——**但這次不是「寫了沒渲染」，是「渲染了但印出空白」**。`water-sense-levels.yaml` 的 `indicators` 有**兩種 schema**：47 筆是 `{type, text}`，仰式 **L3／L4／L5 的 12 筆**是 `{dimension, measure, experience, training}`（四欄，是更細的版本）。my-site 兩個 layout 都只寫 `{{ .type }}{{ .text }}`，於是那 12 筆各渲染成一個**完全空的 `<div class="vx-ind">`**。線上 `/vortex/levels/` 12 條、`/vortex/backstroke/` 12 條，四欄內容（含泳者原話「有時划手感覺有推到什麼，下一趟又感覺手划過去了」）**從來沒出現在頁面上過**。

**兩頁同時中，是因為 `vortex-levels.html` 和 `vortex-stroke.html` 各抄了一份同樣的一行渲染**——和 my-site `CLAUDE.md` 那條「分類標籤禁止在 layout 硬編」是同一種病：Hugo 對取不到的鍵回空字串且不報錯，抄一份就會各自漏。已抽成 `layouts/partials/vortex/indicator.html` 由兩頁共用，canonical 之後再加欄位只需改一處。修在 my-site `49fcc60`（rebase 後 `f3babd2`），欄位順序照 canonical 不重排。

**⚠️ 過程中我自己報錯過一次，記下來**：第一次查 stroke 頁時我 curl 的是 `/vortex/stroke/back/`，回 **404**，我把「0 筆空白」當成「stroke 頁沒問題」。實際路徑是 `/vortex/backstroke/`，重驗後 12 筆全在。**curl 驗線上頁面必須先確認 HTTP 狀態碼**，`grep` 對一份 404 頁面回 0 和對一份正常頁面回 0 長得一模一樣——這和 my-site `CLAUDE.md` 已記的「minify 後屬性沒引號」是同一類假陰性，都是「grep 回 0 不等於沒問題」。

**這條和 `abc_type` 的差別要分清楚**：`dimension`／`experience` 明確在 `public:` 之下、且已經有一個「觀察指標」區塊在渲染它的同儕，所以這純粹是渲染 bug，修就對了；`abc_type` 沒有分層宣告，先渲染就是替使用者做分層決定（見下一段）。

### ▶️ 上一輪：**同一把尺往全站掃：「已同步但沒有 layout 讀」的鍵有一批**，其中查出 **15 筆 `deficiency_fixes` 填錯欄位**（已修）

心理層那個缺口的形狀是「canonical 寫了 → sync 送出去了 → 沒有 layout 讀」。這是可以機械掃的：把 `data/vortex`／`data/breathing`／`data/adm`／`data/movement`／`data/periodization` 出現過的所有鍵名（**1144 個**）拿去比對 `layouts/` 全文，**638 個從未被任何 layout 提及**。多數是本來就不該渲染的機器鍵（`cross_ref_ids`、`*_link_ids`、`schema_version`、來源註冊表的 `doi`／`pmid`／`identifier`——後者由 Python 先算成 `link` 再給 template），**但清單頂端有兩個各 176 筆的鍵值得查**：`abc_type` 與 `deficiency_fixes`。

**查 `deficiency_fixes` 查出一個系統性的填錯欄位。** 它的語意在 `Drills/DRILL_INDEX.md:38` 寫得很清楚：「對應**書中 Common Stroke Deficiencies 編號**」，值域是整數。實際掃 176 筆，值裡混著整數 1–16 **和字母 `B`／`C`**（YAML 無引號的 `[C]` 會被解析成字串）。字母全部集中在兩個章節：`drills_starts-turns.yaml` **9/9 筆**、`drills_udk.yaml` **6/7 筆**，而這兩章**一筆整數編號都沒有**。原因很直白——**書中那份缺陷編號是四式的，起跳轉身與 UDK 本來就不在那個母體裡**，於是這個欄位被拿來塞該動作的 A／B／C 型別。

**已修：這 15 筆改成 `[]`**（與本來就空的那 22 筆同一種狀態＝「書中沒有對應編號」）。**資訊沒有掉**——12 筆填的字母與該筆自己的 `abc_type` 完全相同（ST* 全是 `C`／`abc_type: 'C'`，UDK* 是 `B`／`abc_type: 'B'`），是重複不是新內容。改法是逐行正則只動這 15 行、其餘位元組不動（`git diff` 實測 15 增 15 刪，全部是 `deficiency_fixes:` 那一行）。

**⚠️ 有一件事確實被這次清掉了，記在這裡不讓它靜默消失**：`UDK2`／`UDK5`／`UDKEC1` 三筆原本寫的是 `[B, C]`，而它們的 `abc_type` 是 `'B'`——那個多出來的 `C` 是「這個動作同時對到 C 型（全身張力）」的宣稱，**`abc_type` 依 schema 是單值（`DRILL_INDEX.md:32` 註明 A／B／C／null 四選一），裝不下第二型**。我沒有為了留住它就把 `abc_type` 改成 list——**要不要讓一個動作宣告多型是 schema 決策**，而且這個 `C` 本來就是寫在錯的欄位裡、可信度和其他 12 筆的重複值同一來源。現在它留在這一段與 git 歷史裡；真要恢復，正解是動 schema，不是把它塞回 `deficiency_fixes`。

**`abc_type` 那 176 筆（118 筆非空）先不動，因為它是分層問題不是渲染問題。** 它現在**有被 `sync_vortex.py` 送進 `data/vortex/drills.yaml`、但沒有任何 layout 讀**。A／B／C 三型依 `CLAUDE.md` 是**診斷判讀**框架，而 Drills 檔整份沒有 `public`／`diagnostic` 分層（動作本身是公開內容）。所以問題是「動作的三型標記算公開還是診斷」——**這要先裁決，裁決之前既不該渲染它，也不該急著把它從同步裡拿掉**。這一條和 `l_note` 那條的差別要記住：`l_note` 明確在 `public` 之下、渲染就對了；`abc_type` 沒有分層宣告，先渲染就是替使用者做了分層決定。

驗證：0 ERROR、W003 仍 126、W008 仍 3、**235 passed + 8 subtests**，`build_indices` 923 records／582 sources／unlinked 126（皆與改動前相同——這次動的是值不是關聯，數字不該動，也確實沒動）。

**所以框架層實體那個登錄表決策，現在沒有理由開**——它原本唯一的動機是「讓 `l_levels` 有東西可指」，而讀者實際需要的（這個概念落在哪一段、為什麼）已經由 `l_note` 直接回答且已上線。**要開之前得先出現一個新的、`l_note` 回答不了的使用情境**，不是為了 W003 的 70。

### ◀️ 更早：**W003：injuries 26 筆離開孤兒名單**（152 → **126**）——14 筆真邊 + 7 筆本來就不該被當成條目

傷害章 47 筆條目裡有 40 筆掛在孤兒名單上。**但先分桶才發現這 40 筆不是同一種東西**：

**① 7 筆根本不是知識條目（schema 問題，不是連結問題）。** `injuries.yaml` 的 `categories:` 是篩選分類詞彙表（`A-shoulder-upper`／`B-lower-spine-strokespecific`…），七個分類各是一列。它用的欄位名是 `id` / `zh`，而 `validate.py` 的 `iter_entries()` **只認「這個 dict 有沒有 `id` 鍵」，不看它躺在哪個 list**——於是七列篩選標籤每次驗證都被當成七筆永久孤兒條目報一次。同性質的另外四份詞彙表（teaching-errors／technical-analysis／drills／breathing）全都用 `key` / `name_zh`，只有 injuries 這一份不一樣，這也正是只有它會產生幻影孤兒的原因。已對齊成 `key` / `name_zh`。

這是**跨 repo 改動**，動手前把使用點數乾淨了才動：Vortex 側 `tools/build_injuries.py` 一行；my-site 側 `tools/sync_vortex.py`（console 統計）、`layouts/vortex/vortex-database.html:15`（`$injCatName` 字典）、`layouts/vortex/vortex-injuries.html`（左欄分類、分類地圖卡、各傷害面板標頭共 6 處）。`validate.py` 的 `check_file_categories()` 本來就寫成 `c.get("key") or c.get("id")` 兩者皆收，所以 E009／W010 不受影響。my-site 的 `CLAUDE.md` 原本明文記著「injuries.yaml 的欄位名是 `.id` / `.zh`，其餘是 `.key` / `.name_zh`」這條例外，已同步改掉。

**② 14 筆是真的漏接，全部照「來源條目自己的散文點名目標」門檻收。** 這一章的點名方式和前幾批不同：不寫 ID，寫在 `risk_factors` / `prevention` / `red_flags` 的**條列項**裡，而那些條列項就是目標技術節點的標題。

- `spondylolysis` → `fly.tech.29`（腰部彎曲代替胸部起波）、`fly.tech.26`（胸椎活動度）：**技術錯誤節點本身就是這個傷害的機轉**，不是「相關主題」。
- `femoroacetabular-impingement` → `breast.tech.15`（髖內旋）、`breast.tech.36`（腳尖朝外是四關節合成）：風險因子直接寫「髖 ROM 不足（內旋 <40°）」。`groin-adductor-strain` 同一組解剖因子，另接 `breast.tech.13`（膝距窄）對上預防的「縮小踢腿幅度、窄鞭踢」。
- `swimmer-ankle-foot-overuse` → `starts-turns.tech.38`／`.21`／`.22`：風險因子寫「翻滾轉身技術不良」，接的是 `flip-turn-wall-push` 已經在用的同一組三筆。
- `swimmer-elbow-wrist-overuse` → `fly.tech.34`（EVF 四式共通）、`free.tech.21`（肘部下沉）：機轉寫「蝶式／蛙泳『高肘划水』特別易誘發」、風險因子寫「手肘下垂」。
- `sci-hip-flexor-contracture` → `free.tech.34`（流線體線）：「下肢往後伸不直，造成正面阻力大」＝**硬體邊界讓基準姿態達不到**，正是 CLAUDE.md 說的那條前置判斷，不是感知缺陷。這一筆的草稿整檔沒有 `links:` 區塊，是補上的。
- 章內互指五筆：`biceps-tendinopathy` →「棘上肌功能下降後 LHB 代償超載」＝ `rotator-cuff-tendinopathy`；`surfers-ear-exostosis` →「耳垢與水分積聚→反覆外耳道炎」＝ `swimmers-ear`；`chlorine-eye-irritation` 的紅旗**逐字寫著**「（見 acanthamoeba-keratitis）」；`exertional-sudden-cardiac-death` 與 `cold-water-shock` 兩邊都逐字寫「自主神經衝突」；`hypothermia-swimmers` 的風險因子列有「脫水（降低循環效率）」＝ `dehydration-hyponatremia`。
- **跨 domain 三筆是這批最有價值的發現**：`shallow-water-blackout`、`cold-water-shock`、`sipe` 三筆的 `perception_link` 都寫著「可接 L0 呼吸感知」配空 ids，而心理層那一批已經確認**沒有跨式的 L0 條目可接**——所以先前判定是死路。實際上目標不在 technica 而在 `canonical/breathing/`：`breathing.safety.hypoxic_blackout` 的 `danger_zh` 逐字寫著「缺氧昏迷（hypoxic blackout，**舊稱淺水昏迷 SWB**）」，**跟傷害條目 `shallow-water-blackout` 是同一個東西，分住兩個 domain、零連結**。已接 `breathing.safety.hypoxic_blackout` + `breathing.safety.hypocapnia_mechanism` + `drowning`；`cold-water-shock`／`sipe` 各自散文寫「連強壯泳者也可數秒內溺水」「非吸入溺水」，接 `drowning`。三筆的 `perception_link` 散文原樣保留（它是人讀字串，不是機讀鍵）。

**③ 剩 13 筆刻意不接，理由逐條記下。** 最該記的是 `osgood-schlatter` 與 `sever-disease`：它們的內容**本身就是**「觸發機制在游泳中幾乎不存在……游泳是低衝擊替代運動」——接任何一條泳姿技術節點都會**跟條目自己的結論打架**。`iron-deficiency-swimmer`／`oral-contraceptives-performance` 已回頭 grep 過 `red-s`／`female-athlete-triad`／`youth-swimmer-apophysitis` 三筆內分泌條目，**沒有任何一筆提到鐵或口服避孕藥**，接了就是我自己發明的因果。其餘 `shoulder-multidirectional-instability`、`slap-lesion`、`swimming-induced-bronchoconstriction`、`swimmer-dermatoses`、`recreational-water-cryptosporidium`、`swimmer-dental-erosion`、`uv-photo-damage`、`open-water-marine-biological-hazards`、`poolside-slip-fall` 是**環境／體質病因，與泳姿技術軸無機轉交會**。另 `_asian-epidemiology-supplement`（meta_reference）是真內容且真的沒人引用，是內容缺口不是接線缺口。**這 13 筆不要為了數字去接。**

### ⚠️ 欠了兩輪的紀錄：psychology 的 `evidence_from` 不能拿來清孤兒

`psychology.yaml` 的 `themes[2..6].premise.evidence_from` 帶著 15 個真實 ID，看起來是現成的 15 條邊。**但它們全部指向自己的子條目**——那是 parent→child 的包含關係，正是**錯誤 18 當初刻意從邊定義裡拿掉的東西**（`collect_outbound_ids()` 不收它是對的）。拿來用會讓 W003 掉 15 筆，同時把真正的發現蓋掉：**心理層與 canonical 其餘部分之間，實體層級的連結數是零**。心理層 70 筆孤兒的正解是內容工作（沒有跨式 L 級條目可接、`misconception_refs[].cue` 與 teaching-errors 是不同母體），不是換一個欄位去掃。

### ▶️ 上一輪：**W003：technical-analysis 46 筆接回**（198 → **152**）——真正的漏接不在掃描器，在「散文已宣告、機讀欄位沒收」

technical-analysis 是 flat 的 `points:` 清單，**沒有 periodization 那種鍵名 ≠ id 的盲點**（兩輪掃描照跑，第二輪零新增）。這一章的漏接是另一種：**關聯早就寫在散文裡，只是沒有任何機讀鍵承載它**。三類：

1. **`evidence_from` 帶真 ID 但不算邊。** `CLAUDE.md` 的證據分層契約明寫「結論的證據由子條目承擔時寫 `evidence_from: [子條目 ID]`」——這是登錄在契約裡的機讀鍵，卻不在 `collect_outbound_ids()` 的收集範圍。technical-analysis 有 3 處（`breast.tech.31` → 12/10/8/29、`udk.tech.27` → `udk.tech.13`、`starts-turns.tech.40` → `starts-turns.tech.21`/`.3`），全部補進 `cross_ref_ids`。
2. **`cross_ref` 散文點名了 ID，`cross_ref_ids` 沒收。** 全庫掃一次只有一筆：`free.tech.39` 的散文寫「free.tech.36…、back.tech.28（仰式轉體幅度）」但 ids 只有前者。已補。
3. **`cross_ref_ids: []` 空清單配著有內容的散文。** `fly.tech.12` 的 cross_ref 寫「2024–2025 外划幅度縮小趨勢已成為精英教學主流演進方向」——那正是 `fly.tech.35` 的標題，但 ids 是空的。補上後 **W001 也從 1 歸零**（W001 追的就是這種宣告了關聯卻沒有目標的空鍵）。

**其餘 42 筆靠標題級術語點名。** 這一章的散文不寫 ID，寫的是節點自己的名字，且名字夠獨特可以一對一對上：`breast.tech.16`／`.21` 寫「flat、wave 或 undulating」＝ `breast.tech.17`／`.18`／`.19` 三條的標題；`breast.tech.21` 另寫「踝關節蹠屈柔韌性、髖關節內旋幅度」＝ `breast.tech.14`／`.15`；`back.tech.4` 寫「不只是幾何上的力臂…兩個機制相互強化」＝ `back.tech.3`；`back.tech.25` 寫「背靠牆起跳 vs OSB13 起跳架」「翻轉觸牆」＝ `starts-turns.tech.15`／`.24`；`udk.tech.23` 逐式點名「仰式 UDK 效率機制較優」「蛙式改為 pullout」＝ `udk.tech.22`／`starts-turns.tech.35`；`fly.tech.35` 的演進趨勢六項逐項對得上 `fly.tech.26`/`.7`/`.12`/`.25`/`.31`。**這批跨檔邊佔比高**（back→starts-turns、udk→starts-turns、fly→free、breast→starts-turns），是前幾批沒出現過的形態。

**刻意留下的 10 筆孤兒，理由逐條記下**：`free.tech.31`（CP 選手 30 秒技術退化）、`breast.tech.23`（精英神經肌肉活化時序）、`fly.tech.32`（synergy 協調模式）、`udk.tech.26`（4 個月介入效果）四筆是**自足的單一研究發現**，散文從頭到尾沒有指向別的節點；`back.tech.9`（跨越中線）、`back.tech.16`（踝蹠屈）、`back.tech.18`（踢水深度 30–40 cm）、`back.tech.20`（膝蓋彎曲過大）四筆是**仰式踢水參數，各自獨立成立**——它們與自由式／UDK 的同名條目（`free.tech.20`、`udk.tech.14`／`.15`）主題相同但**沒有任何一方點名另一方**，硬接會製造「同一結論跨式成立」的假宣稱；`free.L0`／`back.L0` 是內容缺口不是連結缺口（`l-indicators` 對應列還沒寫）。**這 10 筆不要為了數字去接。**

### ⚠️ 順帶抓到的內容矛盾（未修，需回原始來源裁決）

`fly.tech.23`（四式疲勞崩潰模式對比）列的各式首環，與各式自己的疲勞條目**對不上兩處**：

| `fly.tech.23` 說 | 該式自己的條目說 |
|---|---|
| 仰式最先崩潰**旋轉幅度** | `back.tech.24`：疲勞時**肩旋轉維持不變**，變的是髖旋轉增加（Psycharakis & Sanders 2010 實測） |
| 蛙式最先崩潰**手腳時序** | `breast.tech.27`：第一崩潰是 **insweep 腳速下降**（r=0.89），時序不是首環 |

所以 `fly.tech.23` 只接了 `fly.tech.22`（蝶式自己的五環序列），**沒有接 back／breast 的疲勞條目**——接了等於把矛盾焊死成關聯。要修必須回 `fly.tech.23` 的原始來源確認它的四式歸納是哪來的，這是內容工作不是連結工作。

### ▶️ 更早：**W003：periodization 22 筆接回**（220 → **198**）——掃描器的盲點：YAML 鍵名 ≠ 條目 id，用 id 短名掃會整批漏掉

第一輪用「id 短名」掃 periodization 的散文，只掃出十來條。但這一章的 **YAML 區塊鍵名跟條目 id 大量不同名**——`liee_methods` 的 id 是 `zones.table_11_1`、`intensity_zones` 的 id 是 `zones.table_7_1`、`injury_prevention` 的 id 是 `dryland.injury`、`hr_vo2_ergogenesis` 的 id 是 `zones.table_11_2`（18 個鍵名如此）。**而散文引用一律寫鍵名，不寫 id**（「見 liee_methods」「走上方 injury_prevention 的疼痛分流」「用 hr_vo2_ergogenesis 對照表」）。第一輪因此把這些全部漏掉，還把「見 liee_methods」誤配到 `dryland.methods`（短名 `methods` 的子字串命中）。**第二輪改用鍵名重掃才補齊**——這個盲點對往後每個 domain 都成立，先掃 id 短名、再掃鍵名，兩輪都要做。

**掃描噪音也比 breathing 高一個量級，逐條剔除**：`taper.swim`／`zones.swim` 的短名 `swim` 命中 `swim-coach`、`swim_energy`；`taper.type.linear` 命中 `nonlinear`；`zones.table_11_1` 命中它自己 `source` 字串裡的 `methods`／`intensity`。這些全是子字串巧合，不是指標，一律不採。

實際落地 14 筆出邊。其中 `zones.table_7_1` 與 `taper.intensity` **原本連 `links` 區塊都沒有**，另外補一個。`structure.perception_periodization_bridge`（那筆自陳「週期化跟水感知像兩套平行系統」的橋接條目）接上 `structure.school_block`（它自己寫「板塊週期化的 transmutation 塊本就定義為 specific technical motor skills 習得」）與 `taper.frequency`（它引的「降頻會掉 motor sensation 與技術熟練度」正是那一筆的 `rule_zh`）。

**剩 19 筆不接，因為散文裡真的沒有點名任何節點**：taper 的 `variables[]`／`taper_types[]` 共 7 筆是純組成關係的兄弟（父子包含刻意不算邊，見錯誤 18）；dryland 7 筆是自足的子章節；`structure.annual.tricycle`／`multipeak` 只是彼此對照週數長短，從不點名對方。**這批要接必須先寫內容（例如四種年計畫之間的選擇條件），不是補連結。**

### ▶️ 更早（同日）：**W003：breathing 全域 20 筆孤兒清空 + perception 一筆改用機器鍵**（241 → **220**）——只認「散文自己點名目標節點」的那一種

呼吸章 21 筆條目裡有 20 筆孤兒。但這一章的 `_index.yaml` 開頭就寫著它的架構規則：**「physiology.yaml 是三條線共用的機制層；各節點的機制一律指回它，不重寫。」**——也就是說，「指回去」這件事是這一章的設計前提，散文裡到處都在做，只是從來沒有寫成邊。既有的 `links` 只有 `development_stages` 一個鍵（那是詞彙引用，不是條目引用，本來就不算邊）。

**收錄門檻定死在「散文明確點名目標節點」**，先用腳本掃出全部候選再逐條讀證據，沒被點名的一律不補：`regulation.principle` 的 `mechanism_pointer_zh` 寫「機制細節**本節不重寫**，見 breathing.physiology.autonomic_coupling……與 breathing.physiology.baroreflex_resonance」；`training.imt` 寫「見 breathing.physiology.muscles」；`box_breathing` 寫「同 training.yaml buteyko 節的邏輯」；`claims_gap` 寫「回到 principle 節那條總則」。共 16 筆出邊、20 筆條目脫離孤兒（另 1 筆 `physiology.chemoreceptors` 早在上一輪就被 `back.err7` 指到）。

**掃描抓到的一筆假陽性直接排除**：`framework.boundaries` 看起來提到 `principle`，實際命中的是它**自己的欄位名** `principle_evidence_zh`／`principle_freediving_zh`，不是指標。它最後是靠 `regulation.principle` 的入邊活的（那一筆確實寫著「見 framework.yaml 的 principle_evidence 總則」）。

**另有兩筆補 `links.drills`**：`framework.overview` 與 `framework.grading` 的散文逐一點名 `FrBr1 韻律呼吸 / FrBr2 放鬆下沉 / FrBr3 連續涓流吐氣 / FrBr4 兩側換氣`，drill 編號是既有可解析 ID（`Drills/drills_freestyle.yaml`），寫成 `drills` 鍵即可，不需要新造任何東西。

同批帶上 `perception/free.yaml` 的唯一一筆 `protocol.free.evf`：它原本有 7 個真實指標，但寫在 `public_layer_pointers` 這個**全 canonical 只有這一個檔在用的自造鍵**——任何檢查器都讀不到（W005 不歸類、W003 仍判孤兒）。改用有宣告語意的 `links.technical_analysis` / `links.drills` 表達同一組指標，`teaching_errors` 與 L 級沒有對應的 `links` 鍵（`related` 的宣告語意限同 domain），改走不限 domain 的 `cross_ref`，內容一字未改。

**W005 維持 0**（`related` 與 `drills` 都是已宣告鍵，不會觸發未知鍵）、**E003 維持 0**（20 個目標全部存在）、W001 維持 1。WARN 245 → **224**。

### ▶️ 更早（同日）：**W003：teaching-errors 52 筆孤兒誤區接回技術層**（312 → **241**）——逐條讀完誤區內容才配，不是按 category 自動配

`teaching-errors.yaml` 的 102 筆誤區，先前有 50 筆靠 Class ② 那輪把散文章節號翻成 `cross_ref_ids` 而活著，剩 **52 筆連 `cross_ref` 散文都沒有**——不是關聯寫錯，是這 52 筆從頭到尾沒有人替它指出「那正確的做法寫在哪」。誤區條目的存在意義就是「這樣教是錯的，正解在技術分析第幾條」，**沒有指標的誤區等於一半的內容沒寫完**，所以這 52 筆該接，不是該獨立。

**配對方式：52 筆的 `misconception` + `correct_concept` + `physical_reason` 全文讀完，逐條對照 technical-analysis 的標題判定**，沒有用 category 或關鍵字自動配。顯示字串 `cross_ref` 由目標條目的 `title` 機械生成（取「——」／「：」之前的主幹），**因此不可能出現「散文寫 A、ids 指 B」的漂移**——那正是錯誤 26–30 那一族的病根，這次從生成方式上排除掉。

**四筆跨檔指向另外說明**：`back.err7`（過度換氣）指向 `breathing.physiology.chemoreceptors`，因為正解是化學受器驅動而非技術層的任何一條；`udk.err10` 指向 `starts-turns.tech.34/44`（出發後海豚踢的正解寫在出發轉身檔）；`back.err14`／`starts-turns.err13` 另指向 `back.err7`／`udk.err8` 兩筆兄弟誤區，因為那是同一個錯誤觀念的兩種說法。四筆的 E006（`cross_ref_ids` 無法解析）實測為 0，目標都存在。

一次同時給 52 筆誤區出邊、19 筆 technical-analysis 條目入邊，共減 71。**W001 維持 1、W006 維持 0**——新寫的 52 條散文都沒有引入「文字提到某 ID 但 ids 沒列」的缺口。

### ▶️ 更早（同日）：**W003 起手：technica 兩檔 39 筆孤兒清空**（349 → **312**）——關聯本來就寫在資料裡，只是沒有寫成機器鍵

`water-sense-levels.yaml` 的 26 筆 L 級條目與 `l-indicators.yaml` 的 47 筆指標條目，是同一件事的兩面：每筆指標的 `stroke` + `level` 欄位**已經指名了它屬於哪一級**（`free.L3.evf` 的 stroke=free、level=L3）。但這個關聯只存在於兩個平行欄位裡，沒有任何一條邊。結果是 26 筆 L 級全數孤兒，47 筆指標裡有 13 筆孤兒（另外 34 筆是靠 `development/matrix.yaml` 的 `links.l_indicators` 才活著）。

做法：在每筆 L 級條目補 `links.l_indicators`，列出該級的全部指標（本式在前、`common.*` 跨式通用在後）。**這不是為了把數字做好看而造關聯**——`l_indicators` 這個鍵的宣告語意就是「→ technica/l-indicators 的 {stroke}.{level}.{aspect} ID」，關聯早就在資料裡，補的只是機器鍵。一次同時給 24 筆 L 級出邊、47 筆指標入邊。

**`pre` 的對應不靠猜，靠條目自己的內容判定：** `l-indicators` 的 level 詞彙是 `pre`／L2–L6，而 `water-sense-levels` 對自由式與仰式另用 L0／L1 表達 pre 之前的兩層，兩邊對不上。判定依據寫在各筆自己的欄位裡——`back.pre.orientation` 的 `framework_state` 就寫著「L1 仰漂感知建立」，`free.pre.resistance` 講的是靜止漂浮鬆緊與推蹬滑行距離（那是 L1 漂浮與阻力感受，不是 L0 呼吸感知）。蛙式與蝶式本來就有 `breast.pre`／`fly.pre` 條目，直接對上。

**剩 `free.L0` 與 `back.L0` 兩筆仍是孤兒，這是真的內容缺口，不補假邊：** `l-indicators` 的整套 level 詞彙從 `pre` 起跳，最低一層對到的是 L1，**L0（呼吸感知建立）在指標層完全沒有對應條目**。要接上必須先寫 L0 的指標（例如「能說出吸吐氣時身體任何變化」這類已經寫在 `water-sense-levels` 的 `indicators` 裡、卻沒進 `l-indicators` 的東西），那是新增內容不是補連結，留給後面處理。

### **W011 歸零**：63 → 0。但 W011 從來不是「缺一個欄位」，是**標錯確定性**——寫 `observation_basis` 的動作把混在推導文字裡的無主經驗主張逼出來。WARN 416 → **353**、0 ERROR、235 tests OK

W011 是「certainty 標 🟠（教練觀測）但沒有 `observation_basis`」。這個檢查是**區塊局部**的：祖先有來源不繼承到這裡，同一條目的兄弟 `evidence[]` 有來源也不算。所以每一筆有三個合法出口——寫觀察基礎、補區塊自身的來源、或**改掉標記**。

**63 筆逐條看完後的結論：這些區塊絕大多數根本不是教練觀測。** 欄位名稱本身就寫著「機制」（`mechanism`）與「物理原因」（`physical_reason`），內容主體是流體力學與解剖推導——那是 🔵，不需要任何來源。真正的問題藏在推導文字**中間**：每隔幾句就有一個關於菁英選手的經驗主張（某某入水深度 15–25 cm、前進分量降到 70–85%、直臂能量代價是彎臂四倍），沒有觀察者、沒有樣本、沒有來源，被前後的推導語氣掩護著。**寫 `observation_basis` 的價值就是強迫這道接縫顯形**——你必須說出「誰觀察的」，才會發現那句話根本沒有人在背後。

處理方式因此分三路：**改標記為 🔵**（純推導，20 筆）、**寫 `observation_basis` 並在裡面圈出不可引用的部分**（點名觀察者，多數是 The Race Club 或泳書體系，並非本專案自己的觀測；34 筆）、**補登錄來源並改標記**（內容其實是文獻的，4 筆）。

新登錄 3 筆來源（579 → **582**），另救回 1 筆佔位來源。**四筆全部是「本來就有的真論文，只是從來沒人去追」**——與 W002 的教訓同形：第一步永遠是回查，不是假設它是債。

| 來源 | 原狀 | 實查結果 |
|---|---|---|
| `src.sports-biomechanics-2026` | 佔位（display 只有「Sports Biomechanics 2026」，標 unverified） | 正是專案 CLAUDE.md 點名的可疑引用形狀（年份 2026+、無識別碼），實查後**是真論文**：Takeda 等，PMID 41728809 |
| `src.liu-2025-core-stability-youth-swimmers` | 不存在 | `free.tech.33` 早就寫著「青年泳者統合結果顯示…」卻沒有任何來源；實查逐字對得上 Liu 2025 的次群組分析 |
| `src.difernand-2025-french-swimmer-dropout` | 不存在 | PMID 與 n=160,861 早就寫在正文裡，沒有來源欄位 |
| `src.monteiro-2017-swimming-dropout-review` | 不存在 | 同上；而且一查就發現掛錯結論（見錯誤 32） |

#### 錯誤 29：`starts-turns.tech.36` 寫「旋轉半徑大（腿未收緊）增加角動量」 — **錯**

角動量在旋轉過程中是守恆的，收腿不會改變它。收腿改變的是**轉動慣量**——腿收緊使轉動慣量下降，在同樣的角動量下角速度上升、旋轉變快。原文把兩個量寫反了，而這條的實務結論（收腿讓翻滾更快）恰好正確，所以錯誤不會從結論被察覺。已改寫為轉動慣量並在原句留下更正註記。

#### 錯誤 30：心理層兩處把「ERIC 教學實踐指引」當來源 — **錯**（ERIC 是資料庫，不是發行者）

`psych.fear.control_loss` 與 `psych.fear.safety_precondition` 的「先建立信任再入水」介入都標注來自「ERIC 教學實踐指引」。ERIC 是美國教育部的教育文獻資料庫，它不發行指引——這個字串無法定位到任何具體文件。這是與錯誤 26–28 同一個病灶的第四次出現：**歸因寫在顯示字串裡，字串本身沒有可解析的目標，而且不會觸發任何檢查**。已把該字串從 `how_to` 移除，改在 `observation_basis` 裡明說這是教學界通行做法、來源不可回溯。

#### 錯誤 31：`psych.motivation.population_engines` 寫「表現最差下 10% 退出率高達 78–91%」 — **漏標性別**

Difernand 2025 原文：後 10% 群體的退出率，**女性**由 13 歲 78.1% 升到 17 歲 91.7%，**男性**同期為 69.3% 升到 83.4%。原文引用的 78–91% 是女性數值，卻寫成不分性別——而這篇研究的核心發現之一正是女性退出率一貫高於男性，抹掉性別等於抹掉結論。已改寫為兩組並列。

#### 錯誤 32：同條目寫「青少年自主支持的訓練情境比訓練量更能預測續留（系統回顧 PMID 29910410）」 — **該回顧沒有做這個比較**

PMID 29910410 是 Monteiro 等 2017 的游泳退出系統性回顧（僅完整回顧 6 篇、檢索止於 2015）。它報告的是退出主因清單——與教練衝突、有其他事要做、勝任感未見進步、來自父母或教練的壓力、缺乏樂趣、感到無聊——**沒有任何「自主支持 vs 訓練量」的預測力比較**。這是把一個聽起來合理的結論掛到一個真實但不對應的 PMID 上，比純幻覺更難抓：識別碼查得到、論文真的存在、主題也相關。已改寫為該回顧的實際內容，並在來源 notes 記下這個比較須另尋出處。

---

### **W002 歸零**：37 → 0，全庫顯示字串全部接上機器鍵。但真正的產出是**十三筆歸因錯誤**——這批工作的性質是校正，不是補登錄。WARN 453 → 416、0 ERROR、235 tests OK

W002 是「有 `citation`／`source`／`sources` 顯示字串但沒有 `source_ids`」。剩下的 37 筆全在 `health/drafts/*.yaml` 的 `references[]`。做法是逐筆把顯示字串裡的識別碼抽出來、回 registry 或 NCBI 查，**查到什麼就照什麼寫，不照顯示字串寫**。

**先講最重要的一件事：37 筆裡有 8 筆根本不缺來源，只是漏連機器鍵。** `src.ansi-nfsi-b101-1`、`src.astm-f2508`、`src.who-2024-12-13-drowning-deaths-decline-globa-2024`、`src.stress-fractures-in-swimmers-systematic-revi` 等都早已登錄且已驗證，同一條目的 `epidemiology.source_ids` 甚至已經在用它們，只有 `references[]` 那行漏掉。**把 W002 當成「缺來源、要去找文獻」來估工，方向就錯了**——第一步永遠是拿識別碼回查 registry，不是開瀏覽器。

新登錄 26 筆來源（553 → **579**）：批一 13 筆、批二 9 筆、批三 4 筆。

#### 錯誤 26：十筆顯示字串與原文不符 — **錯**（同一個病灶的十個實例）

顯示字串是人手寫的縮寫，寫的時候多半沒有原文在旁邊。抓 `efetch` 逐字比對後：

| 條目 | 原顯示字串 | 原文實際是 |
|---|---|---|
| `rotator-cuff-tendinopathy` | 「Youth swimmer shoulder prevalence」 | 跨生涯期**訓練量**系統性回顧（Feijen 2020），不是青少年盛行率研究 |
| `rotator-cuff-tendinopathy` | 「Shoulder strengthening programme **protective effect**」 | 終點是**力矩與平衡**（Tavares 2025），沒測傷害發生率 |
| `shoulder-multidirectional-instability` | 「**Arthroscopic vs open** MDI repair outcomes」 | 治療**綜述**（Ruiz Ibán 2017），不是術式比較 |
| `swimmer-dental-erosion` | 「Mouthguard fluoride/CPP-ACP in vitro **protection**」 | **結論相反**：保護來自牙托本身，含氟與 CPP-ACP 各牙托組之間**無顯著差異** |
| `starting-block-impact` | 「Epidemiology NCAA Swimming and Diving」 | 只涵蓋**男子**項目（Boltz 2021），族群邊界被抹掉 |
| `diving-cervical-injury` | 「**SAGE** 2021」 | SAGE 是出版商，期刊為 **Global Spine J** |
| `cold-water-shock` | 「Cold Water Immersion Syndrome」 | 完整題名含 **and Whitewater Recreation Fatalities**——族群是激流泛舟死亡個案，不是泳者 |
| `exertional-sudden-cardiac-death` | 「Athletic Activity for Patients with **HCM**」 | 完整題名含 **and Other Inherited Cardiovascular Diseases**，涵蓋範圍不只 HCM |
| `drowning` | 「StatPearls: **Drowning**」 | 章名是 **Drowning: Clinical Management** |
| `female-athlete-triad` | 「JWSM **systematic review**」 | 原題為 **a Review of Current Literature**（Buchanan 2025） |

**十筆裡有四筆改變的是可外推範圍**（激流泛舟 ≠ 泳者、男子 ≠ 全體、HCM ≠ 全體遺傳性心血管疾病、訓練量綜述 ≠ 青少年盛行率），一筆**方向完全相反**（牙托塗氟）。這一筆已連帶改掉 `swimmer-dental-erosion` 的 `prevention` 內容——原本寫成塗氟／CPP-ACP 的額外效益，實際上唯一那篇離體實驗的各牙托組間無顯著差異。**顯示字串錯了不會觸發任何檢查，只會被下一個人照抄。**

#### 錯誤 27：`poolside-slip-fall` 全篇寫「ANSI/NFSI B101.1」、沿革記為「2009 初版 / 2022 改版」 — **兩者皆錯**

追版本時才發現：**NFSI 於 2006–2019 年間是 ANSI 認證的標準制定組織，2020 年終止與 ANSI 的關係轉為獨立 SDO**。所以 2020 版起 designation 是「NFSI B101.1」，**現行 2022 版根本不是美國國家標準**——只有 2009 初版是。援引時借用 ANSI 的權威層級是實質誤導。連帶兩處：標題在改版時由 Common Hard-Surface Floor **Materials** 改為 Hard-Surface **Walkways**（原登錄把 2009 版標題掛在 2022 年份下），沿革漏掉 2020 版、實為三版。門檻值本身經覆核未變（中等級距原文為 0.40–**0.59**，原寫 0.40–0.60）。

`src.ansi-nfsi-b101-1` 的 slug 保留初版寫法只作機器鍵（id 是穩定鍵不是主張），但 display／title／url／notes 全部改正。

#### 錯誤 28：「溺水復甦先 5 次人工呼吸」掛在 ILCOR/AHA 名下 — **錯，那是 ERC 的數字**

`shallow-water-blackout` 原本這筆是 🔴「具體版本待查」，`acute` 寫「溺水演算法：先 5 次人工呼吸再胸外按壓」。查下去發現兩大復甦機構**共識的部分是通氣優先**（CPR 須含人工呼吸而非僅胸外按壓），**分歧的是起始次數**：AHA／AAP 2024 是 **2 次人工呼吸接 30:2**（ABC 而非一般心停的 CAB），**5 次是 ERC**，理由是先克服水造成的呼吸道阻塞。

過程中有個值得記的岔路：一份 AAP News 的二手摘要寫「five initial rescue breaths」，跟其餘三個獨立二手來源（AHA newsroom、ACLS 訓練通報、Red Cross guidelines database）矛盾。**原文全文在付費牆後**，`ahajournals.org`／`cpr.heart.org`／`publications.aap.org` 對 WebFetch 一律 403，只有 PubMed 摘要拿得到、而摘要不含序列數字。最後採多來源交叉一致的 2 次，**並把「未經原文逐字核對」寫進 `pending_verification`**，同時新增一條 `contested` 記錄 AHA／ERC 的分歧。這筆 🔴 → 🟢，但綠的是「通氣優先」這個主張，不是那個數字。

#### 一筆不是誤讀、是來源不合格：`groin-adductor-strain` 的「Coast Sport」

顯示字串「Adductor strengthening / load management (Coast Sport)」指向一個物理治療診所網頁，**無 URL、無作者、無年份、不可重取**，標 🟠 卻又沒有 `observation_basis`——兩種證據等級都不成立。搜同主題時直接撞到該掛的兩篇：Thorborg 2023 的 J Athl Train 臨床概念綜述（PMID 35834724）與 Harøy 2019 的集群隨機試驗（PMID 29891614）。已用這兩篇取代，這是這批唯一真正的**升級**。

順帶把預防欄的「Copenhagen 內收肌離心訓練」補上族群邊界：**唯一的高品質預防試驗做在男性足球員身上**（盛行率 13.5% vs 對照 21.3%、風險低 41%），且終點是 OSTRC 自述問題盛行率而非失訓傷害。蛙泳是水中閉鏈、無地面反作用力、無衝刺變向，不得直接外推。

#### 兩筆「指定」而非「比對」，已明寫於 notes

`red-s` 的 IOC 共識與 `female-athlete-triad` 的 ACSM position stand，顯示字串都**沒標版本**。這兩份文件都有可枚舉的版本集合（IOC 2014／2018／2023；ACSM 1997 Otis 版 PMID 9140913／2007 Nattiv 版 PMID 17909417），版本不同結論也不同。處理方式是**指定為現行版**，但在 `notes` 裡明寫「這是依『現行版』所做的**指定**而非逐字比對出的匹配」——與識別碼比對出來的那批不是同一個確信等級。這條沿用 `src.swimmers-knee-epidemiology-sr` 墓碑當時定的規矩：**沒有對得上的欄位就把論文掛上去，是捏造歸因。**

#### 順帶補的兩處內容

`diving-cervical-injury` 的深度門檻原本只有兩個（1.35 m 競賽出發／2.74 m 一般跳水），STA 通告其實給了**三個**——漏掉的是**教學跳水 1.8 m 且前方淨空 7.6 m**，對這個專案是最貼近實務的那一個。已補上並標明三者對應三種情境。`swimmer-ankle-foot-overuse` 的 Vasiliadis 顯示字串也是改寫題名（「Stress fractures in swimmers: systematic review」），已換回原題。

#### 收尾狀態

`gap_report.json` 的 `unlinked_records` 152 與 W003 對齊，`unused_taxonomy_values` 維持 7。剩餘 155 WARN 全是內容工作，不是登錄債：**W003 152**（孤兒記錄，內部連結問題）、**W008 3**（不該歸零，`src.lee-2008` 卡在相位模型的登錄層決策＝錯誤 23）、**W001 0**（technical-analysis 那筆空 `cross_ref_ids` 補上後歸零）。W011 已於同日歸零（見下）。

---

### ▶️ 上一輪：`action_status` 升級路線的第一筆試點：去抓原文，結果**沒升成任何一筆，但抓出兩個實質資料錯誤**。453 WARN、0 ERROR、235 tests OK

上一段結論是「真正的下一步不是改標記，是查文獻」。這輪就實跑一筆，驗證這條路走不走得通。挑最接近升級門檻的 demand——它們的 `assessment_note` 都指向同一個阻礙（單一研究未經重複驗證，這個補不了），但其中兩筆另外自承了**轉錄缺口**（「本專案未轉錄兩數各自對應的條件」／「未逐字轉錄受試人數、量測協議與族群」），那是抓得到原文就能關掉的。

`efetch` PMID 33641596／26839604／41076906 拿到摘要逐字比對。**結論：一筆都沒能升 `ready`**（相位專項量測的重複驗證要求沒被滿足，W020 (b) 正確擋住），但比對過程翻出兩處錯誤——**兩處都不是漏寫，是寫錯了還讀起來很合理**。

#### 錯誤 24：`free.pull.upper-trunk-rotation-hand-velocity` 這筆**拉水相**記錄裡，同時放著拉水相和推水相的數字 — **錯**

原 `value` 寫「28% 與 19%（原文報告的兩個貢獻比例；本專案未轉錄兩數各自對應的條件）」。抓到原文才知道那不是「同一件事的兩個數」：**28% 是拉水相、19% 是推水相**，相位不同；而原文第三個數字——回臂相也是 19%——量的是**前向**速度，連終點方向都跟前兩個相反。

一筆 `phase: pull` 的記錄沒有理由收著推水相的數字。已改成只留 `28%（拉水相）`，`quantity` 補上**後向**，`extrapolation_boundary` 寫明另兩個數不得搬進本筆。**三個數字裡有兩個是 19%，混用不會被任何檢查發現**——這是為什麼邊界要寫成散文而不是只靠欄位。

#### 錯誤 25：把**體節旋轉**的功率貢獻百分比，寫成**關節動作**的貢獻 — **錯**（同一個誤標在兩個檔案裡）

Kudo 等人的功率分解，單位是「手部受力 × 各**體節旋轉**所誘發的手部速度」的內積。所以 32%／37%／31% 是**胸廓、上臂、前臂三個體節**的貢獻。canonical 兩處都把它讀成關節動作：

| 位置 | 原文寫法 | 問題 |
|---|---|---|
| `stroke-demands.yaml` `free.push.three-component-power-contribution` | 數字直接對到 `action_ids` 的胸廓旋轉／肩內收／肘伸展 | 上臂體節旋轉 ≠ 肩內收，前臂體節旋轉 ≠ 肘伸展 |
| `technical-analysis.yaml` `free.tech.16`（標題／summary／mechanism／evidence 四處） | 「32%、83%、−15%，**以肩內收為主**」「32%、37%、31%，**由胸廓旋轉、肩內收與肘伸**共同產力」 | 同上，且拉水相「肩內收主導」是本專案從 83% 自行推的，原文沒這句 |

**麻煩的地方是原文確實有一句關節層級的話**（推水相中胸廓滾轉、肩內收與肘伸展同等重要）——所以誤標讀起來完全順，而且「剛好」跟數字對得上。但那句是定性描述，**不是這三個數字的出處**。兩處都已改：數字標明體節層級，原文那句定性描述另行標註，並寫明兩者不得互相代換。同時記下拉水相是 32%／83%／**−15%**（負值），形狀跟推水相完全不同，換過去會把「三者接近」的結論整個顛倒。

**這正是 `action_reference_frame`／W018 存在要防的錯誤類型**，但它們防的是欄位層級的參考系混用，防不了散文裡的層級滑動。目前沒有機器閘能擋——只能靠「引用數字前回去看分解單位是什麼」。

**順帶把兩筆來源升級**：`src.kudo-2021`（PMID 33641596）與 `src.cortesi-gatta-2015`（PMID 26839604）原本 `unverified` 的理由都是「完整作者清單未逐字轉錄」，efetch 一次補完，兩筆轉 `verified`（`src.kudo-2021` 作者姓氏 Mastuda 依原文刊載拼法保留，不擅自更正）。

**試點的結論**：查文獻這條路走得通，但**產出不是升級，是校正**。66 筆 demand 逐筆抓原文的預期收穫應該按「找出誤讀」而不是「推進 `action_status`」來估——後者受制於重複驗證，多數筆數在可見未來都會停在 `provisional`。

---

### ▶️ 更早一輪：`action_status` 這條軸開工前先盤點，結果是**不能開始升級**：這欄位目前幾乎不帶獨立資訊（54 筆 `ready` 全是 `claim_status: supported`），真正的判斷只活在 4 段散文裡。已補上逐值 `criterion` ＋ **W020** 擋住機械式翻牌。453 WARN、0 ERROR、226 → **235 tests**

**盤點結果（74 筆 `provisional`）**：`stroke-demands.yaml` 66、`interventions.yaml` 7、`muscle-groups.yaml` 1。但真正該看的是**交叉表**：

| 檔案 | action_status | claim_status | 筆數 |
|---|---|---|---|
| `actions.yaml` | ready | supported | 33 |
| `muscle-groups.yaml` | ready | supported | 21 |
| `muscle-groups.yaml` | provisional | partially-supported | 1 |
| `interventions.yaml` | provisional | partially-supported／disputed | 7 |
| `stroke-demands.yaml` | provisional | partially-supported／disputed | 62 |
| **`stroke-demands.yaml`** | **provisional** | **supported** | **4 ← 只有這裡有獨立判斷** |

**`ready` ⟺ `claim_status: supported`，128 筆裡只有 4 筆例外。** 也就是說 `action_status` 現在基本上是 `claim_status` 的鏡像複本。**如果照原訂計畫直接開始「升級 provisional」，最省事、最說得通、而且完全錯誤的做法就是把它對齊 `claim_status`——翻掉那 4 筆，於是全庫唯一做過獨立行動判斷的記錄被抹掉。** 這是接手時最容易踩的一腳，所以先擋起來再說。

**那 4 筆例外把判準寫出來了**（`back.catch.shoulder-rotation-reversal`、`back.pull.forearm-orientation-over-path-shape`、`back.up-kick.hip-flexion-with-knee-extension`、`fly.arm-catch.elbow-flexion-with-rotation-reversal`），四段 note 講的是同一件事：

> 解剖來源支持**關節命名與一般可用能力**（所以 `claim_status: supported`），
> 但沒有**該泳式的相位化運動學／肌電／推進力量測**（所以不得據此開處方，`action_status` 維持 `provisional`）。

兩條軸因此是分開的：`claim_status` 問「這個宣稱有沒有證據」，`action_status` 問「能不能照著開處方」。**`supported` 不蘊涵 `ready`；反向才成立。**

**已做的三件事：**

1. **`_taxonomy.yaml#action_status` 補逐值 `criterion`**（比照 `certainty` 的作法）。原本整個欄位只有一句「可否據以行動」，`ready` 與 `provisional` 的分界沒有任何成文判準——任何人要升級都只能自己重新逆推那 4 段散文。同時寫明 `demand` 層的預設值就是 `provisional`，以及 definitional 記錄（`movement.action.*`／`movement.muscle.*`）為何不受相位量測要求限制：它們的可行動內容就是定義本身。
2. **新增 W020**，兩條都是**必要條件**：(a) 全層 `ready` ⟹ `claim_status: supported`（不得在證據未定的宣稱上開處方）；(b) demand 專屬 `ready` ⟹ `measurement_conditions` 非空（升 ready 須有該相位的專項量測自證，**只改標記不算升級**）。實資料 0 筆——這是防未來漂移的閘，不是揪出了什麼，不誇大。
3. **刻意不檢查反向**（`supported` 卻 `provisional`）。專門寫了 `test_supported_but_provisional_is_not_flagged` 把這個決定釘住：報它等於逼人去消滅那 4 筆唯一做對的判斷。

**證偽做過了**：把 (a) 的判斷式短路成 `if False` → 3 條紅；把 (b) 短路 → 3 條紅。9 條新測試，總數 226 → **235**。

**這是本次連續第三次遇到同一個形狀的病**：W002 狀態在顯示字串、W008 作廢狀態在 `display`、W020 行動判斷在 `assessment_note`——**判斷做過了，但只留在人讀文字裡，下一輪就被當成待補的空格填掉**。前兩次是事後補救，這次是動手前先攔下來。

**所以 `action_status` 升級軸的真正下一步不是改標記，是查文獻**：66 筆 demand 每筆的 `diagnostic.assessment_note` 末段已寫明缺什麼（多半是「該泳式該相位的分節段運動學」或「相位化肌電」）。那是研究待辦清單，一筆一筆補量測 → 補 `measurement_conditions` → 才輪到動 `action_status`。**W020 (b) 現在會擋住跳過中間步驟的做法。**

---

### ▶️ 再更早：W008 收尾 **4 → 3**：逐筆讀完四筆孤兒的真身。只有 1 筆該轉墓碑，1 筆是**會被照抄的錯誤歸因**（已補正），另 2 筆是真文獻但**接不上去的理由是登錄層缺口，不是沒人去寫**。WARN 454 → **453**，0 ERROR、226 tests OK

**W008 不會歸零，也不該歸零。** 剩的 3 筆全是真實已驗證文獻，狀態是「等著被掛上主張」——把它們硬接到不對的條目上只會製造錯誤歸因，比留著警告糟得多。

| source_id | 這次查到什麼 | 處置 |
|---|---|---|
| `src.swimmers-knee-epidemiology-sr` | `display` 只有一句中文類別描述「游泳膝傷流病系統綜述」，**無作者、無年份、無識別碼** | → **`retracted` 墓碑**。它不是「查不到的文獻」，是**從來沒有指涉對象的登錄** |
| `src.gonjo-2018` | efetch PMID 30694108 核對：`title`／`authors`／`year`／`container` **全部正確**，錯的只有 `display` 寫「Gonjo et al. 2018」 | → **只補正 `display`＋`notes`**。不轉墓碑（真文獻）、不改 ID（穩定鍵不是事實宣稱，且無條目引用它） |
| `src.lee-2008` | 抓到逐字摘要，**不能接**（見下） | 留 W008，等登錄層決策 |
| `src.liu-2025-core-meta` | PMID 41219810，青少年泳者核心訓練 SR+MA，metadata 完整無誤 | 留 W008，等 periodization／dryland 主題有條目時掛上 |

**`src.swimmers-knee-epidemiology-sr`：沒有拿「前人搜不到」當結論。** `breaststrokers-knee.yaml:89` 原本寫著「至今未能定位到實際文獻…不得引用其存在」，本次仍照專案規則重查一輪：PubMed esearch 三組關鍵字 → 候選 PMID 41342747／33010194／21893484／35291633／30787648／27409075 逐篇讀摘要。其中 **PMID 41342747**（Li & Liu, *J Sports Med Phys Fitness* 2026;66(1):82-91，45 年游泳肌骨傷害 SR+MA，n=10,973，**膝傷見於 34/94 篇＝36.1%**）確實是一篇涵蓋膝傷的游泳流病系統綜述。**但我沒有把它掛上去**——佔位字串沒有任何欄位能與它比對，掛上去等於憑空造出歸因（`CLAUDE.md`：人名歸因是高風險幻覺區）。這篇的資訊寫進墓碑 notes 保存，日後真要用**以其真實身分登錄新 slug**，不得回填墓碑。

**`src.gonjo-2018` 是活性風險，不是紀錄瑕疵。** 顯示層寫「Gonjo et al. 2018」而實體是 Nicol/Ball/Tor 2021 — 任何人讀顯示字串都會把這篇引成 Gonjo 2018，**錯誤歸因會從這一格擴散出去**。這類 `display` 與 `authors`／`year` 互相矛盾的登錄應該被當成 bug 修，而不是等有人來引用時才發現。

#### 錯誤 23：把 `src.lee-2008` 當成「找個談 body roll 的主張接上就好」的寫作任務 — **錯**

上一段那張表我自己寫的處置是「找 technical-analysis 裡談 body roll 角度而缺來源的主張接上」。抓到逐字摘要後這句站不住：

> Lee JB, Mellifont RB, Winstanley J, Burkett B. (2008). *Body roll in simulated freestyle swimming.* Int J Sports Med 29(7):569-573. PMID 18027307
> 11 名精英自由式泳者，**custom built swim bench（陸上台架，不是游泳）**；頭／胸／髖三維運動學。換氣划手：頭 roll 出現在**推進期的 30%（男）／28%（女）**，胸 42%／43%，髖 43%／40%。不換氣時序為髖→胸→頭（兩性皆同）；換氣時頭**先於**髖與胸。不換氣時男性髖 roll 遠早於女性；女性髖與胸幾乎同時。最大 roll 角度隨性別與換氣與否而異。

**接不上去的是登錄層，不是寫作。** 它的端點是「佔推進期的百分比」，這是**台架自訂的相位建構**，在 `_taxonomy.yaml#phase_model` 裡沒有對應登錄值（現有五個：`descriptive`／`race-club-6phase`／`kudo-power-phase`／`event-window`／`heinlein-2010-phases`）。硬掛到現有那筆 `descriptive` + `phase: entry` 的 `movement.demand.free.entry.shoulder-line-roll-peak` 上，等於把台架的百分比讀成入水期的角度——taxonomy 明文禁止的跨模型換算（「三者的界線定義各不相同，不得互相換算或並列比先後」）。

**這與交接單 B 項（udk 上踢→下踢交界要不要開登錄鍵）是同一類決策**，都是「要不要為一個新的相位建構開受控詞彙值」，不是可以順手寫掉的內容任務。**這也解釋了為什麼動作圖譜試點的 9 顆種子有 8 顆找得到家、剩這一顆找不到**——不是素材不夠，是相位模型的登錄粒度擋住了。

---

### ▶️ 上一輪：W008 孤兒來源 **18 → 4**：14 筆是故意不該有人引用的墓碑，改用機器鍵 `verification_status: retracted` 表示，並新增 **E013** 守住這個 fail-open 欄位。WARN 468 → **454**，0 ERROR、226 tests OK

**問題不是「這 18 筆漏接來源」，是「已作廢」這個狀態只寫在人讀字串裡。** 打開 `_sources.yaml` 看，18 筆裡有 14 筆的 `display` 開頭就是【查無此文獻】／【佔位字串，非真實文獻】／【重複登錄，已解除】／【非可引用來源，已解除】——先前有人查證過、判定不可引用、把它們從條目上拆下來，但**沒有任何機器鍵記錄這件事**，於是驗證器每次都把墓碑當成「該接的孤兒來源」報一次。這正是本專案的老毛病（`W002` 是同一形狀：狀態在顯示字串、機器鍵沒跟上）。

- **墓碑不刪、要留**：它們的作用是擋住同一筆假來源被重新登錄。刪掉等於把查證結果丟了。
- **`verification_status` 原本是隱性二值 enum**（553 筆全有此欄，`verified` 183／`unverified` 370），從未登錄進 `_taxonomy.yaml`、也沒有任何檢查器守。**加第三值 `retracted`，同時把整個欄位補登錄成受控詞彙**（`_taxonomy.yaml#fields.source_verification_status`），W008 跳過 retracted。
- **配 E013（ERROR 不是 WARN）**：理由與 E012 同型——這欄位**打錯字會 fail-open**。`retracted` 少一個 `ed`，那筆墓碑會靜默回到 W008 名單，被下一個人當成「該接的來源」而去引用一筆已判定查無此文獻的東西。缺欄位也算 E013（實測揪出兩個 fixture 從來沒寫這欄）。

| 產出 | 前值 | 現值 |
|---|---|---|
| W008 | 18 | **4** |
| WARN 合計 | 468 | **454** |
| ERROR | 0 | **0**（E013 新增，實資料 0 筆） |
| tests | 222 | **226** |

**剩的 4 筆是真孤兒，不是墓碑**，且各自要不同處理（下一段的工作）：

| source_id | 狀態 | 該怎麼處理 |
|---|---|---|
| `src.lee-2008` | 真文獻（PMID 18027307，Lee 2008 *Body roll in simulated freestyle swimming*） | 找 technical-analysis 裡談 body roll 角度而缺來源的主張接上 |
| `src.liu-2025-core-meta` | 真文獻（PMID 41219810，青少年泳者核心訓練 meta） | 對 periodization/dryland 的核心訓練主張 |
| `src.gonjo-2018` | ⚠ **metadata 內部矛盾，先別引用** | `display` 寫「Gonjo et al. 2018」，但同筆的 `title`／`authors`／`year` 是 **Nicol E, Ball K, Tor E (2021) *The biomechanics of freestyle and butterfly turn technique in elite swimmers*，PMID 30694108**。人讀名與識別碼指向兩篇不同論文，**先查清楚原本要引的是哪一篇**再決定改 metadata 還是拆成兩筆 |
| `src.swimmers-knee-epidemiology-sr` | 佔位字串但**沒**被查證過（`display` 只寫「待 WebFetch 核實」，無識別碼） | **不可比照那 14 筆標 retracted**——那 14 筆是查過才判死的，這筆沒查過。要嘛查證後升 verified，要嘛查無後才標 retracted |

**順手修掉一個自己造成的假訊號**：把 `source_verification_status` 登錄進 `_taxonomy.yaml` 之後，`build_indices.py` 的 `unused-taxonomy-values` 從 7 跳到 **10**——因為 tag 反向索引會把 taxonomy 每個欄位都建成條目標籤欄位，而這三個值出現在 `_sources.yaml` 不在條目 tag 上，於是永遠是空的假死標籤。加了 `NON_ENTRY_TAXONOMY_FIELDS`（目前只有這一個欄位）排除，回到 **7**。**這是「新增檢查時要一起看它對別的報表做了什麼」的實例**——如果只看 W008 掉了就收工，會留下三筆永久假缺口。

**證偽做過了**（本專案「commit + tests pass ≠ 實際生效」的固定動作）：把 `retracted_source_ids()` 改成回傳空集合 → `test_retracted_source_is_not_an_orphan` 立刻紅；把 E013 的判斷式短路成 `if False` → 另外兩條立刻紅。測試端 `_run()` 的呼叫點也已同步改成傳 `retracted_ids` 並呼叫 `check_source_verification_status`，**沒有再造第五份複本**。

---

### ▶️ 上一輪：W002 顯示字串 → `source_ids` 遷移：**123 → 37（−86）**，全數落在 `health/drafts/*.yaml` 的 `references[].citation`。0 ERROR、WARN 554 → **468**、222 tests OK

| 產出 | 前值 | 現值 |
|---|---|---|
| W002（有來源顯示字串但缺 `source_ids`） | 123 | **37**（−86） |
| W008（`_sources.yaml` 孤兒來源） | 18 | **18**（未動，見錯誤 22） |
| W001 ／ W003 ／ W011 | 1 ／ 349 ／ 63 | 1 ／ **349** ／ 63（皆不變） |
| WARN 合計 | 554 | **468** |
| `gap_report.json` `unlinked_records` | 349 | **349**（＝W003，未分岔） |

**做法是識別碼比對，不是字面相似度**：對每一條 `citation` 顯示字串抽 PMC／PMID／DOI，去 `_sources.yaml` 的三個反向索引（`bypmc`／`bypmid`／`bydoi`）解析成 `src.<slug>`。**86 筆全部唯一命中，零多重命中**（`filled 86 multi 0 missed 37`）。其中 27 筆的 slug 是人名式命名（不是 `src.pmcNNNN` 這種自解釋型），這 27 筆**逐筆開 `_sources.yaml` 對標題確認**過才寫入——slug 名對不上不代表錯，但也不能靠 slug 名判對。

**寫入格式安全**：這 123 行全部是單行 inline flow map（`- { citation: "...", certainty: 🟢, verified: true }`），所以插入位置固定取該行最後一個 `}` 之前，格式與註解不會被 YAML round-trip 重排。改的是 `drafts/`，`canonical/health/injuries.yaml` 由 `build_injuries.py` 重生。

**剩下的 37 筆是什麼**（清單在 `C:/tmp/miss.txt`，下輪要重跑就重跑那支 heredoc）：兩類——① 顯示字串裡根本沒寫可解析識別碼（只有作者＋期刊＋年份，例如「Prevention of spinal cord injuries in swimming pools, PubMed 9267915」這種舊 PMID 沒進註冊表的）；② 有識別碼但 `_sources.yaml` 裡沒登錄。**②要先註冊來源才能接，①要先查到識別碼**——都不是機械遷移，是查證工作。

#### 錯誤 22：把「W002 與 W008 是一體兩面、一起做兩個數字會同時掉」當成已知事實 — **錯**

交接單 C 項（line 544）寫「W002／W008 是一體兩面（顯示字串沒遷 `source_ids` → 註冊表那頭就沒人引用 → 報孤兒來源），**應該一起做而不是分兩輪**」。這句的**前半（因果機制）是對的，後半（推論這批會同時掉）是錯的**——實際填完 86 筆之後 **W008 紋風不動，還是 18**。

原因：86 筆命中的來源**本來就已經有別的條目在引用**（所以不在孤兒名單上）；而那 18 筆孤兒來源**沒有任何一條 W002 顯示字串指向它們**。兩個集合是不相交的。

**這是假說被推翻，不是執行失誤**——但錯在我把它當成「已知」而不是「待驗」，所以在動手前沒設任何檢查點。**下輪 W008 要當獨立題目處理**：先開那 18 筆看它們是誰、當初為什麼被註冊卻沒人引用（可能是內容被刪但來源沒清、也可能是註冊了還沒寫進條目），再決定是補引用還是下架。

---

### ▶️ 更早：W003=349 三類分佈重跑：Class ① 38、Class ② **0**、Class ③ **311**（其中純 258、局部 53）。C 項表與預測一致，未動任何 canonical，數字前後無變化

| 產出 | 前值（W003=397 表） | 現值（W003=349 表） |
|---|---|---|
| Class ①（`links` 全空） | 38 | **38**（不動：Class ② 填 ids 不影響 links 形狀） |
| Class ②（`cross_ref` 散文＋ids 空） | 32 | **0**（上一輪 commit `73daa3d` 已清空） |
| Class ③（無關聯欄位／有 links 但非 ID 邊） | 327 | **311**（−16，technical-analysis 因新入邊離開孤兒名單） |
| 合計 | 397 | **349**（−48：Class ② 33 筆填出邊 + 該 33 筆對應 66 條 target 之中 16 條原本落在 C3） |

**這一輪只做重跑對表，沒動 canonical**：`validate.py`／`build_indices.py`／`build_knowledge_map.py` 都不必重跑（0 ERROR、WARN=554、W003=349、`gap_report.unlinked_records`=349 全與上一輪落地一致，因為只有 HANDOFF 和一個新的一次性工具檔異動）。

**Class ③ 內部拆兩層看有價值**（都是孤兒，但形狀不同）：

- **純孤兒 258 筆**：條目根本沒寫 `links:` 區塊，也沒 `cross_ref` 散文。要處理只能是「本來就該獨立」或「補內容工作」。
  - technical-analysis 72（前 88，−16）／psychology 70／teaching-errors 52／water-sense-levels 26／l-indicators 13／injuries 11（category 骨架 8＋無 `links` 塊的 3 筆 draft）／taper 9／zones 3／actions 1／perception.free 1。
- **局部孤兒 53 筆**：`links` 塊有寫，但填的都不是條目 ID——不是詞彙表值（`development_stages`）就是散文（`perception_link`）。**沒被算成邊是對的**（錯誤 18 已把 fail-open 兩類拿掉），但也提醒：它們**不是「什麼都沒連」**，只是連的東西不算條目 ID。
  - breathing 21（framework 3／physiology 5／regulation 6／safety 2／training 5，全 `links.development_stages: [...]`）／periodization/dryland 9／periodization/structure 9／periodization/zones 9／periodization/taper 1／health/injuries 4（`perception_link` 散文：`cold-water-shock`／`drowning`／`shallow-water-blackout`／`sipe`）。

**沒犯錯，但一件跟上一輪的敘述要對回來**：上一輪 HANDOFF 的「Class ③ ~311」預測是拍腦袋的（原文自己也標「未實跑」），這一輪實跑確認就是 311。**這是「預測 vs 實測相符」的第一次紀錄**，不是新錯——但**同樣一次都算，如果先前每次都做這個對表，錯誤 21（預測 41 實測 38）就會早一輪抓到**。

**下一個佇列項目（2026-09-04 更新）**：W002 大宗已遷（123 → 37），剩 37 筆屬查證題。W008 已從 18 降到 **4**（14 筆墓碑改標 `retracted`）。**剩的四筆各要不同處理，逐筆說明見本檔最上方那張表**——尤其 `src.gonjo-2018` 的人讀名與識別碼指向兩篇不同論文，先查清楚再動。之後是 `action_status` 從 `provisional` 升級（依各筆 `diagnostic.assessment_note` 末段判定）。

**（以下為 2026-09-04 早前的判斷，接線債部分仍成立）**：Class ② 已清，Class ① 依錯誤 20 判斷已不能接（injuries 25 筆 all-None 補連結＝發明臨床主張；ADM 12 格四鍵目標檔無合法目標；periodization/structure 1 筆同理），Class ③ 補連結是內容題不是接線題。**接線債本階段清完**，下一段該做 W002＋W008（顯示字串未遷 `source_ids` 與孤兒來源，一體兩面）或 `action_status` 升級（依 `assessment_note` 判定）。兩件都要動 canonical，會觸發完整收尾（build_injuries／validate／build_indices／build_knowledge_map／tests／sync）。

**分類器留在 `tools/classify_w003_orphans.py`**：一次性工具，讀 `reports/validation_report.md` 的 W003 名單，回過頭去對每一條開 YAML 看 `links` 形狀與 `cross_ref` 有無。**若下輪要再對一次表，改跑這個腳本即可**，不用重寫。

---

### ▶️ 更早：Class ② 清空：teaching-errors 33 筆章節號 → `cross_ref_ids` 對應完成，**W003 397 → 349（−48）**，`indices/gap_report.json` 的 `unlinked_records` 同步為 **349**。0 ERROR、WARN 602 → **554**、222 tests OK

| 產出 | 數字 |
|---|---|
| `teaching-errors.yaml` 有 `cross_ref` 散文但 `cross_ref_ids` 空的 33 筆全部填上 | free 9 ／ back 1 ／ breast 3 ／ fly 10 ／ udk 1 ／ starts-turns 9 |
| W003（孤兒條目） | 397 → **349**（−48） |
| WARN 總數 | 602 → **554** |
| `indices/gap_report.json#unlinked_records` | 397 → **349**（與 W003 相等，同函式，未再分岔） |
| 測試 | **222 passed／8 subtests** |
| technical-analysis.yaml 剩餘孤兒 | 88 → **72**（−16，因獲得入邊） |
| teaching-errors.yaml 剩餘孤兒 | ~84 → **52**（Class ② 33 出邊完成；Class ③ 52 未動） |

**接法**：讀每一筆 `err.public.misconception` 與 `correct_concept`，比對 `technical-analysis.yaml` 的 `points[].title` 挑對應機制條目，不靠章節號字面相似度。這批 33 筆全部指向 `{stroke}.tech.N`（未借用其他 err 或 drill），因為原散文寫的都是「技術分析 §…」。**已驗證每個 target ID 存在**（33 × 1–4 個 target = 66 條 ids，全 hit）。**接完後仍有 45−12−33=0 筆 cross_ref 散文缺 ids**——這批 Class ② 已清空。

**個別對應理由（挑要點）**：

- `free.err1`（高肘回臂是唯一正確）→ `free.tech.32`（三層能量光譜）＋ `free.tech.4/5/6`（Hip / Shoulder / Hybrid 三種驅動風格）；散文寫「三種風格對應三種回臂策略」，兩層都對得上。
- `free.err15`（主動轉髖）→ `free.tech.15`（肩胛肌群啟動旋轉——菱形肌是主動發動者、髖被動跟隨）；正解直接推翻誤區。
- `starts-turns.err7`（仰式旗幟計步）→ `starts-turns.tech.23`（**仰式**轉身計步需分速度標定），**刻意不掛 `tech.20`**（那是自由式翻滾計步，同 err 20：機器鍵不多講一件事的原則）。
- `starts-turns.err9`（推牆力道越大越好）→ `tech.17`（速度損失最小化）＋ `tech.18`（流線型觸牆前完成）＋ `tech.22`（力向量對齊重心）；正解列了三個優先順序，三個都掛。
- `starts-turns.err4`（仰式起跳拱背）→ `tech.14`（髖部高度是核心）＋ `tech.16`（臀部先出水再蹬腿）；**刻意不掛 `tech.15`**（Backstroke Ledge，那是器材效益不是拱背議題）。
- `fly.err8`（流線型海豚踢＝蝶腿訓練）→ `fly.tech.6/7/8`（兩踢功能不對稱＋第一踢＋第二踢）；正解點名「兩踢時機結構」，三筆一起掛才完整。

**沒犯錯，但兩件跟提示不一致要記著**：

- **佇列項目 1（health/drafts 剩餘 links）本輪動手前已是空集合**。掃 48 個 draft 的六個 link 欄位：技術 link 有 prose 且 ids 空的一筆都沒有——三筆 starts-turns 已於上一輪接完，其餘要嘛 prose 是 `~`／全 None、要嘛 mechanism_link 指向框架概念（`breaststrokers-knee`／`swimmers-shoulder`）依錯誤 20 判「該保持空」、要嘛 perception_link 點名 L 級但 `water-sense-levels.yaml` 沒有 stroke-agnostic L 級實體依規定不填。**跳過並記錄**：接線債本輪已無可做。
- **佇列項目 2（重跑三類孤兒分佈）在 commit `4e72608` 已做完**，HANDOFF C 項的表已是 W003=397 時點的分佈（Class 1=38、Class 3=327），非提示所寫的 W003=347 舊時點。**佇列項目 3 才是最上面實際還沒做完的**，本輪動的就是它。

**W003 剩下的分佈預期**（未實跑，供下一輪動手前先重跑對表）：Class ①（links 全空）38 未動；Class ②（cross_ref 散文＋ids 空）32→**0**；Class ③（無關聯欄位）327 → 327 − 16（technical-analysis 因入邊減少）= **~311**。**下輪動手前先真跑一次，別憑這個推測。**

---

## 上一階段狀態（2026-09-03）

### ▶️ 五個相位補上，**動作需求層相位覆蓋 54/59 → 59/59 全滿**，需求 61 → **66**。**「這一格寫不出來」的理由一天內被推翻五次，五次都是缺查找（錯誤 11、12、14、15）**

| 產出 | commit | 內容 |
|---|---|---|
| `starts-turns.breaststroke-pullout` 新需求一筆 | `6157237` | 三種變體差在順序不差在關節；胸椎與腰椎在同一時刻朝相反方向 |
| `udk.down-to-up-transition` 新需求一筆 | `dc58b33` | 可辨識的是髖有沒有拱起、腳有沒有掛下來 |
| `starts-turns.underwater-dolphin-kick` 新需求一筆 | `7b1f26c` | 體位在這一格是被選的，而體位決定同一句「上踢／下踢」對到哪一組關節命名 |
| 驗證器 `cross_ref` 契約擴到 `diagnostic` 層＋回歸測試 | `7af381e` | 補上 6 個區塊的零覆蓋；順帶抓到測試 harness 自己複製了產品迴圈 |
| `udk.kick-initiation` 新需求一筆 | `c81164c` | 可辨識的是第一踢的膝彎多大，不是「什麼時候踢」 |
| `breast.leg-outsweep` 新需求一筆 | `c81164c` | 相位名稱是「外划」，關節內容卻是「伸展」——兩件事都真，本層不裁決 |

**第二次推翻（同一種錯）**：補完 pullout 後，我把新紀律（標缺口前先翻書）套回自己剩下的三個「缺量測」缺口，發現 `src.hall-murphy-2020` **Ch 22 Fundamentals of Dolphin Kick** 同樣是用關節語言寫的——第 188 行整句列出海豚踢的關節組成（踝蹠屈與內翻、膝屈伸、髖屈曲帶少量伸展、腰椎伸展、胸椎屈曲，且全程頭與手臂維持超流線），第 45／61／99 行則指名下踢結束到上踢開始這一段的兩個成分：**髖屈曲**與**腳掛下來（踝蹠屈沒維持住）**，並把後者連到速度損失 38% → 6%。所以 `udk.down-to-up-transition` 也不缺量測。**同一個錯誤在同一天被抓到兩次，代表它不是偶發**：把「我沒查到」記成「這件事沒人量過」是這一層的系統性失效模式，而不是某一格的疏漏。

**錯誤 11：`starts-turns.breaststroke-pullout` 先前被標成「缺相位化三維關節運動學」——錯。** 它缺的是**翻書**。`src.hall-murphy-2020`（Fundamentals of Fast Swimming）Ch 17 的 The Breaststroke Pullout 一整節本來就是用關節語言寫的：腰椎伸展、胸椎屈曲、髖屈、膝屈上限、踝蹠屈、肩伸展、肘先屈後伸、肩胛前伸。這節在庫裡躺了很久，先前四次盤點都沒翻到，而**「我沒翻到」被寫成了「資料不存在」**。這是本輪唯一真正的教訓，比記錄本身重要。

→ **新增紀律：標任一缺口為「缺量測」之前，先實質檢索 `resources/books/`。** 判別法：如果素材答得出關節名，是問法或查找的問題；只答得出距離、速度、時機、策略，才是量測問題。上一輪已寫過這條判別法，但只用在「換問法」上，沒用在「先去翻書」上——判別法對了，執行少了一半。

**這筆記錄承載三個辨識點**（都是相位被判「無內容」時寫不出來的）：

- **三種變體（Combined／Fly-Kick First／Pull-Down First）差在時序，不差在關節組成**：三種都要做同一次海豚踢、同一次拉手、同一次蛙腳，差別只在海豚踢與拉手重不重疊、誰先誰後。因此本層可以完整列出關節而**完全不必裁定哪一種為正**，作法沿用 `set-position` 的「並存的多種架式」先例。這正面回應使用者裁決的第二句——衝突的動作不必裁決，要寫的是怎麼辨識。
- **軀幹在同一時刻朝兩個相反方向**：素材描述挺胸時寫的是**腰椎伸展＋胸椎屈曲同時發生**，而詞彙表對 `trunk.extension` 的定義是「加深腰椎前凸、**同時減少胸椎後凸**」——與素材的胸椎方向相反。所以這裡不是一個整段的軀幹伸展，`action_ids` 同時列 `trunk.extension`（腰椎）與 `trunk.flexion`（胸椎）。同一份清單裡 `trunk.flexion` 還第三次承載「下巴貼胸」的頸椎維持屈曲。**三個意思共用兩個動作名，不分節段讀就會讀成矛盾**——詞彙表那句「不標節段就無法驗證」在這個相位是實際發生，不是原則宣示。
- **「圓肩減阻 4%」量的是整體阻力，不是肩胛前伸的幅度**。與本專案另外三個同型陷阱（tuck index 是空間距離、規則的「肩部」是身體方位、水下速度是全身結果量）同一類。

**兩個刻意不寫的東西**：①pullout 的蛙腳，素材說與游進時「大致相同」——這是動作型態可移轉的說法，**沒有任何一層量過兩者的關節角度**，因此不重述蛙腳關節組成也不宣稱相同（沿用 flip 那筆處理仰式翻滾的作法）。②收手時素材用「指尖由朝後轉為朝前」「小指朝下」描述，**手掌朝向不能反推是前臂在轉還是肱骨在轉**，因此不列任何前臂或肩軸向旋轉。

**兩個數字以 `measurement_conditions` 承載，都明寫不得當訓練目標**：膝屈上限約 75°（`endpoint: coaching-threshold`，原文無量測平面／樣本數／方法）、圓肩減阻約 4%（`endpoint: passive-drag`）。使用者裁決「為什麼一定要糾結幾度」在此的落實方式是**照錄但硬綁邊界**，不是隱藏——與 `wall-rotation` 那筆處理 ≥90° 的作法一致。

**`down-to-up-transition` 這筆承載的辨識點**：

- **這一段的任務是「不要把速度丟掉」，不是製造推進**。素材把它列為整個踢腿週期兩個主要減速位置之一（另一個在上踢結束、膝開始屈曲準備下一次下踢，屬另一個交界，不在本筆）。因此**不能用推進感或用力感當判準**——這是本相位與 down-kick／up-kick 最大的性質差異。
- **兩個成分分開看**：髖有沒有屈曲（池畔看到臀部往上拱）、踝有沒有維持蹠屈（腳背有沒有「掛」下來）。合成一個「乾不乾淨」的印象就分不出限制在哪一個關節。
- **`action_ids` 刻意不列踝背屈**：素材說的是「沒有維持住蹠屈」，沒有量到踝是否真的越過中立位。列進去等於把沒量到的位移寫成確定——與 `terminal-down-kick` 對髖內收的處理同一條原則。
- **「維持一個方向」與「往那個方向動」在本層是同一個 action 的兩種使用**，`action_ids` 沒有欄位可區分，只能寫在敘述裡。這是欄位限制，不是內容缺漏。
- **兩個數字照錄但硬綁邊界**：速度損失 38%→6%（`endpoint: swim-velocity`，**n=1 個案、同段落內該泳者第二種踢法的整體平均速度反而較低**，因此不能單獨用來判斷孰優）、髖屈曲建議區間 25–35°（`endpoint: coaching-threshold`，教材自述與年齡有關、無量測平面與樣本數）。沿用 pullout 與 `wall-rotation` 的作法。

**`starts-turns.underwater-dolphin-kick` 這筆承載的辨識點**（第三次推翻，見下方錯誤 12）：

- **這一格獨有的不是踢腿本身，是「體位在這裡是被選的」**。udk 那一式的七個相位把體位當已給定的前提；起跳轉身之後，泳者處在俯臥、側臥還是仰臥，是**規則與策略共同決定**的（蛙式不准連續海豚踢、仰式必須維持仰臥到出水、蝶自可以先側著打再轉回來，`starts-turns.tech.35`）。選了哪一種，就決定了每一拍要用哪一組關節命名。這是它與 udk 七相不重複的唯一理由，也推翻了先前「與 udk 完全重複」的分類。
- **`action_ids` 列髖屈曲＋髖伸展＋軀幹屈曲＋軀幹伸展四項，但它們不是同時發生的四個動作**，而是同一個池畔可見方向在不同體位下對應到的**兩組命名**（`udk.tech.30` 的命名翻轉規則）。**膝與踝刻意不列**——它們的命名繫於節段相對位置不繫於身體朝向，不隨體位翻轉，內容已由 udk 既有記錄承載。
- **體位本身不是關節動作**：超流線姿勢下繞長軸轉到側面或背面是剛體空間重定向，沿用 `flip`／`wall-rotation` 兩筆的同一條原則，刻意不進 `action_ids`。
- **側臥被寫成明寫的缺口，不內插**。教材對側臥只給速度曲線與平均速度，沒有任何關節組成；在俯臥與仰臥之間內插一組命名就是把沒量到的東西寫成確定。**這一格因此同時是一筆記錄與一個缺口聲明。**
- **三個速度數字照錄但硬綁邊界**：俯臥 1.56／側臥 1.64／仰臥 1.70 m/s（`endpoint: swim-velocity`，**n=1 個案**，且教材自己把三者排序寫成「我們相信對多數泳者是典型的」——那是作者推廣不是量測結果）。教材給教練的無儀器觀察法（側臥打腿、看手左右移動幅度與腳離身體線距離）放 `diagnostic`，並明寫它**把兩個空間量當成兩個關節角度的替代指標**、教材沒給一致性或誤差資料，因此只能當分項觀察入口，不得產生角度門檻；其中「6–8 英吋」同樣不進辨識規則。

**錯誤 12：`udk.down-to-up-transition` 與 `starts-turns.underwater-dolphin-kick` 的空白理由都是錯的，錯法與錯誤 11 相同。** 三次都是同一種：**把「我沒查到」記成「這件事沒人量過」**。同一個錯誤在同一天被抓到三次，它不是偶發，是這一層的系統性失效模式。→ **紀律再加一層：標任一缺口為「缺量測」時，理由欄必須寫明翻過哪一本、哪一章；沒寫來源的「缺量測」一律視為未查。**

**錯誤 13（本輪自查抓到，已修）：`udk.down-to-up-transition` 那筆的 `diagnostic` 層我寫成了 `cross_ref:` 而不是 `cross_ref_ids:`——錯。** 依 S4c 分工，`cross_ref` 是**顯示層自由文字**、`cross_ref_ids` 才是機器鍵；我在自由文字欄位裡放了一個 ID 陣列。它沒有被驗證器擋下來，因為 **E006／W001／W006 只檢查 entry 頂層與 `public` 層，不檢查 `diagnostic` 層**（`validate.py:1799`）——也就是說 `diagnostic.cross_ref_ids` 的斷鏈目前**完全沒有人檢查**，這個檔裡另外 4 筆也一樣。已改回 `cross_ref_ids` 與其餘 4 筆一致，並手動驗證三個目標 ID 都解析得到。**待辦：把 cross_ref 契約檢查擴到 `diagnostic` 層**（目前是驗證盲區，不是已知豁免）。

**錯誤 14：`udk.kick-initiation` 先前被標成「它獨有的內容是起踢時機，自變項是速度不是關節；只寫關節組成會與下踢那一格重複」——錯。** 這是同一種錯的第四次，差別只在說法：前三次是「缺量測」，這一次是「這格沒有關節內容」。兩種說法都是**在沒有翻書的情況下對素材下結論**。這一次的素材不在談海豚踢的那一章，而在 `src.hall-murphy-2020` **Ch 25 Freestyle and Backstroke Flip Turns**——一個先前從未被翻過的章節。它第 68 行明寫「起踢延遲越久，第一踢的膝彎越大」，第 122 行還附了同一名泳者仰臥立刻起踢 vs 短滑行的兩張對照照片。

**`udk.kick-initiation` 這筆承載的辨識點**：

- **獨有且屬關節層的內容只有一句：第一踢的膝屈曲幅度是滑行延遲的函數。** 這不是踢腿技術差異，是同一名泳者在同一次測試裡因延遲不同而出現的關節幅度差異。膝屈曲的幅度在整個 udk 那一式**沒有任何一筆擁有**（流線滑行擁有髖中立／膝伸展／踝蹠屈；下踢擁有踝蹠屈；下踢末段擁有髖外旋與膝伸展），因此不重複。
- **只擁有「離牆後第一踢」這個一次性事件，不擁有週期內每一拍的膝屈曲**。後者素材把討論放在上踢結束、準備下一次下踢的交界，而**相位登錄表裡沒有對應那個交界的鍵**，所以它目前沒有歸屬。刻意不順手吸收——那會讓一次性事件替週期性事件背書。
- **起踢時機本身不進本層**：時序在 joint-local 框架裡沒有任何單一關節動作可承載，與 `down-to-up-transition` 對「快速切換」的處理同一條原則。
- **素材對「何時起踢」不一致，本筆不裁決**：教練書四人實測說立刻起踢最快；拖曳測試給的是約 1.9–2.2 m/s 的切換速度，而推牆速度落在 2–3 m/s。兩者相不相容取決於減速多快，而**素材沒給接起兩邊所需的減速曲線**。本層提供辨識方法不選邊——無論採哪種時機，第一踢的膝彎多大都是同一個可看的東西。
- **四人速度計數據與 1.9–2.2 m/s 都照錄但硬綁邊界**（`endpoint: swim-velocity`；前者四人裡有兩人只做兩種條件、無重複次數與誤差交代，後者受試 16 名全為成年男性、量測情境是拖曳非自由推牆）。

**錯誤 15：`breast.leg-outsweep` 先前被標成「它的內容已由別的相位承載」——錯。** 這是第五次。把八筆蛙式記錄的 `action_ids` 全部攤開對照之後可以看到：**沒有任何一筆擁有膝伸展、髖伸展或髖內收**——蛙腿真正產生推進的那幾個關節方向，在整個動作需求層裡沒有歸屬。收腿那筆擁有的全是相反方向（髖屈曲／外展／外旋、膝屈曲、踝背屈），翻腳那筆擁有的是製造腳尖朝外的多關節合成，內划與滑行各自只擁有踝蹠屈。**結構與前四次相同：在沒有把同一式的既有記錄逐筆攤開之前，就對這一格下了結論。**

**`breast.leg-outsweep` 這筆承載的辨識點**（直接落實使用者裁決「他的動作就是一個有衝突的動作，主要去看如何正確辨識」）：

- **這一格最值得辨識的是它的名字與它的內容互相矛盾**。相位叫「外划」（outsweep，髖外展方向），而 `src.riewald-rodeo-2015` 明確把外展／內收降級，說蛙腿的一般性質是「一次向下收尾的腿部伸展」，重點在伸展不在向下。**兩件事都是真的：路徑向外、關節在伸展。本層並列不裁決。** `action_ids` 刻意不列髖外展——它已由收腿擁有，且列進來會讓「外划」這個名字繼續遮住伸展這個內容。
- **踝旋前列在本筆，記的是維持不是製造**。腳尖朝外由翻腳那筆製造，本相位是在膝髖伸開的整個過程中把它維持住——素材直接把這個維持住的腳掌方向稱為**「蛙腿的抓水」**。沿用 `down-to-up-transition` 對蹠屈的同一條原則。
- **第二處不一致同樣不裁決**：教材強調伸展這個成分，而 `src.hayashi-2025` 給出膝伸展角速度峰值與推進力**負相關 r=−0.54**。兩者可並存——前者說推進來自哪個關節方向，後者說把那個方向做得更快不等於做得更好。**處理是兩邊都不當判準：不用「蹬得夠不夠用力」判斷這一格。**
- **`diagnostic` 的第一條是順序不是幅度**：腳掌方向是否在膝與髖開始伸展**之前**就已建立（源自 `breast.tech.25` 提前蹬水）。這在池畔是可看的先後關係，不需要任何角度量測。順序是時序，因此寫在敘述裡、不進 `action_ids`。
- **相關係數照錄但硬綁邊界**：r=0.89／0.59／−0.54（`endpoint: swim-velocity`，手上素材未完整轉述受試人數、水準分層與信賴區間）。**辨識規則不使用這些數字，只使用它們排除掉的那一種判讀方式。**

**這五次的共通結構（本輪最重要的產出）**：空白理由分成兩型，**兩型都不是資料問題**。①「缺量測」型（錯誤 11、12）——素材其實用關節語言寫著，只是沒翻到。②「範圍」型（錯誤 14 的「沒有關節內容」、錯誤 15 的「已由別處承載」）——**對素材或對自己既有記錄下了未經檢查的結論**。第二型比第一型更難抓，因為它聽起來像是做過判斷。→ **紀律再加一層：標「已由別處承載」之前，必須把同一式所有記錄的 `action_ids` 攤開列出來，貼在理由裡。沒有這份清單的「重複」一律視為未查。**

**錯誤 16（本輪自查抓到，已修）：上一版這裡寫「W003 遞減是因為新紀錄的 `cross_ref_ids` 接回原孤兒」——錯。** 去讀 `collect_outbound_ids()` 才發現 **`cross_ref_ids` 根本不算 W003 的邊**，出邊入邊都不算：出邊只認 `links.*` 與 movement 四個關聯欄位，入邊只在 `links.*` 與 movement 關聯欄位處累計。W003 真正遞減的原因是新紀錄的 **`derived_from_ids`** 指回了技術層原孤兒條目。**我把觀察到的數字變化歸給了一個並不存在的機制**，而且這個歸因就寫在「驗證」欄裡看起來最無害的位置。

**修法不只是改字，是補檢查器的視野缺口。** `cross_ref_ids` 是 S4c 定義的機器鍵，語意就是「這條指向那條」；不算它，等於**被 cross_ref 串起來的條目照樣被報成孤兒**。這與 2026-09-02 補 movement 關聯欄位（`validate.py:635` 的註解已寫過一次）是**完全同一類的缺口**：孤兒名單長，不代表內容沒連起來，可能只是檢查器沒看那個欄位。已新增 `collect_cross_ref_ids()`（走 entry／`public`／`diagnostic` 三層），出邊入邊都接上，**W003 392 → 347，少了 45 筆假孤兒**。

**同一輪也補上 harness 的第二處複製迴圈**：`tests/test_validate.py` 的 `inbound_ids` 原本**只累計 `links.*` 的入邊**，movement 關聯欄位與 `cross_ref_ids` 都沒算——W003 有一半邏輯在測試裡從來沒被覆蓋過。已改成直接呼叫產品端的兩個 helper。新回歸測試 `test_cross_ref_ids_counts_as_edge_for_w003` 同時釘住出邊、入邊與「完全沒有進出邊的條目仍應被報成孤兒」（後者是為了讓這個測試可證偽），**並已實測拿掉修正後它確實變紅**。

**驗證**：0 ERROR、WARN 604 → 602 → 601 → 599 → 597 → **552**（W003 孤兒 392 → **347**，扣掉 45 筆假孤兒）、W019 維持 0、**213 passed／8 subtests**、`KNOWLEDGE_MAP.md` 已重生成。**驗證器本輪改了兩處**：①`cross_ref` 契約檢查擴到 `diagnostic` 層（`7af381e`，補上 6 個區塊的零覆蓋，擴完 WARN／ERROR 皆不變，是補洞不是清債）；②W003 的邊改認 `cross_ref_ids` 三層（見錯誤 16，這次是真的清掉 45 筆誤報）。

**⚠️ 覆蓋率分母陷阱（本輪又踩一次）**：`plans/movement_coverage_denominator.yaml` 是**凍結快照，只有 58 相位**（缺 `free.early-pull-through`）。拿它算會得到 55/58 並誤判自由式為 11/11，看起來像「先前公布的 59 是錯的」——**不是**。該檔第 10 行自己寫明分歧時以 `_taxonomy.yaml#movement_phase_registry` 為準，登錄表是 **59 相位、自由式 12 相**，先前公布的數字正確。`plans/討論_仰式四段式相位鍵.md` §5.1 早已裁決過這一點。**算覆蓋率一律讀 taxonomy 登錄表，不讀凍結檔。**

---

### 上一輪（同日）：兩件卡關項由使用者裁決解開，另有兩個相位補上。覆蓋 52/59 → **54/59**，需求 59 → **61**

| 產出 | commit | 內容 |
|---|---|---|
| `udk.tech.15` 改寫、`breast.tech.15` 補強、測試回歸修復 | `d970686` | 刪 `>40°` 無來源門檻、相位歸屬兩說並列、蛙式辨識規則 |
| `starts-turns.flip`／`wall-rotation` 兩筆新需求、turn-approach 過期敘述修正 | `0cbbf67` | 團身可命名／旋轉不可命名；規則的「肩部」是身體方位不是肩關節 |

**使用者裁決（2026-09-03）**：「為什麼一定要糾結幾度？…蛙式的部分就用原本就有的去做…他的動作就是一個有衝突的動作，所以最主要去看如何正確辨識比較好。」兩件先前標為「需 Willems 2014 全文才能定案」「需裁決方向衝突」的待辦，**都不必那樣解**：

- **`>40°` 門檻是刪掉，不是去找來源驗證**。本圖譜是列舉與辨識取向，不是量化處方。`udk.tech.15` 的 `practical_implication` 已改寫成三步辨識順序：先在陸上看被動蹠屈 → 再回水中看膝彎 → 兩者對不對得起來。**比較永遠對泳者自己的兩次觀察做（陸上 vs 水中、介入前 vs 介入後），不對一個跨人的角度門檻做。**
- **相位歸屬（上踢 vs 下踢）兩說並列，不選邊**。新增 🔵 條明寫庫內未定論，並明寫**辨識時不要靠相位當判準**——該看的是膝彎幅度與陸上蹠屈範圍對不對得起來。標題已把「上踢」拿掉。
- **蛙式方向衝突不裁決，改成寫辨識法**。`breast.tech.15` 保留；`breast.foot-flip` 那筆的 `action_ids` 改為**髖外旋與內旋兩向並列**，並在 `assessment_note` 寫四條操作規則：①不得以腳掌／腳跟／小腿朝向反推髖的旋轉方向或幅度（翻腳期膝正處於深屈曲，膝軸向旋轉此時最自由）②要判斷髖就必須把髖單獨拿出來量 ③量測時髖屈曲角度要接近水中收腿位 ④內外旋各量一次、左右分開。三筆 🟠 均補 `observation_basis`，兩個無來源角度（120°、100–110°）與綁定的選手名改為定性對比。

**flip／wall-rotation 解開的方式與想像中不同**。這兩個相位被擋了十個月，`plans/B組` 的處方是「引進 `poolside-fixed`／`body-fixed` 框架」。**該處方有一半是錯的（錯誤 8）**：前半（剛體空間重定向不是關節動作）成立，後半（因此**必須**換框架）不成立——`action_reference_frame` 宣告的是**所列 `action_ids` 的基底**，不是相位的性質。空間重定向根本不進 `action_ids`，所以不需要任何新框架，兩筆都是 `joint-local`。**真正的卡點是問題被設成「要不要引進新框架」，而不是「這個相位裡有哪些關節在動」。** 換問法之後內容一直都在。已在該計畫檔補 §6 記錄。

兩筆新記錄各帶一個實用的辨識陷阱，都是相位被判「無內容」時寫不出來的：

- **tuck index 是「腳觸牆時臀部距牆距離」，是空間距離不是關節角**，不得反推髖膝屈曲量。
- **規則寫的「肩部旋轉 ≥ 90°」講的是身體方位，不是肩關節旋轉**。照字面讀會讓教練為了轉身去練肩關節活動度。詞彙表裡的肩內外旋刻意不列入 `action_ids`。此筆**不寫 `muscle_roles`**：庫內沒有登錄軀幹軸向旋轉肌群，借用矢狀面控制肌群會是錯誤歸因。該 ≥90° 以 `measurement_conditions`（`endpoint: rule-compliance`）承載，明寫只支持合規判定。

**測試回歸揭露（錯誤 9）**：本檔先前寫的「211 tests OK」在某段時間內是假的，實際是 **200 passed / 13 failed**。`check_movement_taxonomy` 改寫成 `errors["E012"]` 之後，`tests/test_movement_atlas.py` 的 helper 沒有同步 key，`KeyError: 'E012'`。已 `git stash` 在 HEAD 覆核確認是既存問題（不是本批引入），並在 `d970686` 一併修好。現為 **211 passed, 8 subtests passed**。

**驗證**：0 ERROR、WARN 612 → 610 → **604**（W003 406 → 399、W011 64 → 63、W019 一度 1 已歸零）。`KNOWLEDGE_MAP.md` 已重生成。

**仍然缺的 1 個相位**（`breaststroke-pullout`、`down-to-up-transition`、`underwater-dolphin-kick` 三筆都已於本日稍後補上，三次的空白理由都是錯的，見最上方）：

| 相位 | 類別 | 下一步 |
|---|---|---|
| `udk.kick-initiation` | **這一格該寫什麼尚未定案**（不是量測缺口） | `udk.tech.17`／`tech.29` 的獨有內容是**起踢時機**（速度交叉點，群體起點 1.9–2.2 m/s），自變項是速度不是關節；而它的關節組成會與 `down-kick` 重複。可寫的角度是 Ch 22 第 188 行那句「全程頭與手臂維持超流線」——**起踢這一刻唯一不該變的是肩與頸，會變的只有髖膝踝**。但要先確認它與 `udk.streamlined-glide` 那四筆（已擁有超流線組成）如何分工，否則會互相覆蓋。是否足以獨立成筆需裁決 |
| `breast.leg-outsweep` | 內容已被既有記錄擁有 | 不是缺口，勿重複建檔 |

**錯誤 10（本輪查證發現、已更正）**：先前把 `starts-turns.underwater-dolphin-kick` 判為「與 udk 七相**完全重複**，應考慮分母 59 → 58」——**分類錯了，而且分母不該動**。逐筆查 starts-turns 提及海豚踢的三筆素材：`tech.41` 講的是**用海豚踢速度挑起跳策略**（前傾 vs 後仰）、`tech.44` 是 breakout 七要點（**已由 `starts-turns.breakout` 擁有**）、`tech.45` 是水下速度作為起跳時間的預測因子。**三筆都不是關節層**，但也都不是 udk 素材的複本——starts-turns 有自己的素材，只是停在策略、時序與速度層。

**推翻「重複」判定的是庫內既有先例**：`starts-turns.underwater-glide` 與 `udk.streamlined-glide` 是同一個身體姿勢、同一個情境，**兩者都各自有記錄**（前者出自 `starts-turns.tech.27／34`，後者出自 `udk.tech.24`）。圖譜既有做法是**跨分期模型的平行相位不視為重複**，判準是素材來源不同而非姿勢相同。照此先例，海豚踢這一格與另外三格是同一類：**素材在但不是關節層**。因此它是 (D) 類缺口不是分母問題，59 這個分母是對的。

**順帶記一個與前兩筆同型的辨識陷阱**（`tech.45` 讀者最容易踩）：**水下速度（m/s）是全身結果量，不是關節動作**——與本輪另外兩個陷阱（tuck index 是空間距離、規則的「肩部」是身體方位）同一類。「把起跳的海豚踢練強」不對應任何單一可訓練的關節目標，關節內容分散在 udk 七相裡。此陷阱目前**沒有記錄承載**，因為這一格還沒有關節層素材可立筆——補到量測後應一併寫入。

---

### 上一輪：(D) 組的兩件待辦已清完：**W17 補詞 ＋ 踝蹠屈素材群來源修正**。動作 31 → **33**，來源 555 → **553**

| 產出 | commit | 內容 |
|---|---|---|
| `plans/W17_髖內收與髖內旋詞彙補齊派工規格.md` ＋ 兩筆新動作 | `acf22e8` | `movement.action.hip.adduction`、`movement.action.hip.internal-rotation`，均 supported／ready／anatomy，來源 `src.neumann-2017`。plane 與 axis 字串與既有兄弟記錄逐字相同 |
| 踝蹠屈素材群修正 | `d2d7d38` | 刪兩筆假來源、`udk.tech.28` 與 `udk.tech.14` 改寫 |

**W17 補詞的理由不是原本寫的那個（錯誤 7）**。(D) 組盤點 §2.3 寫「`breast.tech.15` 因為詞彙表沒有 `hip.internal-rotation` 才掛不上」——**錯**。動手前逐筆核對發現：庫內有**兩筆 published 需求**依兩本已查證的解剖教科書把「腳尖朝外／足部靠攏」歸給髖**外**旋（`breast.foot-flip.*`、`udk.terminal-down-kick.*`），而 `breast.tech.15` 主張需要髖**內**旋的證據只有單一 🟠 教練觀測。這是**來源之間的方向衝突**，補詞不會解鎖它——原理由把**證據問題**誤診成**結構問題**。已在盤點檔加 §5 完整記錄，未靜默修掉。

實際採用的理由是結構性的、與 `breast.tech.15` 無關：**一個關節能命名某個方向卻不能命名它的反向，就無法表達「這個方向在這裡不發生」**——而這正是本圖譜反覆使用的句型（`terminal-down-kick` 那筆就是為了避免被讀成外展，才刻意不列外展）。單邊詞彙表讓「刻意不列」與「沒有詞可列」無法區分。W17 派工規格第 10 項明文禁止 codex 在動作層對這個方向衝突站邊，驗收確認兩筆新記錄零觸犯。**方向衝突本身仍未裁決。**

**WARN 從 610 升到 612，我沒有假裝達標**。+2 全部是 W003 孤兒條目，即兩筆新動作。這是登錄詞彙的正確預期結果：W003 只認結構化關聯欄位，不認敘述裡提到的 ID；目前沒有任何記錄的素材支持把這兩個詞掛進 `action_ids`，硬掛才是把不確定寫成確定。派工規格原寫「WARN 總數不得增加」，此條已明確放寬並說明理由。

**踝蹠屈那一項查下去比預期深，牽出四件事**：

- **兩筆「來源」根本不是文獻**。`src.pmc9402090-a` 是把兩篇並排的顯示字串「PMC9402090 2022; PubMed 24984154」，而且 identifier 把 pmid 24984154 錯掛在 pmcid PMC9402090 之下（PMC9402090 已查證的 pmid 是 36032263）。`src.sciencedirect-2014`（無識別碼、unverified）查證後就是 Willems et al. 2014 本人——Human Movement Science 是 Elsevier／ScienceDirect 期刊。兩筆都已刪除、引用點併回真來源。
- **後果是一篇論文被排成兩條獨立證據**。`udk.tech.14` 原本的 evidence 第一、二條都是 Willems 2014，只因顯示字串長得不一樣而看起來像互相佐證。已合併。這是「顯示字串當資料鍵」的典型代價。
- **`udk.tech.14` 的 🔵 推導被庫內證據否證**。原寫「蹠屈角度越大…直接增加推進力」。查 Kuhn & Legerlotz 2022 開放全文，該研究的「**增加蹠屈**」條件游速與踢腿效率**並未優於一般條件**。推導已改成只支持「不足會扣分」，並明寫不支持「超過一般範圍還能加分」。**這條陰性結果原本不在庫內，是這次查全文才拿到的。**
- **`udk.tech.28` 已不再宣稱伸展訓練能提升表現**。原記錄兩條 🟢 都掛 `src.pmid-24984154`，但那是**限制實驗**——在原本未受限的人身上移除既有範圍。它支持「不足會扣分」，不支持「拉鬆會變快」（後者要對原本受限的人施加訓練並追蹤表現）。mechanism 改 🔵 並移除 source_ids，title／summary／practical_implication 改寫成「介入屬介入層」，加 `cross_ref` 指向 `.conditional-mobility`。原記錄等於繞過該層「沒有長期伸展介入試驗、沒有劑量來源」的邊界另開一套訓練動作與時程。

**數字精度**：「限制 30% → 下降 19%」查證為 **19.5%**，且 attribution 正確（Kuhn & Legerlotz 2022 全文引述時明標出處為 Willems 2014）。另補進 Kuhn 2022 實際數值：限制 10.42%、游速 1.20 ± 0.14 → 1.13 ± 0.13 m/s、效率 0.72 ± 0.10 → 0.69 ± 0.09 m、n=10（5 男 5 女）。數字取自 Frontiers 開放全文，不是搜尋摘要。

**本輪新發現、刻意未動的兩項**（在 `udk.tech.15`，改動需要 Willems 2014 全文才能定案）：

| 項目 | 問題 | 為什麼不猜 |
|---|---|---|
| 相位歸屬 | `udk.tech.15` 寫「蹠屈受限 → **上踢相**膝蓋彎曲增加」，但 Kuhn & Legerlotz 2022 討論段轉述 Willems 時說的是 **downkick**（下踢）的代償性屈膝 | 二手轉述與庫內寫法對不上，要看 Willems 2014 全文才知道哪個是原文。相位寫反會直接誤導觀察指標 |
| 無來源門檻 | `practical_implication` 給「膝蓋過度彎曲（**>40°**）」作為排查觸發值，全記錄沒有任何來源支持這個數字 | 不憑空補也不憑空改。Kuhn 2022 報的是最小屈膝角 107.9° vs 109.2°（不同量法、不同定義），不能拿來當這個門檻的來源 |

---

### 上一輪：動作圖譜 (D) 組完成：**介入層素材盤點＋W15／W16 串行發包驗收落地**。介入 5 → **7 筆**，覆蓋動作 2 → **5 個**

| 產出 | commit | 內容 |
|---|---|---|
| `plans/D組_介入層素材盤點.md` | `6a7560e` | 全 canonical 掃 12 個限制類關鍵詞，讀素材本身判可寫性；裁決為可寫 2、補既有 2、判定不寫 7 類、taxonomy 決定 1 |
| `plans/W15_前鋸肌耐力介入派工規格.md` | 規格＋落地 `6a7560e` | `movement.intervention.scapular-upward-rotation.serratus-endurance`，覆蓋 `scapular-upward-rotation`＋`scapular-protraction` |
| 踝蹠屈兩筆 `how_to_identify` 補句 | `925d975` | 手改（微 diff 不發包）：補上「上踢相膝屈曲偏大」作為進入踝分流的**觸發訊號**，明寫不是蹠屈受限的判定 |
| `plans/W16_跨側核心容量介入派工規格.md` | 規格＋落地 `23ff2ea` | `movement.intervention.trunk-axial-rotation.cross-side-core-capacity`，覆蓋 `trunk.axial-rotation` |

兩批 `validate.py` 都是 0 ERROR、610 WARN（與基線相同）、W012–W019 全 0；欄位順序、`public` 六鍵、`diagnostic` 一鍵逐筆驗過。零新增受控詞彙。

**誠實的產出量是 2 筆新記錄，不是 29 筆。** 剩下 26 個動作沒有介入不是待辦缺口，是**庫內沒有符合門檻的素材**——大部分動作的既有素材停在「這個相位用到這個關節」的列舉層，沒有到「這個關節受限時怎麼分流、怎麼介入」。16 個 `category: hardware` 點裡有 **7 點在講同一個動作（踝蹠屈）**，而該動作已有兩筆介入，且既有記錄的保守度**高於**這些原始素材。

**這一輪值得記的四件事**：

- **門檻不是「有沒有劑量來源」**。既有 5 筆裡有 3 筆 `dosage_source_ids: []`（`.conditional-soft-tissue`、兩筆 ankle）。真正的門檻是：能不能寫出可分流的 `limitation_type` ＋ `works_when`／`fails_when` ＋ `how_to_identify` ＋ 有進退階的 `action` ＋ `mobility_decision`。W16 是本檔**第一筆也是唯一一筆**有實際劑量來源的記錄（Karpiński 2020，6 週、每週 2–3 次），`evidence_profile` 因此是 `intervention`。
- **錯誤 6（本輪自查發現、已更正）**：盤點初版把 D3（`trunk.extension` 蛙式風格分流）列為可寫——**錯**。我查了「哪些需求用 `trunk.extension`」但沒查「哪些是蛙式」。實查：**8 筆蛙式需求沒有任何一筆使用 `trunk.extension`**，用它的 7 筆分屬 udk／starts-turns／fly。而既有 5 筆介入**全部**靠 `demand_ids` 連回需求層（第 5 筆 `action_ids` 可以是空的，`demand_ids` 不曾是空的）——`demand_ids` 才是這一層的承重連結。把蛙式風格分流掛到 udk 或起跳轉身的軀幹伸展需求上，是假連結。第二個獨立理由：D3 的 `action` 會變成「改採較平的路徑」，那是**技術路徑選擇不是訓練步驟**，不在本檔定位內。素材留在 `technical-analysis.yaml` 原處即可，沒有損失。
- **W15 的實質內容是一個反直覺歸屬**：前鋸肌的限制是**耐力不足不是力量不足**。Pink 1991／1993 兩份 EMG 顯示全划手週期只有前鋸肌與肩胛下肌持續高激活，其餘肌群分段休息。所以 `action` 的進退階軸是**維持時間與反覆次數，不是阻力**；`how_to_identify` 的核心是疲勞前後對比，並明寫**單次靜態評估偵測不到耐力缺口**。把它當力量項目練就是練錯方向，這條寫進 `fails_when` 並以 ID 分流回兩筆既有肩上舉介入。
- **W16 的三條邊界都要留在記錄裡**：(a) Karpiński 是國家級男子泳者、改善量 0.1／0.3 秒等級，未涵蓋女性、兒童、青少年、鐵人三項、成人初學；(b) Psycharakis 2010 只直接量到**仰式**疲勞時肩旋轉維持、髖旋轉增加，`back.tech.24` 後三階段是推導延伸，且不得直接套到自由式（本記錄 `demand_ids` 全是自由式）；(c) Anatomy Trains 螺旋線是**解剖閱讀框架不是已確立的力傳遞機制**，跨側訓練是否透過該路徑起作用沒有直接證據。

**兩件刻意不在本批處理的待辦**（✅ 兩件都已於 `acf22e8`／`d2d7d38` 清完，見本檔最上方一段；下表保留當時的判斷，其中髖內旋那格的理由後來被證明是錯的，更正記於錯誤 7）：

| 項目 | 內容 | 為什麼不在本批 |
|---|---|---|
| `hip.internal-rotation` 詞彙缺口 | 31 個動作裡沒有髖內旋（有 `hip.abduction`、`hip.external-rotation`，沒有內旋也沒有內收）。`breast.tech.15`（髖內旋）因此掛不上 `action_ids`，且其「每增加一度 +5% 推進力」原文自註非學術控制數字 | taxonomy 改動不夾在內容批次裡做。`hip.adduction` 缺口是 (C) 組 W14 已記錄的同型問題 |
| `udk.tech.28` 措辭與既有介入衝突 | `udk.tech.28` 宣稱「柔韌性訓練可改善蹠屈範圍，進而提升 UDK 表現」（`src.pmid-24984154`）；但 `.conditional-mobility` 的 `remaining_boundary` 明寫「沒有能支撐本處方的長期伸展介入試驗」。而 pmid-24984154 在 `udk.tech.14` 被引用時是**限制活動度 30%→速度降 19%** 的反向限制實驗——限制實驗支持「關聯」，不支持「拉鬆會變快」 | **該修的是 `udk.tech.28` 的措辭，不是把它的宣稱推進介入層**。另附來源衛生問題：`src.pmc9402090-a` 是 `unverified` 且顯示字串是複合的（"PMC9402090 2022; PubMed 24984154"），很可能與已查證的 `src.pmc9402090-b`（Kuhn & Legerlotz 2022）是同一篇；本批未引入 `-a` |

---

### 上一輪：動作圖譜 (C) 組完成：**素材重新盤點＋W13／W14 串行發包驗收落地**。覆蓋 44/59 → **52/59**

| 產出 | commit | 內容 |
|---|---|---|
| `plans/C組_素材重新盤點與重分類.md` | `d39e0f8` | 15 個未覆蓋相位逐一重掃，改用素材本身判可寫性；重分類為可寫 8、缺關節層素材 3、框架不適用 2、內容已被既有記錄擁有 2 |
| `plans/W13_自由式六相覆蓋派工規格.md` | 規格 `d39e0f8`／落地 `982f96a` | `lift`／`rear-quadrant-propulsion`／`push`／`release`／`early-recovery`／`late-recovery`（6 筆），free 6/12 → **12/12** |
| `plans/W14_下踢末段與蝶式呼吸視窗派工規格.md` | 規格 `d39e0f8`／落地 `44f92e2` | `udk.terminal-down-kick`／`fly.breathing-window`（2 筆），udk 4/7 → 5/7、fly 10/11 → **11/11** |

demands **51 → 59**，actions 維持 31、muscle-groups 維持 22（兩批都是零新增受控詞彙）。兩批 `validate.py` 都是 0 ERROR、W013–W019 全 0，孤兒條目 412 → **404**。

**錯誤 5（本輪自查發現、已更正）**：本檔先前把 12 個相位判為「缺裁決或缺素材，不得憑空補」——**錯**。我用的判準是「登錄表有沒有 `definition` 欄位」與「裁決清單有沒有對應條目」，這兩樣都是**中繼資料**，回答的是「這筆素材被整理到什麼程度」，不是「這筆素材說了什麼」。反證就在庫內：`movement.demand.free.front-quadrant-propulsion.wrist-isometric-stability` 早已是 published 記錄，而該相位**兩樣都沒有**。**正確判準**：由 `technical-analysis.yaml` 裡原生屬於該分期模型的素材有沒有可對到關節詞彙的內容決定。逐相位做關節詞彙命中掃描後，12 個裡有 8 個當場可寫。**可推廣的一條**：判斷「素材夠不夠」要去讀素材本身，不要讀素材的中繼資料。

**這一輪值得記的三件事**：

- **W13 六筆共用同一組素材與同一個跨模型陷阱，所以必須同批派**。`free.tech.8` 的六階段模型同時餵六個相位；race-club 六相的 `rear-quadrant-propulsion` 與 kudo 分期的 `push` 在時間上重疊但邊界定義不同（BK-26），拆兩批派會讓這個禁令要寫兩次，且相位之間的擁有權分工釘不住。規格用一張分工表把六筆的邊界一次釘死，六筆都只作指路、沒有一處互抄。
- **三處反直覺歸屬是這批的實質內容**：①「出手時髖部往後甩」在解剖上是軀幹繞長軸旋轉在骨盆端的呈現，不是髖伸展，`action_ids` 刻意不列 `hip.extension`；②「小指先出水」推不出肱骨軸向旋轉、前臂旋轉或腕位置中的哪一項，四個旋轉 id 全部刻意不列；③「手腕放鬆」記為腕中立，同時列屈與伸兩個 id，**兩個都是記錄「不做」**。三處都在公開敘述裡寫明是刻意不列而非漏列。
- **W14 D1 撞到動作詞彙表的真缺口**：「雙腳聚攏」的內收成分沒有對應詞（表裡有 `hip.abduction`，沒有 `hip.adduction`），而**用外展來反向表達會被讀成這個相位要做外展，意思正好相反**。處理方式是如實標示缺口、記進 `assessment_note`，不在覆蓋填充輪裡動 taxonomy。

**W13 五筆與 W14 兩筆的相位素材 `source_ids` 全是空的或未查證**，`source_ids` 只掛已查證的解剖／教材來源，每筆 `assessment_note` 都據實寫明「關節命名靠解剖來源成立，相位現象本身沒有文獻登錄」，`action_status` 一律維持 `provisional`。

**下一步**（⚠ **此表的 (D) 三列已於 2026-09-03 稍後全數推翻，見錯誤 11、12**：`starts-turns.breaststroke-pullout` 與 `udk.down-to-up-transition` 都不缺量測，`src.hall-murphy-2020` 早就用關節詞彙寫過整段，兩筆均已收錄；`udk.kick-initiation` 也不是量測缺口而是撰寫範圍未定。以下保留原文以便對照，**不要照它的理由再標新的量測缺口**）：剩餘 7 個未覆蓋相位沒有一個是「再派一批就好」，全部需要決策而不是撰寫——

| 類別 | 相位 | 缺什麼才能寫 |
|---|---|---|
| (D) 缺關節層素材 | `udk.kick-initiation` | `udk.tech.17`／`udk.tech.29` 的內容是**時機決策**，自變項是速度不是關節。要寫需要起踢瞬間的三維髖膝角度量測 |
| (D) 缺關節層素材 | `udk.down-to-up-transition` | `udk.tech.7` 是渦流回收，屬**流體力學**。過渡在關節層只是兩相位的邊界，邊界不是動作。要寫需要過渡點的關節角速度過零量測 |
| (D) 缺關節層素材 | `starts-turns.breaststroke-pullout` | 庫內沒有描述 pullout 關節構型的素材。要寫需要先蒐證 pullout 的分段動作描述 |
| (E) 框架不適用 | `starts-turns.flip`、`starts-turns.wall-rotation` | 剛體繞橫軸／長軸的空間重定向**不改變任何體節間角度**，再多量測也不會讓它變成關節動作。要覆蓋需要新增參考系或新的需求類型，屬結構決策 |
| (F) 內容已被既有記錄擁有 | `breast.leg-outsweep` | 可對到關節的部分已由 `movement.demand.breast.foot-flip.multi-joint-composition-of-toe-out` 承載，剩下的是流體力學。**不另立記錄，也不改分母**——相位在教學分期上確實存在，只是這一層沒有獨立內容 |
| (F) 結構重複 | `starts-turns.underwater-dolphin-kick` | 與 `udk` 泳式七相位完全重複。**不派工也不除名**——除名會把分母 59→58，而分母已印在 my-site 公開頁上，改分母要連帶改公開文案，是結構決策不該夾在覆蓋填充裡做 |

所以 **52/59 是這個框架在現有素材下的天花板**；要再往上只有兩條路：補量測（(D) 三個）或做結構決策（(E) 引入新參考系、(F) 分母是否調整）。`gap.free.up-kick` 仍留在 `known_gaps`。

---

### 上一輪：動作圖譜 (B) 組完成：**規格撰寫＋W10／W11／W12 串行發包全部驗收落地**。覆蓋 34/59 → **44/59**

2026-09-03 接續 (A) 組完成後的下一步，**規格與執行在同一輪內走完**。(B) 組 10 個相位全部落地，`starts-turns` 從長期只有 1/13 變成 **9/13**。

| 產出 | commit | 內容 |
|---|---|---|
| `plans/B組_池畔可見方向與解剖學動作兩欄核對.md` | `dd1a362`／`c57f3c0` | 13 個相位逐一兩欄核對，(B) 13 → **10 可派工**，2 移 (C)、1 移新開的 (D) |
| `canonical/movement/actions.yaml` +1 | `dd1a362` | `shoulder-complex.scapular-protraction`（肩胛前伸），actions 30 → **31** |
| `plans/W10_起跳段覆蓋派工規格.md` | 規格 `84bbd19`／落地 `a3dd580` | `set-position`／`takeoff`／`flight`／`entry`（4 筆 demand），覆蓋 34→38 |
| `plans/W11_牆段覆蓋派工規格.md` | 規格 `8410b3c`／落地 `05518ed` | `turn-approach`／`wall-contact`／`wall-push-off`（3 筆），覆蓋 38→41 |
| `plans/W12_出水段與蝶式入水停頓覆蓋派工規格.md` | 規格 `d0397f3`／落地 `8ec8485` | `starts-turns.breakout`／`udk.breakout`／`fly.entry-pause`（3 筆），覆蓋 41→44 |

**三批都是零新增 `actions`／`muscle-groups`**（actions 維持 31、muscle-groups 維持 22），執行者只寫敘述文字；所有受控欄位、來源鍵、相位鍵、`derived_from_ids` 都在規格裡釘死並逐一驗證過存在性（合計 MISS 0）。demands **41 → 51**，`validate.py` 三批都是 0 ERROR、W013–W019 全 0，條目數 725 → 735、孤兒條目 438 → 412。三次 push 的 `notify-mysite` 都已觸發。

**這一輪最值得記的三件事**：

- **兩欄核對抓到的最強一筆是 `tech.43` 的後腿踢**：池畔看到「後腿往上踢到接近垂直」，直覺對到「抬腿＝髖屈曲」；但起跳時軀幹前傾下潛，腿往上＝大腿往軀幹**後方**去＝**髖伸展**。與 BK-30（仰式上踢是髖屈曲）同型而方向相反——**差別完全來自軀幹的空間朝向**。W12 的俯臥海豚下踢（往下＝髖屈曲）是同一條的第三個實例。
- **(B) 組的內容性質與 (A) 組完全不同**：(A) 是「把已裁決的關節主張寫下來」，(B) 有大量素材**根本不是關節內容**。因此三份規格都內建了三型分類（甲 方向相反／乙 不是關節動作／丙 是維持或不做而非產生），並明令**內容薄是素材性質的忠實反映，把策略、時序、空間量改寫成關節語言充數即退件**。`turn-approach` 的正確結果就是只有一句話。
- **跨規格擁有權分工是這輪的主要設計工作**：同一批素材被兩個相位共用時，若不先分工，兩筆記錄會互抄。`tech.47`／`tech.48` 分給 W10 D4 入水與 W11 D3 推蹬；`tech.44` 七要點分給 W12 D1（③④⑤⑥）與 W12 D2（①②），要點⑦（呼吸決策）兩筆都不寫。分工表寫進規格，**重述即退件**。

**錯誤 4（第一次發包當場暴露、已修）**：W10／W11 的前置條件 2 原本寫「grep `tech.42`，確認 `sub-luxation`／`hyperextension`／`腰椎反弓` **不再出現**，仍出現代表修正未落地」——**錯**。`dd45e88` 的實際修法是**保留教練原話再當場更正**（「來源把『把肩往前推』說成『肩關節做 sub-luxation 或 hyperextension』，這兩個名字在解剖命名下都不成立」），保留原話是為了讓聽過這句口令的人找得到。所以那三個字串本來就該還在，我卻把判準寫成了與實際修法相反的方向。codex 第一次發包照規格 grep、判定「前置未落地」後**零檔案異動就停手，這是正確行為**。前置條件已改成 grep「命名更正（教練原話 vs 解剖命名）」與「肩胛前突」**是否出現**，並加註那三個字串仍在是刻意的、不得順手刪除。**可推廣的一條**：本庫的更正慣例是「原話留著＋當場更正」，所以任何「修正是否落地」的檢查都不能寫成「錯字消失」，只能寫成「更正段落出現」。

**串行發包是必要的，不是保守**：W11 的前置要 grep W10 的 D4 是否已存在（它的 D3 必須指向那一筆並避開它寫過的內容），W12 的前置要 grep 三筆既有 demand。平行發包會讓這些前置檢查全部落空，兩筆記錄互抄也不會被擋下。三批 codex 的產出都通過逐欄比對：`poolside_direction`／`derived_from_ids`／`action_ids`／`muscle_roles` 與規格釘死值完全一致，擁有權分工沒有一處被重述，`udk/breakout` 的 `starts-turns.` 前綴也沒有被「順手修正」。

**下一步**（⚠ **此三分類已被 (C) 組推翻，見本檔最上方的「錯誤 5」**：判準用的是中繼資料而非素材本身，12 個 (C) 裡有 8 個當場可寫，已由 W13／W14 落地。以下保留原文以便對照，不要照它派工）：剩餘 15 個未覆蓋相位分三類，性質完全不同，不要當成同一批工作——

| 類別 | 相位 | 狀態 |
|---|---|---|
| (C) 需先蒐證 | 自由式 6（lift／rear-quadrant-propulsion／push／release／early-recovery／late-recovery）、udk 3（kick-initiation／terminal-down-kick／down-to-up-transition）、`fly.breathing-window`、`breast.leg-outsweep`、`starts-turns.underwater-dolphin-kick` | 12 個，缺裁決或缺素材，**不得憑空補** |
| (D) 結構決策 | `starts-turns.breaststroke-pullout` | 庫內缺關節層素材，要先決定是蒐證還是永久除名 |
| (E) 框架不適用 | `starts-turns.flip`、`starts-turns.wall-rotation` | 剛體空間重定向在 `joint-local` 下沒有對應動作，**要先做結構決策（是否引入新的 reference frame），不是撰寫工作** |

`breast.leg-outsweep` 另有一個獨立問題：裁決檔把 outsweep 與 insweep 併成單一「蹬夾期」，拆不拆是結構決策。`gap.free.up-kick` 仍留在 `known_gaps`。

---

### 上一輪：動作圖譜 (A) 組撰寫輪：**W6 蛙式、W7 蝶式、W8 水下海豚腳已落地**。覆蓋 21/59 → 34/59

2026-09-03 這一輪把「已完成裁決、只差撰寫」的 (A) 組 13 個相位分批派給 codex 執行、主 session 逐筆驗收。**沒有做任何新蒐證**——所有內容都出自既有的 `plans/關節主張裁決_*.md`。

| 輪次 | 範圍 | commit | 新增 | 覆蓋變化 |
|---|---|---|---|---|
| W6 | 蛙式 4 相位（arm-outsweep／arm-catch／leg-recovery／foot-flip） | `7f0629f` | action 8、muscle 4、demand 4 | 蛙式 4/9 → 8/9 |
| W7 | 蝶式 6 相位（entry／arm-outsweep／arm-catch／arm-insweep／arm-upsweep／exit） | `e9401dd` | action 2、demand 6 | 蝶式 3/11 → 9/11 |
| W8 | UDK 2 相位（streamlined-glide／up-kick） | `3239300` | action 7、muscle 4、demand 6 | UDK 1/7 → 3/7 |
| W9 | 自由式 1 相位（catch） | `f71b55f` | action 1、demand 2 | 自由式 5/12 → 6/12 |

四輪都是 0 ERROR、W013–W019 全 0，驗收一律看 `git diff` 與實際 ID 不看 exit code。

**這一輪最重要的三筆記錄，全都是「列舉不裁決」的實作**：

- **W7 `fly.entry`（`claim_status: disputed`）**：`src.pink-1993` 的第一手量測說入水是外展＋**外旋**，教材通說寫「入水肩些微內旋」。`action_ids` **同時保留外旋與內旋兩個相反方向**，本層不判哪一方為真。
- **W8 `udk.up-kick` 拆成兩筆（prone／supine）**：同一個池畔可見的「腿往上」，俯臥時是髖**伸展**、仰臥時是髖**屈曲**。膝與踝**不隨體位翻轉**（兩者在該方向各只有一個可用動作）。這是 ST-13／ST-16 裁決的具體化，也是「動作模式與蝶式海豚腿相同」這句教材語最常出錯的地方。後果不對稱：髖伸展本來就是窄的一側、又被膝屈曲（股直肌跨關節）進一步壓縮，所以「上踢幅度不足」在兩種體位下的排查分支完全不同。
- **W8 `udk.streamlined-glide.lumbar-baseline-two-readings`（`claim_status: disputed`）**：hollow-body 與腰椎中立兩種讀法互相衝突，`action_ids` 同時保留軀幹屈曲與伸展。缺的三欄（節段／平面／基準）正面寫出，不用「中立」含混帶過。

**新增受控 ID 一覽**（四輪合計 action 18、muscle 8）：
- action：肩外旋、肩水平內收、肩水平外展、肩內收、肩胛後縮、肩胛上迴旋、肩胛後傾、肩胛上提、髖外展、髖外旋、膝屈曲、膝軸向旋轉、踝背屈、足旋前、前臂旋前、前臂旋後、軀幹伸展、軀幹屈曲
- muscle：髖外展肌群、髖外旋肌群、屈膝肌群、足外翻肌群、肩胛上提肌群、前臂旋前肌群、前臂旋後肌群、軀幹矢狀面控制肌群

**`trunk-sagittal-controllers` 刻意一筆涵蓋屈伸兩側**，理由寫在記錄內：矢狀面的腰骨盆位置由兩側共同決定，拆成兩筆會誘導讀者把「哪一側不足」當成可從外觀判定的事。

---

### 上一輪：**Step 17–22 全數完成，動作圖譜已上線**。仰式覆蓋已補齊（back 7/7，總計 21/59）

`feat/movement-atlas` 已合併回 `master`（merge commit `f6dfd60`，37 個 commit）。實作清單在 `.implementation_joint-movement-muscle-atlas.md`（gitignore，共 22 步）；plan 真相源仍是 `plans/骨關節動作肌群訓練伸展圖譜_plancheck.md`。

線上位址：<https://hangsau.github.io/cortex/vortex/movement/>（左欄「動作圖譜 · 動作與肌群」）。

#### 已完成

- **W1 既有內容修復**：13 張命名校正卡、`dryland.yaml` 三處衝突、my-site joint 頁顯示 `mechanism.source_ids`。
- **W2 兩條 pilot 切片**（`c654868`／`efcb298`／`c14e7ec`）：超流線肩上舉 7 筆、踝蹠屈與水下打腿 7 筆，落在 `canonical/movement/` 四個內容檔。
- **W3 Step 13 人工 gate — 已核准**（`682f143`）。兩條切片逐欄審查：肩切片 6 處證據越界（多數是拿解剖推論冒充泳姿事實）已逐筆手改，踝切片 0 處。連帶把兩個 gate 待決落地：
  - `derived_from_ids`：demand 是 movement 與既有 `instructional` 記錄唯一的接點，原本這層對應只存在於 `plans/movement_coverage_denominator.yaml`（125 處 `record_id` + 佐證引文），資料層看不到。方向固定 movement → instructional，只動新網域不改約六百筆既有條目。W014 加外部橋分支、W015 對 published demand 列必填。**W4 寫約百筆 demand 前必須先定案，否則是百筆返工**，故在 gate 就做掉。
  - `evidence-gap` 保留不刪，改為有代價：新增 **W016** 要求它必須配 `action_status: do-not-prescribe` 且 `dosage_source_ids` 為空。刪掉會逼作者把「不知道」寫成 `not-routine`（＝不該做），憑空多出一個否定結論。

- **Step 14 蒐證 — 已完成並驗收**（`35db61b`）：`plans/證據包_C類_shoulder-arm.md`，14 條區塊齊、`裁決：` 全空（codex 未自行裁決）、`canonical/` 零異動。另抽驗 3 條逐字引文對原檔行號，全部吻合。
- **Step 14 裁決 — 已完成**：14 條全部裁定，並補上跨條目的結構性根因與 W4 輸入清單。結果：支持／部分支持 8、修正 5、整條不採用 1（BF-25），**零條原封不動通過**。
- **Step 15 ankle-foot 蒐證＋裁決 — 已完成**：`plans/證據包_C類_ankle-foot.md`，FR-41／BR-35／ST-19 均完成游泳書→本地文獻→線上一手研究三層查證；三份泳式裁決檔已同步，`canonical/` 零異動。

#### 蒐證第 1 批的實質發現

- **6 個結構性根因**（寫在證據包文末，後續三批要拿來當篩子先過一遍）：①效益句自由代換 4/14（最嚴重是 BR-18——教材講的效益是**划頻**，原文寫成**划距**，取捨的相反端）；②量化／比較主張缺對照或座標定義；③負荷描述冒充流行病學（BK-10）；④由掌心朝向反推前臂旋轉（BF-05、BF-25 的 ⚠︎ 缺陷 3 註記**經查證全部成立**）；⑤命名未溯源；⑥**新發現**：腕位／掌向憑解剖中立直覺填空 3/14，且**三條全部寫反**——原文填「腕伸直、掌心朝下」，教材實際是「屈腕、拇指朝下、掌心朝後」。
- **BK-29 是唯一差點被錯殺的條目**：蒐證階段標出「教材把 late rotation 列為錯誤」看似與主張對撞，逐句比對後發現教材的 `late rotation`（整體旋轉遲到）與主張的「推進段不轉」是**撞名不是矛盾**，教材 `40_Figure_3.4.md:25` 其實與主張同向。此即協議 §3 警告的「把回答不同問題的東西當矛盾去裁決」。**蒐證階段標出的「教材對撞」一律不得直接採信**。
- **BK-26 確認是 W4 blocker**：四段式分期不是標準也不是學界分歧，是三套各自自洽的操作定義（Fernandes 四 sweep + recovery／Chollet 與 Race Club 六相／SoSF 的 Catch-Midpull-Finish-Rotation）。依型 1 不選邊，但 `canonical/movement/` 的相位 ID 必須帶「出自哪套分期」欄位；仰式若採四 sweep，**移臂段會整段無 ID**。
- **可直接產出 demand 的只有 3 條**：FR-13②（腕屈伸肌共收縮，直接游泳 EMG，本批證據最強）、FR-17（高肘構型）、BF-22①（蝶式移臂無 body roll 協助）。明確不得落成 demand／intervention：FR-09、BK-10（僅能 `evidence-gap` + `do-not-prescribe`）、BK-29、BF-25。

#### 蒐證第 2 批的實質發現

- **FR-41 修正**：自由式跨人研究只支持踝蹠屈與 22.86 m flutter-kick 速度的中度相關；沒有「效率」終點、因果或通用角度。UUS 的限制—正常有差，但正常—急性增加無顯著差，故只能寫「受限可能不利」，不能寫「越大越好」。
- **BR-35 部分支持＋時序修正**：雙腳併攏可作 kick→glide 事件邊界，但踝蹠屈／腳尖後指在雙腿仍靠近時已開始；主要推進也不能歸給最後夾腿。
- **ST-19 整條不採用**：腳趾最高垂直座標是 down-kick 起點，不是「水面」；最大蹠屈稍後出現。背屈角速度與脛前肌活動有控制角色，但無「頂點背屈 ROM→咬水」證據。不得據此建活動度 demand 或介入。
- **新增結構性根因 7「相位交界壓成單點」**：BR-35、ST-19 都把前一相位末段、可見座標事件與下一相位關節轉向折成一個「尾聲／頂點」。W4 必須拆列 phase、event、joint state 與 outcome。

#### 蒐證第 3 批（Step 16a，hip-knee 5 條）的實質發現

`plans/證據包_C類_hip-knee.md`（`3b19300` 蒐證／`8213604` 裁決）。**5 條全部修正，零條原封不動通過。**

- **蝶式兩次踢的大／小力指派是反的**（BF-32／BF-33），且 BF-32 的「腿啟動身體波動」因果顛倒——原文的體波是上身→髖→足傳下去的。此即**新增根因 9（因果方向顛倒）**，與 2026-06-19 已修正的 A-1 自由式髖部驅動同型，是本庫第二次。
- **BR-30 的「學界爭議」其實是研究空白**。附錄 `plans/關節主張裁決_蛙式.md:451` 已預先寫死「方法層對不上就不構成真正的矛盾」；查證後發現兩派連量測研究都算不上——一端是無測量方法的復健教材敘述，唯一有方法的 Kippenhan 2001 講的是**下掃期**而非翻腳期。依附錄自己的條件改判，BR-23 既有裁決維持不動。由此立**新增根因 8**（「來源說法不同」未過同相位／同量／同方法三問就標成學界分歧）。
- **FR-40 暴露 movement demand 缺「觀察參考系」欄位**：「窄通道」是相對身體軸線的空間描述，而身體在滾轉；同一條腿路徑在池畔固定系與隨體系有完全不同的關節解釋。
- 待查未結：Kippenhan 2001 的 Methods 逐字引文因 `ojs.ub.uni-konstanz.de` 連續兩次 ECONNREFUSED 未取得；已在該條裁決內明列，2001/2002 兩篇的膝旋轉方向疑似不一致**在取得原文前不得下任何結論**。

#### 蒐證第 4 批（Step 16b，spine-neck／軀幹旋轉 12 條）的實質發現

`plans/證據包_C類_spine-neck.md`（`f8c253f` 蒐證＋裁決／`3489f5f` 規格更新）。**12 條全部需要修改，零條原封不動通過**（11 修正、1 需補條件）。

- **「肩帶動核心」不成立，而且錯得有結構**（FR-30）。Yanai 2004 以全身角動量與慣性矩積分，直接把 body roll 的主要生成來源量到**浮力矩**；Andersen 2023 測得軀幹肌 EMG 與 torso twist 峰值互相關**落後 400–775 ms**，作者歸為穩定／姿勢控制。roll 的動力來源在身體之外，軀幹肌是在後面追著穩定。同型錯誤本批出現三次（FR-30、FR-43 括號鏈、BR-42「隨肩胛帶上提」），立為**新增根因 10**（把體節間共變寫成近端驅動遠端，漏掉外力項）。其最有效的檢查是第三問「**原作者自己怎麼歸因**」——三次全部靠這一步抓到，因為教材早已寫明另一個機制，只是轉寫時被換掉。
- **「零值宣稱」是本分區的系統性措辭風險**（BR-40、BF-35）。兩條都把「非主要技術機制」寫成「沒有」。BR-40 的 Sanders 2015 原文是「rotate about their longitudinal axis ... **albeit not deliberately**」；BF-35 的 SoSF 原文根本是條件句（「**if** the hands produce similar force ... torques cancel out」），條件在轉寫時被刪掉。→ **canonical 不得出現「沒有／零」的絕對運動學宣稱。**
- **根因 8 三問四次全部擋下假分歧，零次判為型 5**（FR-31、FR-33、BR-43、ST-09）。全部是不同量、不同終點或不同策略。這把第 3 批 BR-30 的教訓推成一般結論：**「來源說法不同」的預設判定應為「不同所指」，要標成學界分歧必須舉證。**
- **根因 4 抓到反向形式**：BF-36 把 FoFS 的「胸部下壓時最大**髖屈曲角** 25–30°」讀成「髖部跟隨**下壓**」，而 SoSF `45:7` 明寫同一時刻「While the shoulders are moving down, the hips are moving **up**」。**關節角與空間位移在同一時刻可以方向相反**——本庫第一次抓到這個方向的錯誤。
- **ST-09 是終點錯掛**：「避免腰椎過度前凸」是傷害預防建議，卻掛在水動力標題下；教材三處（FoFS `26:198` hyperstreamline、`24:20` 蝶式拉手、`14:58` 水平放鬆時的重力效應）都說腰椎伸展在水中是常態或功能需求。三層均無「過度」的角度門檻，該主張在資料層不可操作。
- **新增欄位需求（本批第二個）**：demand 若引用阻力／效果百分比，必須帶「量測條件」欄。依據是 FR-44——同一個頭位操弄，手臂體側時 4–5.2%、雙臂過頭時 10.4–10.9%，差距超過兩倍。與第 3 批的「觀察參考系」欄一併在 Step 21 評估。
- **規格已同步更新**（`3489f5f`）：根因表擴充至 10 條（新增 10，擴充 2／3／4，根因 8 補上四次驗證結果），驗收條款新增第 6 條「跨層去重」（FR-43 的 Rinonapoli 2023 ＝ 第 2 層 Masters 篇，同一研究被兩層各計一次）。

#### 下一個執行點

- **Step 16 已全部完成**：C 類 39 條蒐證與裁決收尾。累計 **39/39**（高風險 5 ＋ shoulder-arm 14 ＋ ankle-foot 3 ＋ hip-knee 5 ＋ spine-neck 12），**四批合計零條原封不動通過**。
- **Step 16.5（插入）已完成**：相位詞彙 blocker 已解除（`8e7380d`）；`phase_model`、6 泳式 58 相位 registry 與 W017 均已落地。Step 17 的相位前置條件已清空。
- **Step 17 前置欄位已定案並落地（2026-09-02）**：`action_reference_frame`（W018）與 `measurement_conditions`（W019）已寫進 `_taxonomy.yaml` 契約、驗證器與測試；三筆既有 demand 已回填；順帶補上 `phase_model` 漏收進 `build_indices.py` 的既存漏洞。**W4 現在可以直接開始填，欄位結構不會再變。**
- **Step 17 與 Step 18（W4 四區圖譜填充）已全部完成（2026-09-02）**：實作清單的 Step 17 是 shoulder-arm 一區、Step 18 是其餘三區——**兩步都已隨四區落地完成**。四區一區一 gate、無平行，每區通過 `python tools/validate.py`＋負面詞清單 grep＋逐欄 `git diff` 才進下一區。四區合計 **content records 811 → 839**，`canonical/movement/` 現有 actions 7、muscle-groups 9、demands 16、interventions 5。四區都是 **0 ERROR、W013–W019 全 0**。
  - ⚠ **更正本檔先前兩處錯誤**：①原寫「下一步是 Step 18（覆蓋補洞與 `gap.free.up-kick`）」——**錯**，Step 18 就是四區填充的後三區，已完成，且實作清單裡沒有「覆蓋補洞」這一步；②原寫「muscle-groups 6」——**錯**，實測 9。
  - 17a shoulder-arm（`d3219d6`，codex）：FR-13／FR-17／BF-22 三則裁決落地。
  - 17b ankle-foot（`a0deeee`，主 session）：FR-41 升級、BR-35 拆成相鄰兩筆、ST-19 不動。
  - 17c hip-knee（前置 `8783b4f`，交付 commit 已推）：FR-40／BF-32／BF-33 落地，新增 `movement.action.hip.flexion`、`movement.action.knee.extension` 與對應肌群（股直肌的跨關節特性寫在 `cross_joint_characteristics`）。
  - 17d spine-neck（前置 `c83432b`）：FR-31／FR-44／BR-43／BR-42／FR-10 五則各落一筆 demand，新增 `movement.action.trunk.axial-rotation`，BR-42 另落一筆 intervention，並把 **BF-36 併入既有的 `movement.demand.fly.first-kick.timing-and-wave-reception`**（與 BF-32 同一則體波規範，依 Step 16 的併案指示）。
- **spine-neck 落地時攔到一處來源誤認（已更正）**：原規劃寫「`src.gonjo-2021` 已存在且 verified」，實際登錄的是同年另一篇（Sports Biomechanics，浮力與軀幹運動學，DOI `10.1080/14763141.2021.1921835`），**不是** FR-10 的證據（Scientific Reports，PMID 33436944／PMC7804020）。已另建 `src.gonjo-2021-body-roll` 並在 notes 標明兩篇不得互相替代。`_sources.yaml` 554 → 555。
- **零值與缺口的落地方式**：FR-31 的「划距」「力量傳導」、FR-44 的「頸椎伸展角」、BR-42 的「肩胛帶上提」、BR-43 的「呼氣時」全部只以**否定句**進 `limitation_context`／`remaining_boundary`，不另開 do-not-prescribe 條目；FR-31 的 `muscle_roles` 與 FR-44／BR-42／BR-43／FR-10 的 `action_ids` 一律留空並在 `diagnostic` 寫明留空理由（避免把體表代理指標寫成關節動作、把穩定肌寫成驅動端）。
- **覆蓋率實測與 C 類證據供給耗盡（2026-09-02）**：拿 `plans/movement_coverage_denominator.yaml` 的 58 個相位比對 16 筆 demand，**覆蓋 13／58**（free 4/11、breast 4/9、fly 3/11、udk 1/7、starts-turns 1/13、**back 0/7**）。**這不是漏做**——四份 C 類證據包的「可直接產出 demand」清單已全數落地，剩下 45 個相位沒有任何 C 類裁決授權產出內容，硬填就是憑空發明。要再往前推只有兩條路：跑新一輪 C 類蒐證，或接受現有覆蓋率先上線。
  - 另兩項實測：`free.early-pull-through`（`heinlein-2010-phases`）有 demand 但**不在分母裡**——是分母的登錄缺口，不是 demand 錯（W017 過關，registry 在 `_taxonomy.yaml`）；`gap.free.up-kick` 經比對確認為真實內容缺口（分母裡連 `free.up-kick` 相位都沒有），維持記錄在分母的 `known_gaps`，不在 canonical 造記錄。
- **Step 19（my-site movement 同步層）已完成（2026-09-02）**：my-site commit `c3cd91c` ＋ `169ece1`，CI run `33604385127` success。`sync_movement()`＋`_atomic_write_yaml()`＋`tools/test_sync_movement.py`（該 repo 第一支測試，純 python，8/8）。當時實測出站 0/37（37 筆全 `draft`，規格即 draft/withheld 不出站）；**發布狀態已於同日改判，現為 37/37 出站、diagnostic 命中 0**（見下方「發布狀態」一則）。刻意未寫 `data/movement/`：Step 21 的順序是先推 my-site 相容 sync、再合併 canonical。
- **Step 20 派工規格已交付（2026-09-02，`e643c5e`）**：`plans/Step20_movement版型派工規格.md`。三個設計決策在規格裡定死，執行者不得自行更改：① 版型先假定資料為空；② `phase` 一律綁 `phase_model` 成對顯示，**不給跨模型的中文相位對照表**（BK-26 裁決：跨模型相位名不可互換不可換算，給了對照表等於默許換算）；③ interventions 的 `safety_stop_conditions` 置頂不可收合、demands 的 `measurement_conditions` 不得收合（抽掉量測條件＝把有條件的結論講成無條件）。`limitation_type` 是整句敘述不是分類鍵，故 interventions 平鋪不分組。

- **發布狀態：37 筆 `draft` → `published`（2026-09-02）**。這題原本被寫成「要使用者拍板」，是**我把標準搞錯**：`_taxonomy.yaml:232–239` 明寫證據狀態／決策狀態／發布狀態是三個獨立軸，`publication_status: published`「只代表可對讀者發布，不等於所有主張因果確定」。`claim_status` 與 `action_status` 是**跟著記錄一起出站的誠實標籤，不是發布閘**（`sync_vortex.py` 的 `MOVEMENT_COMMON_FIELDS` 已含這兩欄）。拿「證據等級不夠」擋發布等於自己發明一道契約裡沒有的門檻，所以直接改，`claim_status`／`action_status` 一律不動。改後 `tools/validate.py` **0 ERROR、W013–W019 全 0**（W015 published demand 的 `derived_from_ids`、W017 published 完整性都過），`tools/test_sync_movement.py` **8/8**，真實 canonical **37/37 出站、diagnostic 命中 0**。
- **圖譜定位已由使用者定案：列舉式，不是裁定書**。使用者明確排除三件事——① 不做「某相位各肌群各出多少力、誰主導」；② 不判定某個泳者被哪個結構限制；③ 不規定「該練什麼、拉到什麼角度」才算達標。**有就標，或把可能的狀況都標示出來即可**。實查 16 筆 demand 的 `public` 敘述，內容本身早已是列舉且自我設限的寫法，偏差只在標籤與框架文案，故不動內容。此定位已寫進 Step 20 規格 §2 並列為退件條件（文案不得出現上述三類斷言，例如不得寫「找出限制你的那塊肌肉」）。

- **Step 20（my-site movement 版型）已完成並上線（2026-09-02）**：codex 交件 `layouts/vortex/vortex-movement.html`＋`static/css/vortex-movement.css`（`vx-mv-*` 自足前綴）＋`content/vortex/movement/_index.md`＋側欄一條，my-site commit `97a76e6`；修繕輪 `f394a87`。驗收退回三件事，全由主 session 手改（微 diff 不重派）：
  - **codex 對著改版前的規格施工**：16:58 shotclock 觸發時我的規格改寫還沒落地，交件的空狀態寫成「尚未發布／目前仍是草稿狀態」、且缺覆蓋率聲明。已改成「資料尚未同步」並補 13/58（back 0/7）與「空白＝還沒蒐證到，不是判定不存在」。**教訓：規格改寫與排程派工之間要對時，shotclock job 的 prompt 內容變動後必 cancel 重排**。
  - **`measurement_conditions` 的形狀被規格寫錯**：規格把它當字串，實際是 `list[dict]`（`quantity`／`value`／`conditions`／`extrapolation_boundary`／`endpoint`／`source_id`，全庫 11 個區塊）。頁面直接印出 Go map dump。已改寫成逐區塊展開＋每區塊自帶來源行＋`endpoint` 中文對照。**教訓：規格給欄位值域時要附真實 YAML 片段，不能只寫欄位名**。
  - **交叉參照印原始 ID**（`movement.action.shoulder-complex.elevation`）：已建 `$nameById` 查表，查不到才 fallback 回 ID（同 my-site CLAUDE.md 那條「Hugo `index` 查不到回空字串且不報錯」的鐵則）。`body_position` 同樣補中文對照。相位名**維持原文不轉中文**（BK-26：相位名綁 `phase_model`，跨模型不可換算）。
- **Step 21 的兩個掛帳決策已裁決並落地（2026-09-02，接在 rollout 之後）**：
  - **W013 升級成 E012（ERROR）**。理由不是「樣本量夠了」而是這組欄位**打錯字會 fail-open**：`sync_vortex.py` 的 `MOVEMENT_HIDDEN_STATUS` 只擋 `draft`／`withheld` 兩個字面值，所以 `publication_status: publised` 不在擋單上，草稿直接上公開站；`action_status` 拼錯則 `do-not-prescribe` 與 W016 的 evidence-gap 閘一起穿透。這與 E010（診斷層洩漏）同一風險類別，維持 WARN 等於留一條靜默的發布漏洞。升級前後實測皆 0 筆，無存量違規。**已跑行為測試**：注入 `publised` → 驗證器 exit 1 並指名該條目與欄位，還原後 exit 0（不是只登錄代碼就算數）。
  - **「movement 是 W003 孤兒層」這個判讀本身是錯的，根因在檢查器不在內容**。`collect_outbound_ids()` 只認 `links.*`，而 movement 四個檔**一個 `links` 都沒有**——它用 `action_ids`／`demand_ids`／`derived_from_ids`／`muscle_roles[].muscle_id` 表達關聯。已把這組欄位同時補進出邊與入邊。實測 W003 **528 → 468**：清掉的 60 筆 = movement 全部 **37** 筆（先前記的「34 筆」是舊數字，已過期）＋ `technical-analysis.yaml` **23** 筆——後者代表 `derived_from_ids` 這座橋一直在生效、把那些技術卡接出了孤兒狀態，只是 W003 看不見。**所以「要不要補反向 cross_ref」這題不成立**，不需要為了消警告去加關係。
- **Step 21（rollout）已完成（2026-09-02）**：順序照 `sync-from-vortex.yml` 的定義走——該 workflow checkout Vortex 的是 **`master`**，所以必須先推 my-site 版型、再合併 canonical 到 master。實際執行：my-site `97a76e6` 推 → Vortex 合併 `f6dfd60` → `notify-mysite` 觸發 → cortex sync commit → deploy，四段全 `success`。線上實測：13/58 與「列舉式的圖譜」在頁上、`資料尚未同步` 已消失（資料已同步）、44 個 `vx-mv-entry`、`map[`／`<nil>`／`%!`／`ZgotmplZ` 各 0、**可見的原始 ID 0 個**，且 `perception_probe`／`discriminators`／`type_diagnosis`／`signal_structure`／`manipulation`／`contrast_question`／`diagnostic` 七個診斷鍵**線上命中全 0**。

- **Step 22（仰式覆蓋）已完成（2026-09-02，`19d0c22`）**：派工規格 `plans/W5_仰式覆蓋派工規格.md`（`827ae7e`＋`bff9bd9`），執行者 codex，主 session 驗收。**覆蓋率 14/59 → 21/59，back 0/7 → 7/7**（demand 記錄 16 → 23）。新增 actions 5、muscle-groups 5、demands 7，三檔尾端 append-only。
  - ⚠ **更正我當天稍早報的「13/58 → 20/58」——分母用錯了**。我拿 `plans/movement_coverage_denominator.yaml` 當分母，但**該檔第 10 行自己寫明「兩邊相位集合若分歧，以登錄表為準」**，而登錄表（`_taxonomy.yaml#movement_phase_registry`）是 59 個相位不是 58——差的那個是 `free.early-pull-through`，它有 demand 也有登錄，只是規劃檔沒收。所以自由式是 **5/12** 不是 4/11，總數是 **21/59** 不是 20/58。錯誤數字一度上線，已隨本輪修正。**規劃檔不是分母真相源，canonical 的 registry 才是。**
  - ⚠ **更正上一輪的範圍判斷**：原規劃寫「跑新一輪 C 類蒐證，照 `plans/證據包_蒐證派工規格.md` 的批次 5」——**錯**。清點仰式 A 類裁決檔得 26＋2＋5＋4 ＝ 37 ＝ 全部 BK 主張，**沒有任何未蒐證的 C 類條目**，所以不存在「批次 5」。本輪的正確性質是**撰寫輪**（拿已裁決的 A 類直接落 demand），不是蒐證輪。
  - **BK-26 差點被違反**：A 類裁決通篇用四段式（第一下掃／第一上掃／第二下掃）詞彙，若把它們映射到 `descriptive` 的 `pull` 相位，等於主張兩套分期的**邊界對齊**——這正是 BK-26 禁止的換算。改由 `back.tech.11`／`back.tech.14` 的原生 descriptive 證據供給 `pull`，**不用任何 BK 裁決**。
  - **負面清單 11 條**：BK-01/02/03（出水期）、BK-11（前伸期）、BK-12/13/14＋BK-18/19/20＋BK-22（四段式）、BK-27（脊椎旋轉）。措辭要點：**這些不是被否決，是等一套能承載它們的相位鍵**，候選是另行登錄 `fernandes-2022-sweep`（前例：`early-pull-through` 就是為了 FR-17 而登錄進 `heinlein-2010-phases` 的）。
  - **BK-30 錨點落地**：仰躺時「朝水面」＝腹側＝前側，故 **up-kick ＝髖屈曲、down-kick ＝髖伸展，與自由式相反**。C6／C7 用 `poolside_direction` 分出「池畔可見方向」與「解剖學動作」兩欄——大量既有文件把這兩者寫混，根因就是缺這道分欄。
  - **`action_status` 七筆全 `provisional`**：Neumann 裁決的是「命名」，沒有任何一層量過水中角度或時序，標 `ready` 會超額宣稱。`claim_status` 六筆 anatomy／一筆 `swimming-kinematics`（C3 pull，來源 `src.maglischo-2003-b`＋`src.gonjo-2020-c`）。
  - **數值紀律硬過閘**：`back.tech.11` 的肘角 90–100° 出自教學模型而非量測，故七筆 demand 散文**一律不出現數字**，改用定性語言——**沒有為了滿足 W019 去編造六欄 `measurement_conditions`**。這是「誠實優先於過閘」的一次實例。
  - 驗收（看 `git diff` 不看 exit code）：0 ERROR、W014/W016/W017/W018/W019 全 0；17 筆 ID 逐字相符；釘死欄位零違規；新增散文無 `°`／`%`／`r=`；`canonical/movement/` 無下掃／上掃（555/574 行是既有蝶式條目）；「主導／徵召」4 處全為**否定句**。W003 孤兒 **468 → 459**，9 筆 `back.tech` 因 `derived_from` 被指入。
  - **codex 第一次派工零產出（exit 0）**，根因不是 prompt 太弱而是**技能層攔截**：codex 自動載入 `~/.codex/skills/plan-check/SKILL.md`，該檔明寫「輸出六步後停下等使用者確認」，我原本的「不要輸出計畫」壓不過技能層指令。規格加上「**不得呼叫 plan-check，也不得呼叫任何會要求使用者確認後才繼續的技能**」後重派即正常執行。

#### 派工分配（實測後定案）

Sonnet sub-agent 與主 session 吃**同一個 Claude 5H 配額**，派它不換視窗；要換視窗只有 codex（訂閱制獨立池）。Step 12b-2 拿來當對照實測：同一份 spec，**codex 0 處證據越界 vs Sonnet 6 處**，且 codex 未經提示就自己選對 `evidence_profile: synthesis-inference`（正是 Sonnet 那批我得手改的六處之一）。據此 **Step 14–20 全數走 codex**，主 session 只做裁決與驗收。

注意：`codex exec` 會出現「只輸出計畫就 exit 0、零檔案異動」，派工 prompt 開頭必須加「立即執行、不要等確認、沒寫檔就是失敗」指令區塊；驗收一律看 `git diff` 與實際產物，不看 exit code。

**使用者需求**：檢視 my-site「骨關節動作 · 命名校正」是否有錯，並規劃延伸到各泳姿動作使用的肌群、相應訓練與拉伸／活動度內容；本輪要求把計畫書與交接單保存進 Vortex。

**計畫真相源**：`plans/骨關節動作肌群訓練伸展圖譜_plancheck.md`。該檔已包含 plan-check 六項：目標狀態、affected/excluded scope、服務情境與分散邏輯、分階段執行路徑、runtime／structural 風險、逐項 preflight／rollback 與可執行驗收。**依 plan-check gate，使用者說「開始」前不修改 canonical、驗證器、同步碼或網站。**

#### 稽核結論

- 現有公開章仍是 **13 張命名校正卡**，不是完整動作圖譜；它由 `technical-analysis.yaml` 單一資料源供頂層 joint 頁與六式頁共用。
- Vortex 底稿有 **183 條關節主張**（A 解剖 136、B ROM 8、C 泳姿特定 39）。A、B 已裁決；C 類已完成高風險 5 條、shoulder-arm 14 條與 ankle-foot 3 條，共 **22/39**；餘 17 條依 Step 16 處理，不得以 Neumann／Nordin 補成泳姿事實。
- 13 卡語意處置：**5 條必修**（`free.tech.38`、`free.tech.39`、`udk.tech.30`、`fly.tech.37`、`starts-turns.tech.48`）；**7 條須把解剖事實／泳姿推論／教學應用分層**（`free.tech.36/40/41`、`back.tech.30`、`breast.tech.36/37`、`starts-turns.tech.47`）；`free.tech.37` 核心可保留並補量測邊界。
- my-site `vortex-joints.html` 目前有顯示 certainty 與 optional evidence，卻**沒有解析並顯示 `mechanism.source_ids`**；讀者看得到色圓，看不到來源。
- `periodization/dryland.yaml#flexibility_mobility` 有三個直接相關衝突：①蛙式以「髖內旋讓腳掌外翻」概括全相位，與 `breast.tech.36` 的髖外旋描述互撞；②蹠屈不足預設腓腸肌伸展，方向不對；③ sleeper stretch／後囊鬆動被寫得過度接近預設處方。

#### 架構決策

保留 joint 頁作「13 個高風險命名校正案例」，另建 `canonical/movement/`：

1. `actions.yaml`：解剖動作；
2. `muscle-groups.yaml`：一般肌群能力與別名；
3. `stroke-demands.yaml`：泳式 × 相位 × 體位 × 池畔方向 × 解剖動作；
4. `interventions.yaml`：有條件的訓練／活動度／伸展決策；
5. `_index.yaml`：讀者路徑與覆蓋索引。

肌肉角色至少分產力、離心煞車、關節穩定、力量傳遞。每項活動度介入都有 `conditional／not-routine／evidence-gap` 明確決策；「補齊」不等於每條肌肉都硬配一個伸展。每項介入必填 `affirmative_conclusion / works_when / fails_when / how_to_identify / action / remaining_boundary`。

#### 本輪修改邊界與檢查

- 本輪只新增 plan、更新 HANDOFF／`_INDEX.md`；**未動 canonical、my-site、swim-coach**。
- 先前只跑過結構 validator，結果 0 ERROR；這不被當成 13 卡語意正確的證明。
- `reports/validation_report.md` 因檢查只改了生成日期，本輪已還原，不把無關 generated diff 帶進計畫 commit。

### 下一步建議

**⚠ 以下第 0～4 項是 2026-09-03 覆蓋率補滿後重寫的當前建議；再下方的第 0～N 項是達成 59/59 過程中的歷史稽核軌跡，保留供追溯，不再是待辦。**

**⚠ 2026-09-04 injuries 批收工後更新接手順序：W003 已從 392 走到 126，剩下的 126 筆裡沒有一筆是「掃描器漏抓」了。** 分佈是 psychology 70（內容工作，且 `evidence_from` 那條捷徑不能走——理由見本檔最上方）、injuries 14（13 筆刻意不接＋1 筆 `_asian-epidemiology-supplement` 是內容缺口）、matrix 12（四個 links 鍵**沒有合法目標**，錯誤 17 已查證）、periodization 19（需要新內容）、technical-analysis 8 與 water-sense-levels 2（`free.L0`／`back.L0` 是 `l-indicators` 的內容缺口）、actions 1。**接線這條軸到此為止。**

**⚠⚠ 2026-09-04 再更新（`action_status` 軸已開工並走完，見本檔最上方「錯誤 33」）：下面 A 項所寫的「51 筆／74 筆」與「這是查文獻的工作」已被實作結果取代，A 項保留供追溯，不要照著開工。** 真正的候選是 **4 筆**（W020 的 (a)(b) 兩個必要條件在現有資料裡互斥，交集為 0），四筆都已逐筆查完文獻、**0 筆可升**，其中一筆（udk 仰躺上踢）已查證到「該文獻學界明文說不存在」而封閉。**下一步改做 psychology 70 筆的內容軸**——那是本階段唯一還有大量實料可推進的地方。**但先讀本檔最上方的錯誤 34 再動手**：心理層整檔沒有 `links:`／`cross_ref_ids:`，且檔內三種看似關聯的欄位（`bridge_zh` 敘事轉場、`l_levels` 裸 L 級、`diagnostic.abc_link` A／B／C）**全部沒有合法目標**（全庫 26 個 L 級 id 都是泳式專屬、三型是無 `id` 的 dict 鍵）。**這一章的第一步是登錄表決策——要不要開泳式無關的 L 能力帶與 A／B／C 三型實體——不是接線，也不是補欄位。** 直接照字面去把 `l_levels` 轉成邊會同時踩到錯誤 18（詞彙歸屬不是邊）與「不要為了數字造關聯」。

（以下為 W011 收工當時寫的順序，water-sense-levels 那 26 筆已於同日接完，保留脈絡）：先做 A，再回頭處理 W003 的 water-sense-levels 26 筆。 W011 過程中另外累積了兩筆可延續的小事：① `src.2024-2025`、`src.coach-observation`、`src.the-race-club`、`src.swim-like-a-fish-2025` 四筆仍是 `unverified` 佔位，**這輪四次追查佔位來源，四次都追到真論文或真出處**，這四筆值得用同一套做法再走一次；② `src.liu-2025-core-stability-youth-swimmers` 的更正啟事（PMID 41709241）內容未取得——PMC 對 curl 只回樣板、BMC 轉址 Springer 後回 303，換管道（機構權限或 DOI 解析）才拿得到，在那之前引用該篇數字要連帶意識到更正未核對。

- **A. 覆蓋率這條軸已經走完，不要再拿它當進度指標。** 59/59 是「每個登錄相位都有一筆記錄」，不是「每一筆都夠好」。**下一條軸是 `action_status`**：全層仍有大量 `provisional`（2026-09-04 實測 74 筆），每一筆的 `diagnostic.assessment_note` 末段都已寫明「要推上去缺什麼」（多半是關節角度—時間曲線或樣本交代）。**優先讀那些末段，它們是現成的研究待辦清單，不必重新盤點。**

  **⚠ 2026-09-04 補充（開工前已盤點過，先讀本檔最上方那一節再動手）：這是查文獻的工作，不是改標記的工作。** 盤點發現 `action_status` 幾乎是 `claim_status` 的鏡像（54 筆 `ready` 全是 `supported`，128 筆裡只有 4 筆做過獨立判斷）。**最順手的做法——把 `action_status` 對齊 `claim_status`——會抹掉那 4 筆全庫唯一正確的行動判斷。** 判準已補進 `_taxonomy.yaml#action_status.values[].criterion`，並由 **W020** 強制：demand 要升 `ready` 必須有非空 `measurement_conditions`，**只改標記不算升級**。正確順序是：讀 `assessment_note` 末段 → 去補該相位的專項量測文獻 → 寫 `measurement_conditions` → 最後才動 `action_status`。

- **B. 兩個登錄表層級的缺口，不是覆蓋率缺口，不要混淆。** ①`gap.free.up-kick`——分母裡連相位鍵都沒有，維持記在 `movement_coverage_denominator.yaml` 的 `known_gaps`，**不在 canonical 造記錄**。②**udk 上踢結束到下一次下踢的交界沒有登錄鍵**，因此週期性的膝屈曲目前無人擁有（`kick-initiation` 那筆只擁有離牆後的一次性第一踢，刻意不吸收）。②是新發現的，**要不要為它開鍵是登錄表決策，不是撰寫題**，開之前先確認素材是否足以撐起一筆獨立記錄。

- **C. WARN 債務：W003 126（孤兒條目）、W008 3（孤兒來源），合計 129；W001／W002／W011 均已歸零。** W011 於 2026-09-04 走完 63 → 42 → 29 → **0**（教學誤區 21 筆、技術分析 33 筆、心理 6 筆、L 指標 2 筆、感知協議 1 筆）；產出是四筆錯誤（錯誤 29–32）與四筆來源補登錄，不是補欄位。 W008 已於 2026-09-04 收尾至終端狀態——**剩的 3 筆是真實已驗證文獻等著被掛上主張，不該用「消警告」的方式歸零**（硬接會製造錯誤歸因）；其中 `src.lee-2008` 卡在相位模型登錄粒度（見本檔最上方錯誤 23）。 W002 於 2026-09-04 三輪走完 123 → 37 → **0**：前 86 筆是識別碼比對的機械遷移，**最後 37 筆裡有 8 筆同樣不缺來源、只是漏連機器鍵**（來源早就登錄在同一條目的別處欄位），真正需要查文獻的不到三分之一——把 W002 當成「缺來源、要去找文獻」來估工會高估數倍，第一步永遠是拿識別碼回查 registry。這輪的實際產出是**十三筆歸因錯誤**（錯誤 26–28，見本檔最上方），不是新登錄。除 W003 外全部先於本輪存在。**W003 走了六步：392 →（錯誤 16，補 `cross_ref_ids` 入邊）347 →（錯誤 18，拿掉散文與詞彙兩類假邊）403 →（錯誤 19，出入邊改對稱）399 →（starts-turns 三筆 injuries 接上 `technical_link_ids`）397 →（Class ② 33 筆章節號 → `cross_ref_ids`）349 →（technica 兩檔補 `links.l_indicators`，L 級 24 筆出邊＋指標 13 筆入邊）312 →（teaching-errors 52 筆孤兒誤區逐條配 `cross_ref_ids`，誤區 52 筆出邊＋技術分析 19 筆入邊）241 →（breathing 全域 16 筆出邊＋2 筆 `links.drills`，20 筆脫離孤兒；perception `public_layer_pointers` 自造鍵改機器鍵）220 →（periodization 14 筆出邊，第二輪改用 YAML 鍵名重掃才補齊）198 →（technical-analysis 42 筆標題級點名出邊＋3 處 `evidence_from`／2 處 `cross_ref` 散文機讀鍵補收，46 筆脫離孤兒）198 → 152 →（injuries 14 筆條列項點名出邊，含跨 domain 接 `canonical/breathing/`；另 7 筆 categories 詞彙表由 `id`／`zh` 改 `key`／`name_zh`，不再被 `iter_entries()` 誤判成條目）**126**。下表分類已於 2026-09-04 重跑，以 W003=349 為準（分類方法：對每一筆孤兒實際打開 YAML 看它有哪些關聯欄位；腳本存在 `tools/classify_w003_orphans.py`）。

  **已接第一批（2026-09-03）：`health/drafts/` 三筆 starts-turns 傷害的 `technical_link_ids`。** 接法是先讀 `links.technical_link` 那句人讀散文說了什麼，再去 `technical-analysis.yaml` 找**那句話點名的機制**，不是找標題像的條目：
  - `diving-cervical-injury` ＋ `starting-block-impact` → `starts-turns.tech.42`（髖屈 15° 是入水軌跡控制的關鍵——打太直＝角度太陡）＋ `starts-turns.tech.13`（入水深度最優 −0.92 m）。兩筆散文都只寫「水深／角度」，所以**刻意不加 `tech.20`**（計步判距、頭不抬）——雖然它對得上風險因子「高速衝刺末端視野受限」，但加進去會讓機器鍵比人讀鍵多講一件事，兩層就此脫鉤。
  - `flip-turn-wall-push` → `starts-turns.tech.38`（翻滾啟動時序太早／太晚）＋ `tech.21`（觸牆膝屈曲 100–120°，tuck 過深過淺）＋ `tech.22`（腳觸牆深度決定推蹬方向，r = 0.76）。散文寫的是「時序與足位精準度」，這三筆正好是時序一筆、足位兩筆。傷害條目引的 `src.pmc6409673-c` 與 `tech.21` 引的 `src.pmc6409673-b` 是同一份研究。
  - **W003 只掉 2 不是 3**：三筆都離開孤兒名單了（已 grep 確認），代表其中一筆本來就有入邊、不是靠這次才脫離。數字對不上時先問哪一筆本來就不在名單裡，不要先假設漏改。
  - `indices/gap_report.json` 的 `unlinked_records` 同步為 **397**，與 W003 相等（錯誤 19 之後兩者共用同一份邊定義，對不上就是又分岔了）。

  | 類 | 數量 | 形狀 | 該怎麼處理 |
  |---|---|---|---|
  | ①`links` 欄位在、但子鍵全空 | **38** | `health/injuries.yaml` **25**（`mechanism_link`／`technical_link`／`perception_link` 三鍵皆 `None`）＋`development/matrix.yaml` **12**（ADM 四鍵皆 `[]`）＋`periodization/structure.yaml` **1** | injuries 那 25 筆依錯誤 20 已判為「不該接、無散文依據」；matrix 那 12 格**不該接、接不了** |
  | ②有 `cross_ref` 自由文字、但 `cross_ref_ids` 空 | **32** | 全部是 `teaching-errors.yaml`，文字寫的是**章節號**（「技術分析 §3.1」「§柒」）而不是穩定 ID，所以 W001 抓不到、W006 也抓不到（鍵存在只是空陣列） | 要人工把章節號對回實際條目 ID。**這 32 筆是「語意上有連、機器上沒連」，最容易被誤讀成內容缺失** |
  | ③完全沒有任何關聯欄位 | **327** | technical-analysis 88／psychology 70／teaching-errors 52／water-sense-levels 26／injuries 15／l-indicators 13／zones 12／taper 10／dryland 9／structure 9／breathing 21（regulation 6＋physiology 5＋training 5＋framework 3＋safety 2）／actions 1／perception.free 1 | 這才是真的孤立。**但先別急著補連結**——先確認這些條目是不是本來就該獨立，不要為了讓數字好看而造關聯。**唯一已確認該接的是 water-sense-levels 那 26 筆**（injuries 的 `perception_link` 文字已在點名它們，只是沒填 ids） |

  **本輪重跑的意外發現：injuries.yaml 的 40 個 W003 孤兒不是同一種東西，要拆四堆看**（動手前必須分清，否則會把不該接的當成待辦）：

  | 分堆 | 數量 | 性質 | 該怎麼處理 |
  |---|---|---|---|
  | all-None injuries 條目 | **25** | 三個 prose 鍵全 `None`，落 Class 1 | 依錯誤 20 已判「不該接」，補連結等於發明臨床主張 |
  | 分類骨架（categories＋meta） | **8** | `A-shoulder-upper`／`B-lower-spine-strokespecific`／`C-nonMSK-medical`／`D-endocrine`／`D-systemic-acute`／`E-acute-trauma`／`F-pediatric-growth`＋`_asian-epidemiology-supplement`；它們用 `category` 欄位被引用而不是引用別人，落 Class 3 但性質不同 | 本來就不該有出邊——它們的角色是被引用，跟 water-sense-levels L 級同型。**這是「入邊被非 `links.*` 的方式表達」，如果要清出 W003 就得再加一個對稱面**：讓 `category:` 欄位計為對 category 條目的入邊 |
  | perception-only prose | **4** | `cold-water-shock`／`drowning`／`shallow-water-blackout`／`sipe`——都只有 `perception_link` 散文，`perception_link_ids: []` | 按 `water-sense-levels.yaml` 沒有 stroke-agnostic L 級實體的事實，`perception_link_ids` 一律不填。**永遠留在 W003，不算債** |
  | 無 `links` 塊的 injury draft | **3** | `iron-deficiency-swimmer`／`oral-contraceptives-performance`／`sci-hip-flexor-contracture`——draft 檔沒寫 `links:` 欄位，build 產物就是 `links: None`（不是 `links: {sub: None}`），因此落 Class 3 而不是 Class 1 | 這是 draft 模板不一致而非缺連結。要清出 W003 有兩條路：（a）draft 補 `links:` 空塊、rebuild；（b）承認這 3 筆與 all-None 25 筆同性質，不接。**兩條都不改變事實：這些 injuries 都是內容獨立的、不需要對外連結** |

  **⚠ 上面這張四分堆表已於 2026-09-04 全部結案，結論見本檔最上方那一節；下面三段保留追溯脈絡，不再是待辦。** 逐堆對照：**all-None 25 筆**——錯誤 20 判「不該接」的**前提是「沒有散文依據」，這一點只成立一半**：這 25 筆的散文確實沒寫在 `links` 裡，但寫在 `risk_factors`／`prevention`／`red_flags` 的**條列項**裡，逐條讀完後有 12 筆點名了明確目標（`spondylolysis` → `fly.tech.29` 等），已接；剩 13 筆維持不接，理由逐條記在最上方。**分類骨架 8 筆**——不必如本表所寫「再加一個對稱面讓 `category:` 計為入邊」，那 7 筆 categories **根本不該帶 `id`**（改 `key`／`name_zh` 即可，與其餘四份詞彙表一致），剩下的 `_asian-epidemiology-supplement` 是真孤兒。**perception-only 4 筆**——本表寫「永遠留在 W003，不算債」是**錯的**：`water-sense-levels.yaml` 沒有 stroke-agnostic L 級實體這件事沒錯，但目標本來就不在 technica，在 `canonical/breathing/`；其中 3 筆已接（`drowning` 則靠入邊脫離）。**無 `links` 塊 3 筆**——`sci-hip-flexor-contracture` 走本表的路 (a)（draft 補 `links:` 並接 `free.tech.34`），另 2 筆走路 (b)。

  **錯誤 21（本輪重跑時抓到）：用戶交接單預測「第①類 41 是低估的」（意思是重跑後會更多）——實測是 38，比 41 低不是高。**

  - **預測與實測方向相反**：預測是「錯誤 18 讓 injuries 7 筆散文孤兒落入 Class 1」，但實際上散文只讓它們**離開孤兒名單**（在 fail-open 期）、不讓它們**進入 Class 1**。錯誤 18 修正後，散文不再算邊，這 7 筆變成新孤兒；但它們的 `links` 子鍵不是全空（`perception_link` 有值），所以落 Class 3 而不是 Class 1。Class 1 的定義是「子鍵全空」，只受「新接了 3 筆 injuries」影響（-3），因此 41→38。
  - **這一則不是我犯的錯，是用戶預測跟實測不合，我把它記下來說明分類邏輯的細節**：Class 1／Class 3 的邊界在「子鍵是否全空」不在「有無出邊」。散文 + 空 ids = Class 3，不是 Class 1。

  **錯誤 17（上一版這張表寫完就發現，已更正）：把第①類寫成「幾乎全是 ADM 格」「設計時就打算連、後來沒接上的空殼，接線目標明確，是四類裡最該先做的」——兩句都錯。**

  - **錯在數字歸屬**：41 筆裡 ADM 只佔 **12**，`injuries.yaml` 才是大宗（**28**），另有 `periodization/structure.yaml` 1 筆。我把一個總數整包掛給了看起來最像的那個檔。
  - **錯在「接線目標明確」**：ADM 那 12 格是 `physical`／`mental`／`life` 三支柱 × 四階段的**全部**，`technical` 四格則四個鍵都填著（`standards` 各 22、`drills` 2–9、`l_indicators` 2–4）。去讀四個 links 子鍵的目標檔才發現：`development/technical-standards.yaml` 全部 22 筆是 `std.{free,back,fly,breast,start,turn}.*`、`Drills/` 七個檔全是入水泳姿練習、`technical_analysis` 是 `{stroke}.tech.N`、`l_indicators` 是 `{stroke}.{level}.{aspect}`——**四個目標檔裡沒有任何一筆體能／心理／生活技能內容**。非技術支柱的空 links 是**每格都寫滿四個鍵的結構對稱**，不是未完成的接線；那 12 格根本沒有合法目標可指。
  - **這正是本輪已經記了五次的同一個動作**：我看到「鍵在、值空」就推論「打算做但沒做」，沒去查那個鍵有沒有東西可指。**判斷一格空白之前必須先打開目標檔看它裝什麼**，不能從欄位名反推意圖。

  **真正該接的是 injuries 那 28 筆**：同檔另有 **16** 筆的 `mechanism_link`／`technical_link`／`perception_link` 是填著的（如 `swimmers-shoulder` → `free.tech.10`、`breaststrokers-knee` → `breast.tech.36/37`），代表這個接法在本檔內已成立且有現成範例，那 28 筆是真的漏了。**順帶查到一條沒接上的線**：即使是填著的那 16 筆，`perception_link` 的文字都在點名 L 級（「L4–L6 手感與全身張力」「L0 呼吸感知」），但 `perception_link_ids` **全部是空陣列**——而 `water-sense-levels.yaml` 的 26 筆（`free.L4`、`back.L2`…）正好整批落在第③類孤兒裡。**第①類的 injuries 與第③類的 water-sense-levels 是同一條斷線的兩端，該一起做。**

  **錯誤 20（接完三筆之後、要接下一批時抓到）：上面那句「真正該接的是 injuries 那 28 筆」——**錯**。那 28 筆不是「漏填 ids」，是**從來沒寫過那個關聯**，而且其中大多數不該由接線來補。**

  做法是把 48 個 draft 的六個 links 欄位一次全掃出來看形狀（不是抽樣、不是憑 HANDOFF 記憶），結果：
  - **有散文的只有 16 筆**（正好就是上面說的那 16），其餘 **32 筆六個欄位全是 `None`**。沒有散文就沒有任何依據可以決定要指向誰——**替它們補連結等於當場發明一條臨床主張，那是寫內容不是接線**，不能算在「接線債」裡。
  - **`mechanism_link` 的實際契約跟我以為的不同。** 七筆已填的 `mechanism_link_ids`，它的 `mechanism_link` 散文**就是目標 ID 本身**（`exercise-amenorrhea` → 散文 `female-athlete-triad`、ids `['female-athlete-triad']`；`scheuermann-kyphosis` → `extension-low-back-pain`…）。也就是說這個鍵是**傷害條目 → 傷害條目**的機制上游關係，不是指向技術／感知層。
  - **於是那兩筆「有散文但 ids 空」的 `mechanism_link` 不是待辦，是誤用同一個鍵**：`breaststrokers-knee` 寫的是「踢腿外翻負荷與髖旋轉活動度可接『硬體邊界 vs 感知缺陷』判斷」、`swimmers-shoulder` 寫的是「前鋸肌耐力是 EVF 的硬體前提」——兩句點名的都是**框架概念**（CLAUDE.md 的核心概念），不是任何條目。硬要填就得指一個不存在的實體。**保持空的是對的。**
  - **結論：injuries 的接線債實際上已經清完了**，就是本輪這三筆。剩下的是兩件性質完全不同的事：①`mechanism_link` 鍵語意分裂（同一個鍵被當成「指另一條傷害」與「指框架概念」兩種用），要決定是拆鍵還是把後者搬去別的欄位；②那 32 筆無散文條目要不要補機制關係，那是內容工作、要有來源，不是接線。
  - **這一則跟錯誤 17 是同一型的第二次犯**：錯誤 17 是「看到鍵在值空就推論打算做但沒做」，這一則是「看到已填筆數 16 就推論其餘同型待辦」。兩次都是**從欄位形狀反推意圖，而沒有去讀那個鍵實際裝什麼**。差別只在錯誤 17 我是查目標檔才發現，這次是查同鍵的既有填法才發現——**「同一個鍵的既有值長什麼樣」跟「目標檔裡有什麼」一樣，都要先看過才准判斷一格空白**。

  **錯誤 18（動手接 injuries 的線時抓到，已修，W003 因此 347 → 403）：`collect_outbound_ids()` 把 `links` 底下**任何**非空值都當成一條出邊——這是 fail-open，藏掉 56 筆真孤兒。**

  - **兩半，都不是條目對條目的邊**：①**49 筆**靠 `links.development_stages` 撐著（`breathing/` 全部＋`periodization/` 大半）。那個鍵走 `LINKS_VOCAB_REF_KEYS`，值是 **taxonomy 詞彙**（`t2t` 這種），不是條目 ID——指向詞彙表不等於跟任何條目連上。②**7 筆**靠 injuries 的 `mechanism_link`／`technical_link`／`perception_link` **散文顯示字串**撐著，而它們配對的 `*_link_ids` 全是空陣列。那三個鍵是 S4b 凍結的自由文字（my-site 就當純字串印），**拿人讀的句子當機器邊**正是這一輪一路在抓的同一型錯。
  - **這句話推翻了錯誤 16 那段的收尾**。當時寫「已新增 `collect_cross_ref_ids()`，**出邊入邊都接上**」，語氣是「W003 的視野缺口清完了」。**沒有清完**：`cross_ref_ids` 是補上一個該算而沒算的欄位（誤報，減 45），這次是拿掉三類不該算卻算了的欄位（漏報，加 56）。**同一個函式同時有漏看與亂看兩種病，我只查了前一種就宣告收工。**
  - **修法**：`collect_outbound_ids()` 改成先按鍵類過濾，只認 `LINKS_ID_REF_KEYS` 與 `LINKS_IDS_KEYS`（＋既有的 movement 關聯欄位與 `cross_ref_ids`），docstring 裡把兩類 fail-open 都寫明。新回歸測試 `test_prose_and_vocab_links_are_not_w003_edges` 用三筆 fixture 釘住：散文＋空 `_ids` 不算邊、`development_stages` 不算邊（該筆**必須**被報成孤兒）、`technical_analysis` 算邊。
  - **WARN 上升是正確結果，不是退步。** 檢查器停止 fail-open，帳面一定變難看；照 2026-09-02「WARN 從 610 升到 612，我沒有假裝達標」的先例辦。**上表那三類分佈是 347 那個時點的，第①類 41 筆現在必然低估**（injuries 那 7 筆散文孤兒會落進來），動手前先重跑一次分類。

  **錯誤 19（寫錯誤 18 的收尾時抓到，已修，W003 403 → 399）：`build_indices.py` 是同一個複製迴圈的第三份——而且它的 docstring 就寫著 `"Mirror validate.py W003"`。**

  - **怎麼抓到的**：我原本要在本檔寫一句「`unlinked_records` 557 與 W003 403 是兩套定義，不要互相對帳」，寫之前去讀 `unlinked_records()` 想確認差在哪，才發現**它根本不是另一套定義，是同一套的過期複本**——它的入邊只認 `links.*`，`collect_movement_relation_ids()` 與 `collect_cross_ref_ids()` 兩組全漏，所以孤兒虛報成 557。**「兩者定義不同」這句話如果照原樣寫下去，就會把一個 bug 封裝成規格，往後誰去對帳都會被這句話擋回來。**
  - **順帶暴露出入邊不對稱**：驗證器主迴圈的入邊只認 `LINKS_ID_REF_KEYS`，出邊卻認到 `LINKS_IDS_KEYS`。於是 `perception_link_ids: [free.L4]` 能讓來源端脫離孤兒、**卻不替 `free.L4` 記一次指入**——同一個鍵在兩個方向有兩種語意。這正好會咬到下一件事：injuries 的 `perception_link_ids` 填完後，`water-sense-levels` 那 26 筆照樣掛在孤兒名單上。**已改成對稱**：出邊入邊共用 `collect_outbound_ids()` 一份定義，W003 403 → **399**（少的 4 筆是既有 `*_link_ids` 已指到的 injuries 條目）。
  - **修法一致：刪複本，不修複本。** `build_indices.py` 的私有入邊迴圈刪掉改呼叫 `collect_outbound_ids()`；`validate.py` 主迴圈的兩段入邊累計也刪掉、改呼叫同一個函式；`check_links_block()` 不再兼管入邊（少一個參數）。現在**全庫只有一處定義「什麼算一條邊」**，`indices/gap_report.json` 的 `unlinked_records` 與 W003 因此必然相等（實測皆 399），對不上就是有人又分岔了。
  - **⚠ 這一輪暴露出 harness 型測試的能力邊界，要記住**：我先試著把主迴圈改回舊寫法驗證新測試會不會變紅——**全綠**。因為 `_run()` 是主迴圈的重寫版，測試走的是 harness 那條路，**產品端主迴圈退化它偵測不到**。真正有效的證偽是去破共用的 `collect_outbound_ids()`（實測立刻變紅）。**所以測試只釘得住共用函式，主迴圈有沒有真的呼叫它得靠別的手段**——目前是驗證器逐行輸出比對（`C:/tmp/val.txt` vs `val2.txt`，SAME）。這是「commit + tests pass ≠ 實際生效」在本專案的具體形狀。

  ~~W002／W008 是一體兩面（顯示字串沒遷 `source_ids` → 註冊表那頭就沒人引用 → 報孤兒來源），**應該一起做而不是分兩輪**。~~ **← 這句的推論部分已被 2026-09-04 實測推翻，見本檔最上方「錯誤 22」。** 因果機制敘述沒錯，但那 86 筆命中的來源本來就有別人引用，與 W008 那 18 筆孤兒不相交——填完 W002 之後 W008 一筆沒掉。**W008 要當獨立題目做。** W011 是 🟠 條目缺 `observation_basis`，屬內容補寫不是工具問題。

- **D. ✅ 測試 harness 的複製迴圈已系統性掃完（2026-09-03）。共四處，全部處理。** `tests/test_validate.py` 的 `_run()` 自己重寫了 `validate.py` 主迴圈而不是呼叫它。第一、二處先前已補：加 `diagnostic` 層時產品端改對了、測試端沒跟上；`inbound_ids` 只累計 `links.*`，W003 有一半邏輯從未被覆蓋。

  **掃完後找到的第三、第四處比前兩處嚴重——不是「邏輯落後」，是「產品端有、測試端整段沒有」：**

  | # | 位置 | 漂移內容 |
  |---|---|---|
  | ③ | E004 受控欄位迴圈 | 產品端查五個欄位，harness 只列四個——**`joint_region` 零覆蓋** |
  | ④ | `also_strokes` 宣告檢查 | 產品端三條規則（須為 list／值須登錄／**不得自列本式**），harness **整段不存在** |

  **修法是抽函式，不是把漏的補進 harness**——補進去只會產生第三份可以再落後的複本。已在 `validate.py` 抽出 `check_links_block()` 與 `check_taxonomy_fields()`（含 `TAXONOMY_SCALAR_FIELDS` 常數，**日後加受控欄位只改這一個 tuple，測試端自動跟上**），產品端主迴圈約 90 行直接換成兩次呼叫，harness 換成同樣兩次呼叫。**驗證器逐行輸出比對完全相同**（`C:/tmp/val.txt` vs `val2.txt`，SAME），確認是純抽取不是行為變更。

  新增 `TestE004FieldsMissedByOldHarness` 六條，釘住 `joint_region` 與 `also_strokes` 三規則，另含兩條「合法輸入必須乾淨」讓整組可證偽。**已實測：把 `joint_region` 從 tuple 拿掉、把 `also_strokes` 短路掉，六條裡四條立刻變紅**。全套 **213 → 219 passed／8 subtests**（本輪最終 **222**，錯誤 18、19 各再加一條回歸測試）。

  **⚠ 掃「四處」時漏了一個地方：`tools/` 底下的其他工具也可能有複本。** 錯誤 19 就是 `build_indices.py` 的第三份複製迴圈，而我當時只掃了 `tests/`。**下次要掃複製迴圈，範圍是所有 import `validate` 的檔，不只測試檔。**

  **這是「commit + tests pass ≠ 實際生效」的反向版本：改對了，但測試證明不了它改對了。**四處全都是綠燈狀態下的零覆蓋，沒有任何一處會被測試結果暴露出來——只能靠逐行對照產品端才看得到。

- **F. ✅ `indices/` 陳舊已修，並已堵住複發路徑（2026-09-03）。** 重生 `tools/build_indices.py` 後 `record_count` **839 → 930**、`unlinked_records` **528 → 557**、`unused_taxonomy_values` **9 → 7**。上一次重生停在 `02b86a6`，此後**有 24 個動到 `canonical/` 的 commit**（總計 64 個）——也就是四個 JSON 已經落後將近整條 W4 的內容產出。
  - **根因是流程漏登錄不是工具壞掉**：`CLAUDE.md` 的收尾規則第 1 條只寫「動到 canonical 就重生 `KNOWLEDGE_MAP.md`」，`build_indices.py` 只出現在 S5 的完成紀錄裡，從來沒進固定流程。**它又是 committed 產物**，所以既不會被 `.gitignore` 忽略、也不會有人因為 diff 髒而想起來要跑——它就只是安靜地舊著。已把 `build_indices.py` 併進 `CLAUDE.md` 收尾規則第 1 條。
  - **重生後 `unlinked_records` 一度是 557、與驗證器的 W003 對不上——那個差額就是錯誤 19（見 C 項）。** 現在兩邊都是 **399**，而且是同一個函式算出來的。**這兩個數字從此可以互相對帳：對不上就代表有人又把邊定義分岔了。**

- **E. ✅ my-site 已同步並實測上線（`a089e38`，2026-09-03）。** `vortex-movement.html` 的硬編數字已是 **59/59**（六式分列），第四、第五次推翻的自我更正段落已補上，末段收在「空白理由有兩型、兩型都不是資料問題」。**線上實測**：`curl` Pages 頁面命中 `59 / 59`，Deploy Hugo workflow `success`，工作區與 `origin/hugo-source` 同步。
  - 蛙式腿外划那段是用戶裁決的落地形狀——**不裁決路徑往外／關節在伸展誰對，兩個都寫，改去交代辨識順序**（先看腳掌方向有沒有在膝髖開始伸展前轉好，再看有沒有維持住），並明寫不要拿「蹬得多快多用力」當判準。往後遇到同型的內在衝突照這個處理。

0. **✅ (B) 組兩欄核對已於 2026-09-03 完成**，全文在 `plans/B組_池畔可見方向與解剖學動作兩欄核對.md`（主 session 自做，未派工）。**核對推翻了本檔先前對 (B) 的三句描述**，結論如下：

   - **(B) 從 13 縮到 10 個可派工**：`set-position`／`takeoff`／`flight`／`entry`／`wall-contact`／`wall-push-off`／`turn-approach`／`starts-turns.breakout`／`udk.breakout`／`fly.entry-pause`（末者於 2026-09-03 驗證後歸入，見下）。
   - **`flip` 與 `wall-rotation` 移入 (C)**：翻滾與牆上旋轉是**整體剛體空間重定向，不是關節動作**——各關節在過程中主要維持相對姿勢。`joint-local` 框架無對應動作名，把「翻滾」寫成 `hip.flexion` 會讓讀者以為屈髖等於翻滾。卡在 `action_reference_frame` 的結構決策，不卡在解剖命名。
   - **`breaststroke-pullout` 移入新開的 (D) 類「素材缺關節層」**：素材 `tech.26/27/35` 全部在講技術選擇比較、最優深度與規則，關節詞彙掃過 `public` 全文命中 0。**缺的不是 ③（核對），是 ① 本身在庫內就沒有。** (D) 與 (C) 的差別：(C) 缺裁決，(D) 缺內容。
   - **`fly.entry-pause` ✅ 已驗證（2026-09-03），進 (B) 可派工**。**⚠ 錯誤 2：本檔原寫「BF-01～04 已含停頓描述」——錯。** BF-01（肩屈曲為主）／BF-02（肩外展傾向）／BF-03（肩內旋傾向）／BF-04（腕輕度屈曲）四條全在講入水瞬間的關節位置，`plans/關節主張裁決_蝶式.md` 全檔 grep「停頓」命中 0。真正的素材是 **`fly.tech.21`「入水停頓機制：水平動量轉換為垂直動量」**（`category: timing`，也是 `movement_coverage_denominator.yaml:272` 立此相位時引的證據），有起訖也有姿勢內容。派工時兩件事必寫進規格：①「拇指 45° 切入」是空間朝向**不得反推成關節旋轉**（缺陷 3，BF-05／BF-25 前例）；② `fly.tech.1` 寫「蝶式為連續波無停頓」與本相位字面衝突，實為週期速度結構 vs 入水瞬間緩衝兩件事，**記錄裡要寫明白但不必裁決誰對**。
   - **48 筆 starts-turns 素材裡 27 筆（逾半數）關節詞彙命中 0**，只有 2 筆是 `category: joint`。「素材已在庫內」對起跳段與牆段成立，對進牆／pullout 幾乎不成立。

   **派工前的前置工作（按順序，前兩項是 blocker）**：
   1. ✅ **已完成（`dd45e88`）**。**修 `technical-analysis.yaml` 的 `tech.42` 兩處命名錯誤（主 session 裁決，不派工）**：① 「肩關節要做出 sub-luxation 或 hyperextension 把肩往前推」——hyperextension 是手臂往身體**後方**、與「把肩往前推」方向相反，sub-luxation 是**病理狀態不是動作名**（寫成教學指令等於叫泳者主動製造半脫位）；正解是肩胛前突＋上迴旋＋肩複合體上舉，發生在肩胛胸廓層，即 `tech.48` 已裁決過的分層。② 「腰椎反弓」（＝腰椎伸展）與 `tech.47` 的裁決直接衝突——`tech.47` 已判「脊椎些微伸展」與「hollow body」互斥、必須擇一並寫明，且其 `public.cross_ref_ids` 已指向 `tech.42`，代表當時看到關聯但沒回頭改。**demand 的 `derived_from_ids` 會指向這兩筆，讀者追過去就讀到錯的命名，所以必須先修再寫。**
   2. ✅ **已完成（`dd1a362`）：`actions.yaml` 只新增一筆，30→31。**

      **⚠ 錯誤 3：本項原寫「新增三筆……`neck.extension`／`neck.flexion`（庫內完全沒有頸部動作）……不得用 `trunk.*` 頂替」——錯。** 實作前讀 `actions.yaml:1287` 發現 `movement.action.trunk.extension` 的 `joint_region` 就是 `spine-neck`，`aliases` 含「脊椎伸展／腰椎伸展」，定義本身寫著「脊柱伸展會加深頸椎與腰椎的前凸，同時減少胸椎後凸；因此同一個『伸展』在不同節段對應相反的曲度變化，**不標節段就無法驗證**」。庫內既有設計不是「漏掉頸部」，是「一筆脊柱矢狀面動作 ＋ 強制標節段」。另開 `neck.*` 會讓同一個動作有兩個 ID，比命名不直觀更糟；`tech.47` 要的是條目內標明節段，那筆記錄自己就在要求這件事。

      **更正後結論**：抬頭／下巴貼胸一律寫 `trunk.extension`／`trunk.flexion`，**並在 `observable_boundaries` 或敘述中標明節段為頸椎**。這條要進派工負面清單的正面對應項。實際新增只有 `shoulder-complex.scapular-protraction`（肩胛前伸，只有 retraction 缺對向，是上述錯誤甲的正解），`observable_boundaries` 已寫入界線句：手臂上舉到頭頂後把肩往前送記的是本條加肩胛上迴旋，不是盂肱關節伸展或過度伸展（後者方向相反）。`ankle-foot.supination` 與 `hip.internal-rotation` 雖同樣缺對向，**本輪不新增**——沒有條目要用就不造。
   3. ✅ **已完成（2026-09-03）**：驗證 `fly.entry-pause` 素材存在性 → 進 (B)（見上一節）。
   4. ✅ **已完成（2026-09-03）：三份派工規格全部寫完並推上 GitHub。**

      | 規格 | 相位 | commit | 釘死 ID 驗證 |
      |---|---|---|---|
      | `plans/W10_起跳段覆蓋派工規格.md` | `set-position`／`takeoff`／`flight`／`entry`（4） | `84bbd19` | 5 來源＋18 動作＋9 肌群＋4 相位鍵＋26 derived_from，MISS 0 |
      | `plans/W11_牆段覆蓋派工規格.md` | `turn-approach`／`wall-contact`／`wall-push-off`（3） | `8410b3c` | 4 來源＋10 動作＋7 肌群＋8 derived_from＋3 相位鍵，MISS 0 |
      | `plans/W12_出水段與蝶式入水停頓覆蓋派工規格.md` | `starts-turns.breakout`／`udk.breakout`／`fly.entry-pause`（3） | `d0397f3` | 2 來源＋14 動作＋9 肌群＋4 derived_from＋3 相位鍵＋3 前置記錄，MISS 0 |

      **三份都是零新增 `actions` 與 `muscle-groups`**（前置 2 已補齊唯一缺的 `scapular-protraction`），執行者只寫敘述文字。**跨規格擁有權分工**（同一批素材被兩相位共用時誰寫什麼，重述即退件）：`tech.47`／`tech.48` 由 W10 D4 入水（命名更正、腰椎擇一）與 W11 D3 推蹬（合計角度、流線時序）各持一半；`tech.44` 七要點由 W12 D1（③④⑤⑥ 維持與延後）與 W12 D2（①② 時序）各持一半，要點⑦呼吸決策兩筆都不寫。

      **負面清單三份都含**：不得裁決哪種設置策略較好、不得把計步／時機／規則改寫成關節語言充數、不得順手補 `flip`／`wall-rotation`／`breaststroke-pullout`、不得由空間朝向（45° 切入、掌心朝向）反推關節旋轉、**兩欄不一致處不得只寫解剖名而不寫池畔說法**。**正面要求三份都含**：頸部動作寫 `trunk.extension`／`trunk.flexion` 並標明節段為頸椎（W12 D3 另加胸椎節段）。

      **W12 有一個容易被執行者「好心改壞」的點，已寫進硬規則**：`udk.breakout` 那一筆的 `derived_from_ids` 前綴是 `starts-turns.`（`tech.34`／`tech.44` 的 `stroke` 欄本來就是 `starts-turns`），**全庫沒有 `udk.tech.44`**，改成 `udk.` 會把正確引用改成不存在的引用並炸 W014。

   5. **⬜ 下一步：發包執行。** 順序 **W10 → W11 → W12，串行不平行**——W11 的硬性前置要 grep W10 的 D4 是否落地，W12 的硬性前置要 grep 三筆既有記錄，平行發包會讓前置檢查失效。驗收看 `git diff` 與 `validate.py` 實際輸出，**不看 exit code**；每批驗收完立刻 commit。10 筆全部落地後：重跑 `build_knowledge_map.py` → 覆蓋數字 34／59 改 **44／59** → 同步 `my-site/layouts/vortex/vortex-movement.html` 的硬編數字 → 收尾流程。

   **核對最值得記的一筆**：`tech.43` 的後腿踢——池畔看到「後腿往上踢到接近垂直」，直覺對到「抬腿＝髖屈曲」，但起跳時軀幹前傾下潛，腿往上＝大腿往軀幹**後方**去＝**髖伸展**。與 BK-30（仰式上踢是髖屈曲）同一類、方向恰好相反。這就是兩欄核對存在的理由。

1. **覆蓋率現為 34/59，back 已滿（7/7）、(A) 組已清空。以下三類盤點完成於 2026-09-02，(A) 欄已於 2026-09-03 全數完成**——盤點方法是把 7 份 `plans/關節主張裁決_*.md` 的總表列全抽出來（164 列），用「原文主張」欄冒號前的相位前綴回推歸屬。**注意：這份盤點是人工核對過的，不要拿子代理的摘要當依據**——第一版 Haiku 盤點把蛙式整組錯位一格（BR-01～03 是「滑行」卻被歸成「外划」），全表重做才發現。

   ⚠ **更正本項先前兩處錯誤（2026-09-03，使用者質疑「不需要書裡有啊，只要知道動作長什麼樣子不就知道了」而發現）：**

   - **錯誤 1：把 starts-turns 那 11 個相位寫成「完全無裁決依據／兩本解剖教科書根本沒有起跳轉身內容」——錯。** `canonical/instructional/technical-analysis.yaml` 現有 **starts-turns 48 筆、udk 30 筆**，這 11 個相位每一個都有對應條目（set-position ← tech.3/4/5/9/41；takeoff ← tech.6/7/8/16/43；flight ← tech.10/42；entry ← tech.11/12/13；breaststroke-pullout ← tech.26/35；breakout ← tech.44；turn-approach ← tech.19/20/23/38；flip ← tech.20/24/38；wall-contact ← tech.21/25/37；wall-rotation ← tech.29/30/31；wall-push-off ← tech.6/18/22）。我把「**沒人對這些跑過解剖命名核對**」誤寫成「**沒有資料**」。**寫一筆 demand 需要三樣東西：①動作長什麼樣子（庫裡已有）②關節動作的正確解剖名（`_taxonomy.yaml` 已登錄、帶解剖來源）③把①對到②的核對。缺的只有 ③，而 ③ 是工作量，不是資料相依。** 另：這 13 個 starts-turns registry 相位**全部是 `descriptive`**，跨模型問題在這一區完全不存在。命名核對之所以必要（而不是之所以做不到），是因為它一直抓到反直覺錯誤——仰式上踢是髖**屈曲**、腳尖外八不是踝關節外翻。
   - **錯誤 2：把 `free.early-recovery`／`free.late-recovery` 放進「可以直接寫」——錯。** 這兩個在 registry 是 **`race-club-6phase`**，而 FR-23～27 是 descriptive 切法的移臂裁決；把它們對過去正是 BK-26 明文禁止的跨模型換算。兩者移入 (C)。

   修正後分佈：**(A) 13 ／ (B) 13 ／ (C) 12**，合計 38。

   **(A) 裁決已完成、只差撰寫 — 13 個 ✅ 全數完成（2026-09-03）**（相位名與裁決檔前綴直接對得上，性質同 Step 22，**不必再蒐證**）：

   | 相位 | 裁決條目 | 落地 |
   |---|---|---|
   | free.catch 抓水期 | FR-11, 12, 14 | W9 |
   | breast.arm-outsweep 外划 | BR-04, 05, 07, 08 | W6 |
   | breast.arm-catch 捕水 | BR-09, 10, 11 | W6 |
   | breast.leg-recovery 收腿 | BR-21, 22, 23, 25, 26＋BR-24(B類) | W6 |
   | breast.foot-flip 翻腳期 | BR-27, 28 | W6 |
   | fly.entry 入水 | BF-01, 02, 03, 04＋BF-06(C類) | W7 |
   | fly.arm-outsweep 外划 | BF-07, 08, 10 | W7 |
   | fly.arm-catch 捕水 | BF-11, 12 | W7 |
   | fly.arm-insweep 內划 | BF-13, 14, 16＋BF-15(B類) | W7 |
   | fly.arm-upsweep 上划 | BF-17, 18, 19, 20（裁決檔寫「推水」＝上掃） | W7 |
   | fly.exit 出水 | BF-21 | W7 |
   | udk.streamlined-glide 流線滑行 | ST-02～12＋ST-01(B類) | W8 |
   | udk.up-kick 上踢相 | ST-16, 17, 18 | W8 |

   **(B) 素材已在庫內，只差解剖命名核對 — 13 個**（**不必找新來源、不必再蒐證**；核對是工作量不是資料相依）：
   - **starts-turns 11 個**：set-position／takeoff／flight／entry／breaststroke-pullout／breakout／turn-approach／flip／wall-contact／wall-rotation／wall-push-off。素材＝`canonical/instructional/technical-analysis.yaml` 的 48 筆 starts-turns 條目（逐相位對映見上方更正欄）。registry 全為 `descriptive`，無跨模型障礙。
   - `udk.breakout` 出水划手：tech.44。
   - `fly.entry-pause` 入水停頓：~~BF-01～04 的入水段敘述已含停頓描述~~ **← 錯，見上方更正欄的「錯誤 2」。素材是 `fly.tech.21`。**
   - **核對方法（強制）**：每個相位先做「**池畔可見方向**／**解剖學動作**」兩欄對照，再寫 demand。這正是 BK-30 的根因（編碼在 `udk.tech.30`）——仰式上踢在池畔看是「往上」，解剖上是髖**屈曲**；蛙式腳尖外八在池畔看像「踝外翻」，實際是髖外旋＋膝軸旋＋距下旋前＋跗橫關節的向量和。**兩欄不一致而未標明，一律退件。**

   **(C) 真正卡住 — 12 個**（卡的**不是解剖也不是動作長相**，是分期定義或裁決粒度）：
   - **C1 該分期模型自己的相位邊界定義缺席 — 6 個**：`free.lift` 升力相、`free.rear-quadrant-propulsion` 後象限推進、`free.release` 釋放相、`free.early-recovery` 早期回臂、`free.late-recovery` 晚期回臂（五者屬 `race-club-6phase`）、`free.push` 推水相（屬 `kudo-power-phase`）。**實測 registry：`race-club-6phase` 與 `kudo-power-phase` 的條目全部沒有 `definition`**——整個 registry 只有 `free.early-pull-through` 帶邊界定義（出自 `src.pmc3438875`）。素材（FR-15, 18～27）是 descriptive 切法，搬過去＝BK-26 禁止的跨模型換算。**要解的是去找這兩套模型自己的相位邊界定義，不是找解剖。**
   - **C2 裁決把相鄰相位併成一段 — 4 個**：`breast.leg-outsweep`（BR-31～34 併成單一「蹬夾」）、`udk.kick-initiation`／`udk.terminal-down-kick`／`udk.down-to-up-transition`（ST-13, 14, 15 只有一個合併的「下踢」）。拆不拆是裁決題，不是撰寫題。
   - **C3 跨 stroke 借用是獨立決策 — 1 個**：`starts-turns.underwater-dolphin-kick`，內容等同 udk 的 ST-13～18，但那是另一個 stroke 的裁決。
   - **C4 庫內確實沒有 — 1 個**：`fly.breathing-window` 呼吸視窗。
   - `gap.free.up-kick` 另計（分母裡連 `free.up-kick` 相位都沒有），維持記錄在分母的 `known_gaps`，**不在 canonical 造記錄**。

   **✅ (A) 13 個已於 2026-09-03 全數落地**：W6 蛙式 4、W7 蝶式 6、W8 UDK 2、W9 自由式 1。四份派工規格保留在 `plans/W6_`～`plans/W9_`，是 (B) 組派工的格式範本（硬性前置條件／執行指令／git 禁令／檔案範圍／負面清單／釘死欄位／六條硬規則／回報格式八段式）。

   **⚠ 上方 (B)／(C) 的分組已被 2026-09-03 的兩欄核對修正**：(B) 13 → **10 個可派工**，`flip`／`wall-rotation` 移 (C)、`breaststroke-pullout` 移新開的 (D)「素材缺關節層」；`fly.entry-pause` 已於 2026-09-03 驗證留在 (B)。(C) 12 → 14。**以「下一步建議」第 0 項與 `plans/B組_池畔可見方向與解剖學動作兩欄核對.md` 為準。** 另更正兩處對映錯誤：`wall-push-off` 的素材應補 `tech.47`／`tech.48`（全庫 starts-turns 唯二的 `category: joint`，且 `tech.48` 是庫內唯一一筆已自己做完兩欄核對的條目）；`breakout ← tech.44` 的實際 id 是 `starts-turns.tech.44`，**全庫沒有 `udk.tech.44`**。

   不得由任何執行者對 (C)／(D) 自行補內容，也不得跳過兩欄核對直接寫。
2. **✅ 已決策（2026-09-03）：四段式相位鍵（`fernandes-2022-sweep`）本輪不登錄，改列「條件式候選」。** 討論全文在 `plans/討論_仰式四段式相位鍵.md`（codex 產出，主 session 已抽驗其可查宣稱）。

   ⚠ **順帶更正本項先前寫的「11 條 BK 裁決」——錯，實際是 12 個 ID**：BK-01/02/03（出水）＋BK-11（前伸）＋BK-12/13/14/18/19/20/22（四掃語言 7 條）＋BK-27（軀幹），見 `plans/W5_仰式覆蓋派工規格.md:85-92`。這個數字錯會連帶算錯覆蓋分子，因為**主張數不等於相位數**：這 12 個 ID 最多只落在 6 個內容位置（出水／前伸／第一下掃／第一上掃／第二下掃／全週期軀幹）。

   **不登錄的理由**（不是四段式有錯，是這批內容不同質）：
   - **同名不同切點**。原始素材出自 enjoy-swimming.com 的**八段式**，Fernandes 2022 是**四 sweep＋recovery 的影格事件定義**，兩者至少兩處直接對不上：八段式把「肘逐漸屈曲」放第一下掃，Fernandes 把「開始屈肘」當**第一上掃的起點**；八段式第二上掃是手臂移向髖部，Fernandes 的第二上掃**從手已停在大腿旁開始**。直接搬名字正是 BK-26 禁止的跨模型換算。
   - **12 個 ID 至少需要三類承載**：出水／前伸是**邊界事件**，四掃是**水下路徑相位**，BK-27 是**全週期特徵**。登錄一套手臂分期接不住其中兩類。
   - **兩條另有相位以外的問題**：BK-14 的缺陷是「由掌心朝向反推前臂旋前」（缺分節量測，給了相位鍵也不能寫）；BK-27 混了「整體 body roll」與「脊椎節間旋轉」兩種量，現有仰式研究量的是肩線／髖線／整體 roll，不是節間旋轉。
   - **版型還接不住**。`vortex-movement.html:342-364` 目前只按泳式分組、卡片上只掛一個模型小標籤，沒有說明各模型的切點與「不可串成一條時間線」。自由式已經出現這個問題：線上六張卡橫跨 descriptive／race-club-6phase／kudo-power-phase 三套，讀者最自然的誤讀是把 `front-quadrant-propulsion`→`early-pull-through`→`pull` 讀成同一條時間線的先後三段。仰式再疊一套會放大。
   - 備選來源強度也不足：`src.enjoy-swimming-com` 在 `_sources.yaml:961` 仍是 `verification_status: unverified`。

   **解除條件（六項須同時成立才登錄）**：① 每筆按 Fernandes 影格邊界**重新抽取**而非同名搬運；② 逐筆分開標示「研究量到什麼／解剖書只支持什麼／專案推論什麼」；③ BK-13 這類**邊界事件**寫成邊界，不壓成整段屬性；④ BK-14 取得前臂分節量測後才寫；⑤ 版型已能**按模型分區**並明寫「不同視角、不可拼成共同時間線」；⑥ 覆蓋率由 canonical 相位全集自動算出，線上與本機不再各自手寫。

   **代價（明白記著）**：7 條 sweep 解剖主張暫不進網站；且**「仰式 7/7」不得再單獨讀成「仰式已完成」，正確說法是「descriptive 七相 7/7」**。

   **覆蓋率計數規則（本次一併定死）**：計數單位是唯一的 `(stroke, phase, phase_model)` 三元組。分母＝已登錄的全部三元組，分子＝其中至少有一筆 `published` demand 者。同一相位三筆 demand 仍只算 1；**同名相位跨模型不得互抵**（descriptive 的 `push` 不能替 Fernandes 的 `second-up-sweep` 算已覆蓋）。新增模型造成比率暫降是「研究範圍擴大」，不是內容退步，**不得靠少登錄空白相位維持好看比例**。
3. **✅ 已完成（2026-09-02，commit `78a0019`）：`KNOWLEDGE_MAP.md` 補上動作圖譜章節**。`build_knowledge_map.py` 新增 `extract_movement`（四個 movement 檔共用，各檔欄位不同故只取交集欄位）與 `movement_coverage`。**覆蓋率的分母刻意取 `canonical/_taxonomy.yaml#movement_phase_registry` 而非 `plans/movement_coverage_denominator.yaml`**——規劃檔第 10 行自己寫明「兩邊相位集合若分歧，以登錄表為準」，且它缺 `free.early-pull-through`。這個設計選擇第一次跑就抓到我先前算錯的 20/58。往後改分母只改登錄表，規劃檔不再是覆蓋率真相源。
4. **`_sources.yaml` 的同作者同年來源要先查全文標題再引用**：spine-neck 這批就踩到一次（Gonjo 2021 兩篇）。新增來源前先用 `id` 去 `_sources.yaml` 撈現有條目的 `identifier`／`notes` 對照 DOI 或 PMID，不要憑 slug 名字認人。
5. **寫作紀律（W4 起累積，Step 22 再加一條）**：① 數值一律只進 `measurement_conditions`，`public` 敘述維持定性；② 「沒有／零」的絕對運動學宣稱不進 canonical，改寫成「非主要機制」＋條件；③ 兩套教材命名系統（SoSF vs FoFS）並列即可，過不了根因 8 三問就不得寫成學界分歧，引用一律綁 `phase_model`；④ **來源的數字若出自教學模型而非量測，就整條不寫數字**，不得為了讓 W019 過閘而編造六欄 `measurement_conditions`——過閘不是目的，`measurement_conditions` 存在的意義是承載真實量測條件。
6. **⚠ 更正本檔先前的「不必再動 my-site」**：版型的**條目區**確實全 range 資料生成，但**覆蓋率那句是寫死的**——`layouts/vortex/vortex-movement.html:217` 硬編「13 / 58 … 仰式 0/7」。Step 22 先改成 20/58（分母錯），2026-09-02 更正為 21/59，2026-09-03 W6–W9 落地後再更正為 **34 / 59（仰式 7/7、蝶式 9/11、蛙式 8/9、自由式 6/12、水下海豚腿 3/7、起跳轉身 1/13）**（my-site commit `a8fa6d0`，已 curl 驗證線上）。**結論修正為：新增 movement 條目後，條目區不必動，但覆蓋率句必須同步手改**，否則頁面會用舊數字否認剛上線的內容。長期解是讓 sync 產出覆蓋率再由版型 range；分母已可機器讀（`_taxonomy.yaml#movement_phase_registry`，`build_knowledge_map.py:movement_coverage` 就是這樣算的），缺的只是讓 `sync_vortex.py` 把它一併輸出。
   - **⚠ 同時更正「push 後要自己跑 sync_vortex.py」**：**內容同步已全自動**——每個動到 `canonical/**` 的 Vortex commit 都會觸發 `notify-mysite` → cortex 側 `sync-from-vortex.yml` 自動跑 sync 並 commit（W6–W9 四筆各對到一個 `sync(vortex): update from TheVortexProject@<sha>` commit）。2026-09-03 我在本機又跑了一次 `sync_vortex.py` 並 commit，產出與 CI 逐字相同，結果是 push 被 `fetch first` 打回、得撤掉重複 commit 再 ff。**正確流程：Vortex push 完先 `git fetch origin hugo-source` 看 CI 是否已同步；本機只提交版型那一行手改**，不要重跑 sync。
7. **後續文案驗收仍盯列舉式語氣**：`published` 不代表主張確定。任何新增的 overview／區段說明出現「誰主導／各出多少力」「找出限制你的那塊肌肉」「該練到幾度」任一類斷言即退件——記錄本身刻意避開的話，不能被版型文案加回去。
8. **swim-coach 本階段只做相容性測試**：不加 FTS parser、不更新 vendor pin 或課表規則；未來若要消費 movement 另開計畫。
9. **派工紀律（Step 20＋22 實付代價）**：① shotclock 排定的 codex 派工，prompt／規格內容一旦變動就必須 cancel 重排；② **派工規格開頭必須明文禁用 `plan-check` 及任何「等使用者確認」型技能**——codex 會自動載入該技能並停在計畫階段、零檔案異動卻 exit 0，光寫「不要輸出計畫」壓不過技能層指令。

---

## 上一階段狀態（2026-08-18）

### ✅ 關節內容可找性修復——新增 `joint` 分類 + `also_strokes` 跨式共用欄位

**問題**：13 條關節校正條目寫進 canonical 後，使用者在網站上「完全找不到」。根因是它們被分散掛在 6 個既有 category（stroke-cycle / hardware / kick / rotation / head / streamline）底下，各式頁的篩選 chip 沒有任何一個能把它們聚起來。

**修法一：`joint` 分類**。`_taxonomy.yaml` 登錄 `joint`（scope: instructional, count: 13），`technical-analysis.yaml` 的 categories 區塊在 `hardware` 後插入 `{key: joint, name_zh: 關節命名與解剖校正}`，13 條全部改掛。順帶修正 6 個因搬離而失準的 count（kick 87→84、stroke-cycle 41→39、head 21→20、hardware 16→12、rotation 15→14、streamline 15→14）。各式頁的 chip 是從該式實際出現的分類自動生成的，所以不需改版型就會冒出「關節命名與解剖校正」按鈕。

**修法二：`also_strokes` 欄位**。使用者問「為什麼自由式 6 個、仰式只有 1 個」——查裁決檔後確認那不是內容不均，是**去重的副作用**：21 條裁決為「修正」的主張裡有大量同源條目（例：BK-08 的根因行明寫「結構性缺陷，與 BK-04 同源」），落 canonical 時採「先裁決的泳式先落地」，所以 5 條其實是四式通用的規則，卻只掛在自由式名下。新增 `also_strokes` 讓一張卡宣告它在哪些別式同樣成立——**一份內容、一個 ID、多式顯示**，不是複製卡片。已掛 5 條：

| 卡片 | 主題 | also_strokes |
|---|---|---|
| free.tech.36 | 肩上舉平面缺漏 + 外旋必然伴隨 | back, breast, fly |
| free.tech.37 | 手掌朝向不能反推前臂旋前旋後 | back, breast, fly |
| free.tech.38 | 踝無內外旋，三維擺動在距下／橫跗 | back, breast, fly, udk |
| free.tech.39 | body roll 幾乎不來自腰椎 | back |
| free.tech.41 | 「膝蓋鎖死」與教科書 knee locking 相反 | back, breast, fly, udk |

各式頁關節卡數量：自由式 6、仰式 6、蛙式 6、蝶式 5、水下蝶腳 3、起跳轉身 2（改前是 6 / 1 / 2 / 1 / 1 / 2）。跨式卡在 summary 掛「跨式通則」標籤，讓讀者知道那不是本式專屬。

**驗證器同步**：`tools/validate.py` 的 E004 原本只檢查 string 欄位，list 欄位一律放行。已補 `also_strokes` 逐值檢查——非 list、含未登錄泳式、或自列本式（會讓該頁畫出兩張同樣的卡）三種情況都報 ERROR。負向測試通過（注入 `[back, free, bogus]` → 抓到 2 個 ERROR）。

**下游**：`my-site/tools/sync_vortex.py` 的白名單加 `also_strokes` 直通；`layouts/vortex/vortex-stroke.html` 的 `$techs` 從單一 `where` 改成手動 range 累積（Hugo 的 `where` 表達不了「stroke 相符 **或** also_strokes 含本式」）。

### ✅ 關節章節開頂層入口——**分類做對了但入口沒開，使用者還是找不到**

上一項做完後使用者回報「網頁上還是找不到入口」。查全站側欄（`my-site/layouts/partials/vortex/sidebar.html`，每頁常駐）確認：11 個主題入口裡「呼吸」「傷害」都在，就是沒有「關節」。13 條被放在第三層——泳式頁 → 往下滾到「深入機制」面板 → 點 chip → 展開卡片。**不先知道這章存在的人，不會點進任一泳式頁去翻。**

根因是我把使用者那句「可以在各式裡呈現」當成唯一擺放位置，只解了「在各式裡怎麼擺」，沒解「怎麼知道它存在」。呼吸章是現成反例：它既是側欄頂層入口，內容也在各式頁被引用，兩件事不衝突。

**canonical 側新增兩個欄位**：

- `joint_region`（受控詞彙，登錄於 `_taxonomy.yaml`）：`shoulder-arm` 4 / `hip-knee` 4 / `spine-neck` 3 / `ankle-foot` 2。**關節校正條目的第一軸是解剖部位不是泳式**——讀者問的是「肩怎麼命名」而不是「自由式的肩怎麼命名」。標籤真相源是 `technical-analysis.yaml` 自己的 `joint_regions` 區塊（同 `categories` 慣例，不放 taxonomy）。驗證器把 `joint_region` 加進 E004 的欄位組，負向測試通過（注入 `bogus-region` 有抓到）。
- `nav_zh`（沿用 psychology.yaml 既有慣例）：13 條各給 4–7 字短標籤。**沒有這個欄位左欄與分組卡會塞滿整句標題變文字牆**——這章的 title 是完整論斷句（40+ 字），不像傷害條目的 `zh` 是短名。

**my-site 側**：新增 `content/vortex/joints/` + `layouts/vortex/vortex-joints.html` + `static/css/vortex-joints.css`，側欄「內容 · 從地基到表面」加一條「節 骨關節動作 · 命名校正」（排在呼吸與傷害之間）。頁面是文件式全展開（不收合），按部位分四組，每條標它適用哪些泳式並連回各式頁。各式頁的「深入機制」面板反向加一行指路到本章。CSS 走獨立 `vx-jt-*` 前綴自足檔，不 import `vortex-injuries.css`（那份檔名綁傷害頁，跨頁引用會讓歸屬變模糊）。

### ✅ 傷害條目來源健檢 第 3 批（13/13）——**34/34 全部走完；本批抓到「引用不存在的權威」與「歸屬顛倒」**

完整報告見 `reports/injury_source_audit_batch3_2026-08-18.md`。

**進度**：34 個非 verified 的 source_id 全部處置完畢（第 1 批 12、第 2 批 9、第 3 批 13）。本批 10 個升級 verified、4 個解除引用、1 個新增（Trikha 2022 NCAA D1 泳者 641 人研究）。

#### 本批新增的四種錯誤型態

1. **引用不存在的權威**：`iron-deficiency-swimmer` 掛「IOC 共識聲明 — Iron in sport」——**IOC 從未發表過以鐵為主題的共識聲明**。已解除。移除它一個字的內容都沒少，只是拿掉了「有 IOC 背書」的假象；連帶該條目 11–41%／50%／20→40 mg 三個數字現在只剩一份敘事綜述可掛，全降為待查。
2. **歸屬顛倒**：`drowning` 寫「WHO 2024：約 274,200 人（另估 ~30 萬）」——**方向反了，30 萬才是 WHO 的數字，274,200 屬 GBD／IHME**。純機器檢查抓不到：source_id 存在、URL 可驗、數字也真的存在於文獻中，只是屬於另一個機構。
3. **重複登錄（三組）**：Mountjoy IOC 共識 ×2、Vasiliadis 應力性骨折回顧 ×2、Belilos 高中傷害監測 ×2（第三組是我自己在第 2 批誤建的，已刪除並在存活 id 記下更正）。危害在來源反向索引——**一份文獻顯示成兩份獨立支撐**。
4. **族群張冠李戴**：`starting-block-impact` 把 Helmich 2024 的 Para 個案寫成「視障選手」，實為**肢體缺損**組別，且是 **n=1 個案報告**，卻被寫進 `population_notes.ability.para` 當族群風險——族群錯、樣本量隱去、個案放大成族群，三重失真。

#### 被移出流行率欄的 7 個無來源數字

這些數字原本掛在**真實且已驗證**的來源之下，但該來源的摘要並未報出它們：腦震盪 31.7%、女性佔 MDI 35.7%、喙肱距每 mm +20%、游泳三聯症 41%、踝部佔傷害 1%、外耳炎 5 倍風險、「肘佔比低」。全部改列 `flags.pending_verification`。

#### W008 上升到 18 筆是正確結果

孤兒來源代表「這份登錄不再有任何條目依賴它」。把查無實據的引用解除之後本來就會多出孤兒；**反過來把它們硬升級成 verified 才會讓警告消失，那是造假**。

---

### ✅ 傷害條目來源健檢 第 2 批（佔位字串 8/8 全部完成）——**佔位符背後有真文獻，而且掛在上面的數字幾乎全錯**

完整報告見 `reports/injury_source_audit_batch2_2026-08-17.md`。

**切入點**：8 個 source_id 的顯示字串本身就寫著「待查」「待補 PMID」「待 WebFetch 核實」——它們從一開始就不是引用，是佔位符。第 1 批預期的處置是「解除引用、撤掉依附的數字」，**實際比預期好一級：其中幾個佔位符背後是有真文獻的，只是從來沒人去找**。所以動作變成「查到真文獻 → 對照 → 發現數字錯了 → 改成對的」。

| 條目 | 問題 | 更正 |
|---|---|---|
| `poolside-slip-fall` | 髖骨折一年死亡率寫 **20–30%** | 台灣資料 **14–17%**（Wang 2013 n=143,595：18.10%→13.98%；Lee 2017 n=5,442：16.8%），西方 20%+ 不可直接套台灣讀者 |
| `poolside-slip-fall` | 摩擦係數門檻掛 **ASTM F2508** | **張冠李戴**：F2508 只規範摩擦計如何校驗，**不訂任何門檻值**；0.60／0.40 分級出自 **ANSI/NFSI B101.1**（且是**濕態** SCOF） |
| `sipe` | 發生率佔位未填 | 不存在單一數字：一般賽事 **0.44%**（Hardstedt 2021 n=47,573）vs 海豹儲訓 **5.0%**（Volk 2021），差逾十倍；**女性 0.75% vs 男性 0.09%，OR 8.59** |
| `open-water-marine-biological-hazards` | 壞死性筋膜炎死亡率寫 **>20%** | **方向相反的錯誤——低估**：Chuang 2019（12 篇／1,157 人）有肝病 **53.9%** vs 無肝病 **16.1%**，RR 2.61 |

#### 本批最重要的兩件事

1. **錯誤方向不是固定的。** 第 1 批是灌水（VO₂max 4.7% 寫成 10–11%）與反寫（陰性結果寫成「受影響顯著」），本批同時出現灌水（髖骨折死亡率）、張冠李戴（ASTM）、**與低估**（創傷弧菌對肝病族群）。**判準不是「有沒有誇大」，是「這個數字是不是來源報的那個數字」。**
2. **`verified` 不等於「能支撐掛在它下面的話」——來源—宣稱不匹配是獨立的錯誤類別。** `src.pmc8147101` 是 verified、PMID／PMCID／DOI 齊全、書目完全正確，但它是**環境分離株的微生物學研究**，結構上就沒有任何臨床預後數據，卻被拿來承載死亡率。已為本批新增的每個來源都寫入 `使用邊界` 區塊。

其餘更正：`sipe` 的 `fatal_acute: true` **保留但改寫依據**——Spencer 2018 明講「找不到任何報告 SIPE 死亡的研究」，該標記現在寫明是基於機制致命潛勢與急症處置需求，不是死亡率數據；水母急救的「43–45°C」撤除（Cochrane 2023 對所有處置皆給 very low certainty，並明言水溫／時長／水種不清楚）；「箱型水母用醋為共識」降級為體外實驗與地區指引推論；台灣鉤端螺旋體補 Tsai 2020（年發生率 **0.4/100,000**，但確診者風險輪廓是**職業性與洪災暴露，不是娛樂性游泳**）。

`groin-adductor-strain` 是本輪健檢**第一個完全乾淨的條目**：Grote 2004 的六個統計數字與摘要逐字相符，無需更正（已補齊書目 Am J Sports Med 32(1):104-8）。

#### 最後四個「暴險低」的佔位符，結果三個都有真文獻

原判定為「無硬數字、只需解除引用」，實際只有一個真的只需解除：

- **`src.clinical-coach-report-no-epidemiology` 根本不是來源，是「沒有來源」這件事的描述**（顯示字串就寫著「臨床/教練回報(無系統性流行病學研究)」），卻被登錄成 `source_id` 掛著。這是**類型錯誤**，比佔位符更難察覺。該條目其實有資料：Belilos 2023（563 件／2,171,260 人次暴露）與 Wolf 2009 都把**肩列第一（48.6%）**、兩份都未單列肘部——「肘佔比低」有支撐但屬推論，`evidence_grade` 維持 C。
- **「美軍／海軍閉氣訓練安全準則」查證後不存在**——本批唯一真正查無下落者；原掛其下的預防建議改由實務層承擔，不再偽裝成軍方文件。
- **順手抓到術語錯誤**：StatPearls NBK554620 明載，美國紅十字會、YMCA 與 USA Swimming 已把 SWB 改稱 **hypoxic blackout**（「淺水」有誤導性）。另補澳洲驗屍官資料（Lippmann 2023，91 例）並明訂邊界：**海域浮潛／閉氣潛水、只有分子沒有分母，不是泳池 SWB 發生率**。

#### 驗證

`tools/validate.py` → **0 ERROR**（W008 6 → 14、W009 維持 0、W011 維持 64）。孤兒數上升是正確結果：8 個佔位符解除引用後全成孤兒。**新增 14 個 verified 來源，每個都附 `使用邊界` 區塊。**

---

### ✅ 傷害條目來源健檢 第 1 批（12/34）——**2 筆引用查無此文獻，1 個條目整條與其證據衝突**

完整報告見 `reports/injury_source_audit_2026-08-17.md`。

**切入點**：傷害條目引用的 95 個 `source_ids` 中，**34 個 `verification_status` 不是 verified**——這些正被當機器鍵使用卻沒人確認存在。本批處理最易判定的 12 個（6 個 StatPearls + 6 個具名作者期刊文獻）。

**檢索**：期刊走 NCBI E-utilities（esearch → esummary → efetch）；StatPearls 直接取 Bookshelf 頁面讀 `<title>` 與 meta。判定原則：**期刊、年份、主題、文獻類型四項同時相符才算同一篇，一項不符即記為無法定位，不以近似文獻頂替**。

| 結果 | 數量 | 內容 |
|---|---|---|
| ✅ 直接升 verified | 7 | 6 個 StatPearls 章節（補作者 + accession + URL）、Brannigan 2009（PMID 19364182） |
| ⚠️ 更正後 verified | 3 | Tipton 2003（**單一作者，原記的 et al. 共同作者不存在**，且為 Lancet supplement 兩頁短文）、Sim 2019（**敘事綜述**非原始研究）、Elliott-Sale 2020（**期刊記錯**：Sports Med 非 Br J Sports Med） |
| ❌ 查無此文獻 | 2 | `src.akkurt-2017`、`src.bushman-2006` |

#### 本批最嚴重：`oral-contraceptives-performance` 整條與其證據牴觸

追 `src.bushman-2006` 時找到 VO₂max 數字的真正出處是 **Lebrun 2003（Br J Sports Med, PMID 12893716）**，取得摘要後對出四處錯誤：

| 舊稿 | 一手文獻 |
|---|---|
| VO₂max 降 **10–11%**（範圍 6–15%） | 降 **4.7%**（安慰劑 +1.5%），**n = 14** |
| 「400m 以上耐力項目**受影響顯著**」 | 同研究直接測有氧耐力**無顯著變化**；無氧、肌力、通氣、心率、血比容亦全無差異 |
| 「三相型 > 單相型 > 低劑量」排序標 grade B | 只測了三相型一種配方，無跨配方對照 |
| prevention 建議耐力選手改用低劑量或非荷爾蒙避孕 | Elliott-Sale 2020（42 篇/590 人）：群體效果**極可能 trivial**，**證據不足以支持通則性建議** |

「6–15%」疑似誤讀原文「兩名受試者下降 4 與 9 **ml/kg/min**」（絕對值）為百分比。另撤除使用率「30–50%」與「停用後 2–3 個月回升」兩處無來源數字。

**這與 C 類批次是同一種錯誤型態**：不是誇大，是把一手文獻的結論反過來寫，而且句子帶著引用、讀起來精確。

#### 數字使用紀律（已寫入 `_sources.yaml` notes）

- 引用 **4.7%** 必須同句寫 **n = 14**，且必須併陳同研究的陰性結果（耐力/無氧/肌力皆無差異）
- Elliott-Sale 2020 只能談**表現影響**，不能談**使用率**
- Sim 2019 寫「綜述指出」不寫「研究發現」；Tipton 2003 不寫「Tipton 等人的研究發現」

#### 驗證

`tools/validate.py` → **0 ERROR**（W008 4 → 6，W011 維持 64）。W008 +2 是正確結果：兩筆查無此文獻的引用解除後成為孤兒。**不會為了消掉這兩個 WARN 去補假引用，也不會為了避免孤兒而把假引用留在條目上。**

---

### ✅ C 類高風險傷害宣稱（⚠︎⚠︎ 5 條）全部追到一手文獻——**3 條機制記反，2 條方向相反**

這是原本擋住「刪除原始筆記」的最後一塊石頭，現已解除。裁決見 `plans/關節主張裁決_C類傷害宣稱.md`。

**查證方式**：PubMed WebFetch 被 cookie 通知擋掉，改走 NCBI E-utilities（`efetch.fcgi?db=pubmed&rettype=abstract`）以 curl 取得。**五篇全部只取得摘要層級，未取全文**——這是本批所有結論的效力上限。

#### 核心發現：原文不是誇大，是把文獻講的事情記反了

| 條目 | 原文寫 | 文獻實際寫 |
|---|---|---|
| BR-44/45 | 內掃期、肩**內旋內收**、力矩過大 | 拉手**起始期**、肩**伸展併外旋**、無力學量測 |
| BF-06 | 入水＝上舉＋水平內收＋**內旋**的夾擠位置 | 入水＝外展、伸展、**外旋** |
| BR-47 | **柔軟度不足**引發蛙式膝 | 柔軟度未被列為區辨因子；Cybex 肌力測試無統計差異 |

**兩次都把肩寫成內旋，一手文獻兩次都寫外旋。**推測成因：「內旋＝危險位置」在自由式抓水—早期推水確實成立，被當成過頭泳式通則無差別外推到蛙式拉手與蝶式入水。這類錯誤有來源、讀起來精確、又與常識相符，**唯一抓得出來的方法是逐條追到原始摘要逐字比對**。

#### 順手抓到的 canonical 既有錯誤（本批最大意外收穫）

1. **`breaststrokers-knee` 的風險因子方向錯誤**——草稿寫「髖**外旋**活動度不足」，Rovere & Nichols 1985 實際觀察到的是頻繁膝痛者**髖內旋**活動度較低。已更正。
2. **`swimmers-shoulder` 把自由式機制外推到蝶式**——`stroke_phase` 寫「自由式/蝶式抓水—早期推水（外展+內旋通過喙肩弓）」，但其引用的 StatPearls NBK470589 **全篇只處理自由式**。已分離兩式並改依 Pink 1993。
3. **`src.rovere-nichols` 從「記憶式引用」升級為已驗證**——原登錄為「作者/年份/期刊待查」、flags 明寫「引用為記憶」，經 PubMed 查證確為真實文獻（PMID 3985267），已補齊完整書目。

#### 數字使用紀律（已寫進 `_sources.yaml` 的 notes，機器可讀層防線）

- **73% 必須與 48% 成對出現**（蛙式專項 vs 非蛙式專項膝痛盛行率），差距是 73 vs 48 不是有 vs 無
- **37°–42° 髖外展角不是實證閾值**——同研究的運動學影片分析未達統計顯著，引用時必須同句附上陰性結果
- **兩篇 n=1 病例報告**（Vasiliadis 2019、Cheng 2022）不得支持任何發生率或風險宣稱

#### canonical 落地

| 位置 | 動作 |
|---|---|
| `canonical/_sources.yaml` | 新增 `src.vizsolyi-1987`、`src.vasiliadis-2019`、`src.pink-1993`、`src.cheng-2022-breaststrokers-knee-mri`；升級 `src.rovere-nichols` |
| `canonical/health/drafts/breaststrokers-knee.yaml` | 盛行率佔位填實、風險因子方向更正、時相分歧入 contested、`vintage_warning: true` |
| `canonical/health/drafts/swimmers-shoulder.yaml` | 蝶式與自由式機制分離，補 Pink 1993 |
| `breast.tech.38`（新） | 蛙式肩最脆弱在拉手起始、不在內掃 |
| `fly.tech.38`（新） | 「蝶式入水是夾擠位置」流傳版本與一手量測相反 |
| `fly.tech.27`（擴充） | 前鋸肌與肩胛下肌全程高激活的肌電證據，🔵 → 🟡 |

`injuries.yaml` 已由 `tools/build_injuries.py` 重生（**不可手改該檔**，真相在 `drafts/`）。validator 0 ERROR，W008 孤兒來源 6 → 4。

### ✅ B 類 ROM 8 條（`8c967aa`、`9c65cf8`）

原排給 codex，因配額耗盡改為本地吸收。支持 5／部分支持 3。最重要的一條是 **BR-24**：教科書明講膝屈曲可用 ROM 取決於髖位置，蛙式收腿正好落進「髖近伸直＋膝深屈」的受限組合——**用仰躺屈髖的膝柔軟度測驗判定蛙式收腿能力，方法本身就是錯的**。另判定 body roll 兩條（FR-29、BK-28）的問題不在數字而在量測基準未定義，「仰式比自由式滾得少 5°」在教科書層完全無支撐。

### ✅ 四式關節動作筆記的教科書驗證——**A 類全部完成（五式 136 條）**

第二批次（蛙式／蝶式／超流線）已拆解並全數裁決，A 類驗證工作至此收尾。

| 檔案 | 內容 | commit |
|---|---|---|
| `plans/關節主張清單_蛙式蝶式超流線.md` | 102 條拆解（蛙 47／蝶 36／超流線 19） | `f26e54a` |
| `plans/關節主張裁決_蛙式.md` | 34 條 A 類：支持 23／部分支持 6／修正 5 | `2317d19` |
| `plans/關節主張裁決_蝶式.md` | 26 條 A 類：支持 17／部分支持 8／修正 1 | `8539993` |
| `plans/關節主張裁決_超流線.md` | 16 條 A 類：支持 8／部分支持 5／修正 3 | `8539993` |

**五式總計**：183 條主張，A 類 136 條全部定案（支持 86／部分支持 34／修正 16）；B 類 8 條、C 類 39 條未處理。

**引用查核**：本批抽查 10 處教科書行號，全部逐字相符。第二個裁決代理另主動更正自己 3 處引用錯誤（`028:897` 的肌肉歸屬、`030:760` 的內容、`017:1232` 的過度延伸），可信度良好。

#### 本批最重要的四項發現

1. **BR-28（蛙式翻腳）**——「踝外翻、腳尖朝外」同時命中缺陷 3 與 4，已拆為髖外旋／膝軸旋／距下旋前／橫跗四層並附各自幅度上限。關鍵論證：Nordin `022:307` 描述的距下功能在**非承重**（水中）下反向成立，所以「腳尖朝外」目視完全無法反推任一單一關節。這是全五式解剖爭議最大的單條。
2. **ST-13／ST-16（水下海豚打腿）**——原文未標體位就寫「下踢＝髖屈曲」；仰式轉身後的仰躺體位下方向全部翻轉（同已定案的 BK-30）。**翻轉只發生在髖與軀幹，膝踝命名不變**——不寫明會導致改寫者過度鏡像。
3. **BF-23（蝶式移臂）**——缺陷 2 第三次重演，但結論反直覺：蝶式無軀幹滾轉使上舉平面更接近額狀面，而依 `017:1210` 額狀面上舉比肩胛骨平面**更**強耦合義務性外旋，所以漏標外旋在蝶式後果**比自由式更嚴重**，不是更輕。另判定缺陷 2 與缺陷 3 實為同一欄位紀律問題的兩種症狀。
4. **蛙式專屬硬體邊界**（`028:897`）——深屈膝時股直肌被動張力把髖伸展壓到只剩中立位，自由式與仰式不會遇到。

#### canonical 落地（5 條，`technical-analysis` 214 → 219）

| ID | 標題 | 來源 |
|---|---|---|
| `udk.tech.30` | 水下海豚打腿的關節命名隨體位翻轉 | ST-13／16 |
| `breast.tech.36` | 蛙式翻腳「腳尖朝外」是四關節合成 | BR-28 |
| `breast.tech.37` | 深屈膝時髖伸展被股直肌壓到只剩中立位 | `028:897` |
| `fly.tech.37` | 額狀面上舉更強迫外旋，蝶式漏標後果更重 | BF-23 |
| `starts-turns.tech.47` | 超流線「些微伸展」與 hollow body 互相矛盾 | ST-08 |

全部標 🔵 並掛 `src.neumann-2017`。validator 0 ERROR；KNOWLEDGE_MAP 已重生。

> 落地時抓到自己兩處 cross_ref 引錯（把 `free.tech.39` 當成外旋條、`free.tech.41` 當成踝條，實際分別是 body roll 與 knee locking），已改為 `free.tech.36` 與 `free.tech.38`。**教訓：cross_ref 目標一律 grep 標題確認，不憑 ID 記憶。**

### 當時的下一步建議（已被 2026-08-27 圖譜計畫取代，保留脈絡）

教科書可裁決的範圍（A 類 136 條 + B 類 8 條）已全部收尾，C 類的高風險部分也已解除。剩下的工作性質變了——**從「查教科書」轉為「查游泳文獻」與「回寫呈現層」**。

1. **C 類其餘 34 條**（39 減本批 5 條）：**不得再用兩本解剖教科書**（C 類的定義就是解剖層裁決不了的主張）。本批已證實這類條目的錯誤型態是「機制記反」而非「誇大」，因此**逐條追一手來源逐字比對是唯一有效的方法，不能靠讀起來合不合理來篩**。查無文獻者明標「待游泳文獻」，不得偽裝成已驗證。

   **來源路徑分兩條（2026-08-18 更正）**——原本此處寫「全部 34 條改用 `resources/books/swimming-kinetic-chain/`」，那是錯的，兩個理由：① 已完成的 5 條 ⚠︎⚠︎ 主張**根本沒用這個資料夾**，是用 NCBI E-utilities 抓 `src.vizsolyi-1987`／`src.vasiliadis-2019`／`src.pink-1993` 三篇裁決的；② 該資料夾 43 篇的關鍵字統計是**蛙式 0、蝶式 0、海豚踢 0、踝 0、body roll 0**，而 34 條裡有 16 條正是蛙式與蝶式。照原路由做只會生出 16 個假的「查無文獻」——那是**蒐集缺口偽裝成文獻缺口**，正是本專案稽核一路在抓的同一類錯誤。

   **再更正（同日稍後）**：上一段把蛙式蝶式全推給 PubMed 也不對——理由（文獻集蛙蝶各 0 篇）成立，但**當時沒查 `resources/books/`**。該處有兩本游泳書，覆蓋率正好補上文獻集缺的每一項：breaststroke（SoSF 21 檔／FoFS 16 檔）、butterfly（28／15）、dolphin（13／17）、ankle（18／11）、plantarflex（7／9）、body roll（17／0）。且含游泳專項角度量測，例如 SoSF Figure 2.7「整個划手週期各時點的平均肘角度，分 sprint 與 distance 兩種配速」。**兩次都是同一個毛病：拿手邊那個資料夾的「查無」當成文獻缺口，沒先把可用來源盤點完。**

   **定案的查找順序（每條主張都照此走，找到即停）：**

   1. `resources/books/Science_of_Swimming_Faster/`（234 檔）＋ `Fundamentals_of_Fast_Swimming/`（34 檔）— 四式全覆蓋，含角度量測
   2. `resources/books/swimming-kinetic-chain/`（43 篇）— 僅自由式／仰式／水下蝶腳有料，**蛙蝶踝 body roll 查無不算證據**
   3. NCBI E-utilities（`esearch` → `esummary` → `efetch`）— 前兩層皆無時才用；`db=books` 無效、`pubmed.ncbi.nlm.nih.gov` 的 WebFetch 被 cookie 頁擋住
   4. 三層皆無 → **數字直接拿掉，保留定性內容**（「髖屈曲 30–45°」→「髖屈曲」）；傷害類走協議 §1b 的解剖推導（標 🔵、禁頻率語言與具名診斷）

   全程適用四軸同一性規則（期刊／年份／主題／文章型態全中才算命中，錯一項就記「找不到」，不得用近似論文頂替）。

2. ~~**既有 canonical 傷害條目的來源健檢**~~ — **34/34 已於 2026-08-18 全部完成**（第 1 批 12、第 2 批 9、第 3 批 13；三份報告見 `reports/injury_source_audit_2026-08-17.md`、`_batch2_2026-08-17.md`、`_batch3_2026-08-18.md`）。

   **三批共同驗證的方法**：不能只判斷「來源存不存在」，必須逐條把數字追回摘要逐字比對——錯誤方向不固定（灌水／反寫／**低估**／張冠李戴／歸屬顛倒），全都不會在「讀起來合不合理」的篩檢中露出來。另外，**`verification_status: verified` 不保證該來源能支撐掛在它下面的宣稱**（`src.pmc8147101` 事件），新增來源一律附 `使用邊界`。

   **接續的下一層工作**（優先序低於第 1 項）：
   - 第 3 批移出流行率欄的 **7 個無來源數字**逐一回追原始文獻，找不到就永久標為文獻空白
   - 全庫約 50 筆 `flags.pending_verification`
   - 48 份 drafts 中的 `references: verified: false` 條目

3. **P5 第二階段（可選）**：把 canonical 的 14 條新發現回寫進 `Instructional/*深度技術分析.md` 對應章節（**改既有檔，不另開新檔**）。canonical 已落地，散文層只是呈現層。

4. **收尾**：第 1 項完成後依 `resources/CLAUDE.md` 刪除 `raw/notes/游泳四式關節動作全拆解(整合版).md` 原檔。

**維持誠實的四個缺口**（不要為了消 WARN 去補假引用）：
- `src.nordin-frankel-2012` 仍是孤兒來源——B 類裁決實際用到它，但用法是「反向套用非承重情境」，沒有一條 canonical 條目適合直接掛它
- `src.swimmers-knee-epidemiology-sr`（「游泳膝傷流病系統綜述」）**至今未能定位到實際文獻**，維持 unverified，不得引用其存在
- `src.akkurt-2017`（2026-08-17 新增）——PubMed 查無，已解除引用成為孤兒；依附的「攣縮 30–50%」數字已撤除
- `src.bushman-2006`（2026-08-17 新增）——PubMed 查無，已解除引用成為孤兒；依附的 VO₂max 數字已改依真正出處 Lebrun 2003 並更正為 4.7%
5. **懸而未決**：`_sources.yaml` 的 Nordin 目前仍是孤兒來源（W008）。136 條 A 類全是關節命名問題，Neumann 單獨即可裁決，本批僅蛙式 BR-28 實際引用到 Nordin 但寫在 plans/ 而非 canonical/，而 validator 不掃 `plans/`。**這是誠實狀態，不要為了消 W008 去補一個假引用。**

---

## 上一階段狀態（2026-08-16 晚）

### 四式關節動作筆記的教科書驗證（**P2 自由式＋仰式已完成**）

承接下方 P1 成果（協議、主張清單、來源登錄），本次把 A 類全數裁決完畢。

| 檔案 | 內容 | commit |
|---|---|---|
| `plans/關節主張裁決_自由式.md` | 自由式 A 類 30 條 | `28821da` |
| `plans/關節主張裁決_仰式.md` | 仰式 A 類 26 條（另 4 條先前已定案於主張清單） | `723987d` |

**A 類 60 條全部裁決完成**，合計：支持 30、部分支持 17、修正 9、無法裁決 0。

**最重要的發現不是個別判錯，是四個結構性缺欄**——同一缺陷跨兩式共命中 12 條，證明不是筆誤而是欄位設計缺失，**治本是補欄位不是修那一格**：

| 缺欄 | 命中 | 次數 |
|---|---|---|
| 池畔可見方向 vs 解剖學動作 | BK-30, BK-33（FR-34 為鏡像對照） | 2 |
| 上舉平面（plane of elevation）＋外旋必填 | FR-11, FR-19, FR-23, BK-04, BK-08 | 5 |
| 手掌空間朝向 vs 前臂關節位置 | FR-14, FR-25, BK-06, BK-14 | 4 |
| 踝的關節分層（距小腿／距下／橫跗） | FR-39 | 1（餘三式踝欄位須複查） |

**「部分支持」17 條全部同一原因**：解剖命名成立，但同格夾帶游泳專屬構念（EVF、鞭動、高肘出水、準備出水、小指先入水、避免塌腰、「放鬆」）。這是協議型 4，**不是判錯**，是教科書答不了——整合時該成分要明標「待游泳文獻」。

**引用驗證**：兩批共抽查 10 處 file:line，全數逐字吻合，無捏造。FR-18 曾被 agent 標為最需人工複核，已調閱 `017_5_Shoulder_Complex.md:1847` 全行確認——Neumann 直接把「肩胛骨下迴旋＋後縮」寫在 "a propulsive swimming stroke" 上，原文表格版命名正確，反而是筆記自我驗證段引的「前伸」有問題。**剩餘待辦不在教科書側**，而在取得該段所引的游泳文獻原文，判定它是體外座標實測（型 4，兩版並存）還是命名主張（型 2，該版為誤）。

**順帶修正**：主張清單的仰式分類統計原為 off-by-one（標 A 29 / C 6，逐條清點實為 A 30 / C 5），已更正，總數 81 不變。

### P5 整合（已完成第一階段：canonical 層）

**先更正一個先前寫錯的判斷**：本檔稍早版本寫「整合進 `Instructional/` 後 W008 隨之歸零」——**錯**。查 `tools/validate.py:1159`，W008 只掃 `canonical/**.yaml` 與 `Drills/*.yaml`，**不掃 `Instructional/*.md`**。要清 W008 必須有 canonical 條目以 `source_ids` 引用該來源。

這個更正改變了 P5 的設計。原本的假設是「把 60 條裁決搬進 Instructional 散文」，但實際看檔後發現兩件事：① `Instructional/*.md` 是主題式散文（自由式 291 行、仰式 295 行），根本沒有關節逐條層，硬塞 60 列表格會破壞文體；② `canonical/instructional/technical-analysis.yaml` 才是從那些散文萃取出的結構層，也是 `source_ids` 實際落地處。

**因此採取的判斷**：canonical 只收裁決中**跨兩式、教科書錨定、且會改變現行教學說法**的發現，不收 60 條「命名正確」的確認。理由是後者只是驗證既有內容沒錯，對 canonical 讀者沒有新增資訊；前者才是這批工作真正產出的知識。

**已寫入 `canonical/instructional/technical-analysis.yaml` 的 7 個新條目**：

| ID | 類別 | 內容 |
|---|---|---|
| `free.tech.36` | stroke-cycle | 「肩由屈曲轉為外展」不是兩個動作，缺的是上舉平面欄位；外旋是必然伴隨（第六運動學原理） |
| `free.tech.37` | stroke-cycle | 手掌空間朝向不能反推前臂旋前／旋後 |
| `free.tech.38` | hardware | 踝無內外旋（單一自由度），足部擺動屬距下／橫跗；全蹠屈是鬆弛位 |
| `free.tech.39` | rotation | body roll 幾乎不來自腰椎（胸椎 25–35°/側，腰椎僅 5–7°）——「從腰發動轉體」不成立 |
| `free.tech.40` | head | 轉頭換氣 50–60% 發生在寰樞關節，是上頸段事件 |
| `free.tech.41` | hardware | 教練說的「膝蓋鎖死」與教科書 screw-home locking 意思相反 |
| `back.tech.30` | kick | 仰式上踢＝髖屈曲；治本是所有泳式下肢改雙欄標注 |

`KNOWLEDGE_MAP.md` 已重生，7 條均已入圖。`validate.py` 0 ERROR、W009 0、**W008 由 4 降為 3**。

**W008 剩下的 1 筆是 `src.nordin-frankel-2012`，這是誠實的狀態不是遺漏**：A 類 60 條全部是關節命名問題，Neumann 就答完了，Nordin 一次都沒用上（它是組織力學書：骨、軟骨、肌腱韌帶、肌肉的負荷行為）。硬湊一個引用只會製造假的來源連結。它會在寫組織負荷相關內容時才被引用。

### 下一步建議（**已被最上方 2026-08-17 段落取代，僅留存脈絡**）

1. ~~P5 第二階段~~、~~餘 3 式拆解裁決~~ — 見最上方最新段落。
2. **B 類 5 條 ROM 查表**：待 codex 恢復（08-21 14:10）發包。**MiniMax 不可用於此**（目前專用於經文 pipeline）。
3. **C 類 16 條**：轉 `resources/books/swimming-kinetic-chain/` 文獻集；查無文獻者明標「待游泳文獻」，不得偽裝成已驗證。

---

## 當前狀態（2026-08-17）

### 已完成——四式關節動作筆記的教科書驗證 P1（協議與主張拆解）

**起點**：`resources/raw/notes/游泳四式關節動作全拆解(整合版).md`（24KB，136 條 bullet）。該筆記自稱「已對照文獻查證」，實際問題有三：① 12 處 `<cite index="N-N">` 是別的 AI session 留下的**無法解析的懸空引用**；② 來源主要是商業教學網站（enjoy-swimming.com、WaterWiseKids、Vasa 等）；③ 存在可直接判錯的內部矛盾。

**關鍵前提（已實測，決定整個做法）**：新登錄的兩本教科書**沒有游泳內容**——Nordin 全書 0 處提及 swimming，Neumann 僅 5 處。所以萃取方式不是「找游泳章節」，而是把它們當**關節層裁決基準**。游泳專屬主張必須另走 `resources/books/swimming-kinetic-chain/` 文獻集。

**本次產出**：

| 檔案 | 內容 |
|---|---|
| `plans/關節主張驗證協議.md` | 主張三分類（A 解剖方向／B ROM 數值／C 游泳專屬）＋ 衝突五型解法 ＋ 來源優先序 ＋ 產物格式 |
| `plans/關節主張清單_自由式仰式.md` | 試點批次 81 條原子主張，已標 A/B/C 與 8 處旗標；仰式打腿 4 條已定案 |
| `canonical/_sources.yaml` | 新增 `src.neumann-2017`、`src.nordin-frankel-2012`（ISBN 均自書內版權頁核出） |

**已定案的實質裁決**（仰式打腿，依 Neumann Ch.12「動作命名一律以解剖位置為基準，不隨身體空間朝向翻轉」）：仰式上踢朝水面＝朝腹側＝**髖屈曲**，原文表格寫「髖伸展」是錯的；但同段備註「與自由式下踢性質相同」是**對的**。根因是結構性缺陷——文件無欄位區分「池畔可見方向」與「解剖學動作」，仰式使兩者翻轉 180°，錯誤必然反覆發生。**治本＝所有泳式下肢段落改雙欄標注**，不是修那一格。

**注意**：`tools/validate.py` 0 ERROR；W008 孤兒來源由 2 增為 4，是預期狀態（來源先登錄、P2 裁決後才會被條目引用），**不是缺陷**。

### 當時的下一步規劃（已被上方最新段落取代，僅留存脈絡）

1. ~~**P2**：A 類 59 條逐條裁決~~ → 已完成（實為 60 條，見最新段落）
2. **P4**：C 類轉 `swimming-kinetic-chain` 文獻集（仍待辦）
3. **P5**：併入既有 `Instructional/` 兩份深度技術分析（仍待辦，已升為首要）
4. **餘 3 式**：待 08-21 7D reset（仍待辦）
5. **B 類 ROM 查表**：待 codex 08-21 14:10（仍待辦）

---

## 當前狀態（2026-08-11）

### 已完成——呼吸升格為獨立章節 `canonical/breathing/`（三條線架構，21 節點）＋ my-site 上站（2026-08-11）

**起點**：`resources/raw/notes/呼吸訓練完全指南.md` 一份外部筆記。查證後不當「一篇新內容」收進 `canonical/health/`，而是判定呼吸原本就散在三個不同層（水感 drill／陸上生理／自律神經），沒有一個地方講清楚它們的分工——所以升格成獨立章節，先立框架再放內容。

**三條線架構**（`framework.yaml` 是這章的組織原理，不是導言）：

- ① **感知線（在水裡）**——按 L0–L2 分級，**內容不在本章**，在 drills 的 FrBr1–FrBr4。本章只負責指路。
- ② **生理線（陸上）**——呼吸肌力量與 CO2 耐受，按負荷（% MIP）分級，跟水感無關。→ `training.yaml`
- ③ **喚醒調節線（陸上）**——用呼吸節律調自律神經，處理賽前緊張／水中恐懼／成人初學焦慮。→ `regulation.yaml`
- `physiology.yaml` 是三條線共用的機制層，各節的「為什麼」都指回這裡。

**章節內非協商的排序規則**：`safety.yaml` 永遠置頂。缺氧昏迷是讀其他任何一節的前提——不先講「不要在水下憋氣」，後面 CO2 耐受、循環過度換氣（Wim Hof）那幾節都會被誤用。此規則同時寫在 `_index.yaml` 與 `safety.yaml` 檔頭，呈現層也照辦（見下）。

**檔案與節點（21 個穩定 ID，全 public，本章無 diagnostic 分層）**：

| 檔案 | 節點數 | 內容 |
|------|-------|------|
| `safety.yaml` | 2 | hypoxic_blackout（禁令＋判例＋教練處置）、hypocapnia_mechanism |
| `framework.yaml` | 3 | overview（三條線）、grading（各線分級軸不同）、boundaries（刻意不收什麼＋兩條總則） |
| `physiology.yaml` | 5 | muscles、neural_control、chemoreceptors、autonomic_coupling、baroreflex_resonance |
| `training.yaml` | 5 | imt、co2_tolerance、buteyko、bolt_test、self_tracking |
| `regulation.yaml` | 6 | principle、physiological_sigh、box_breathing、resonance_breathing、wim_hof、claims_gap |
| `_index.yaml` | — | 21 節點的一句話 gist 目錄，供下游生成導覽（呈現層直接讀它，不另抄一份） |

**查證攔下的實質錯誤**（原筆記照抄會出錯的地方）：

- 「橫膈膜佔吸氣 80%」無可查出處 → 改為一般引用的 70–75%，並補上 Konno & Mead 的姿勢依賴（坐姿胸廓可達 74%），因為泳者是俯臥水平姿勢、兩種量測情境都不是他 → 標為素材缺口。
- 生理性嘆息的機制歸因方向相反：坊間說「嘆息神經元在 preBötC」，實際上發訊端是 RTN/pFRG，preBötC 是收訊端。
- Wim Hof：Kox 2014 的內毒素反應結果不能外推成表現增益，另補期望效應與 Blades 的對照；`safety_zh` 在呈現層被刻意排在 `what_zh` 之前。
- `boundaries` 立了兩條總則：情緒／喚醒改善的證據 ≠ 游泳表現改善的證據；自由潛水是另一個脈絡，結論不互通。

**退役**：舊的 `canonical/health/breathing-training.yaml`（5 節，只有生理線）已刪，`KNOWLEDGE_MAP.md` 改讀新章節；my-site 的 `data/vortex/breathing-training.yaml` 一併 `git rm`。

**驗證鏈**：`tools/validate.py` **0 ERROR／653 WARN**（新增的 W002 111／W011 64 是本章 `source` 顯示字串未遷 `source_ids`、以及 🟠 條目的 observation_basis 覆蓋，屬既有追蹤項不是新缺陷）；`build_knowledge_map.py`、`build_indices.py` 已重生。

**下游 my-site 已同步上站**（repo `Hangsau/cortex`）：`sync_vortex.py` 新增 `sync_breathing()`（目錄式整檔搬運，本章全 public 不剝離）→ `data/breathing/*.yaml`；`vortex-breathing.html` 重寫成 5 面板 21 節點；概念地圖與「查資料」頁的 21 張卡片**都由 `_index.yaml` 生成**，不在 layout 硬編節點名單。

### 進行中——canonical 資料契約升級：S0–S5 完成，S3c 作者年份批次進行中（S6 待續）

**基線**：`python tools/validate.py` **0 ERROR／651 WARN**（E001–E011 全 0、**W009 已歸零**；剩 W002 111、W003 476、W008 1、W011 63）；`python -m unittest discover -s tests -v` **135 tests OK**。

**Atlas L5 drill source 修正（2026-07-29）**

- `src.theres-a-drill-for-that` 已由本機題名頁／版權頁／ISBN 核對為 Cokie Lepinski、Copyright 2011、ISBN 9781456602383，狀態改為 verified；外部零售書目列 2014-04-08，已在 notes 保留版本／平台日期差異。Drill index 與 freestyle 檔頭的 Laurie Sherret 誤標已同步修正。
- 176 個 drill ID、九軸 taxonomy 與操作內容均未改動；125 項書籍基底保持完整。另 51 項補充 drill 使用的 43 個其他 source IDs 目前全為 unverified，來源存在不等於證據已查證。
- Atlas evidence／risk／transfer 採外掛 gate；`failure_signal` 仍是技術／感知失敗，不當作醫療 stop signal。validator 0 ERROR、135 tests 通過。

**S3c 作者＋年份同家族 alias 第二批（2026-07-28）**

- 從 ambiguous queue 優先審核已驗證論文的同作者同年 alias，逐筆以 canonical 正文用途交叉判斷，不只靠姓氏／年份：`src.mccullough-2009-a/b`（踝蹠屈與 flutter-kick 速度）、`src.sanders-1995-a/b`（蝶式 H1 諧波／波動）、`src.welcher-2008-a`（後重心起跳）共 **5/5 確認**，沿用已驗證同篇 metadata 並保留穩定 source ID。
- McCullough 2009 原始摘要核對出新的證據越界：它是 20 名女性競技／休閒泳者的橫斷相關研究，只支持踝蹠屈與 flutter-kick 速度中度相關（r=0.509），未測柔軟度介入、仰／蝶式、跑者背景、倒退力，也未證明柔軟度訓練優於力量訓練。已收窄自由／仰／蝶技術分析、自由式教學誤區與 dryland 踝段落的因果語言。
- `src.mccullough-c` 原掛的「6 週柔軟度介入、p=0.0008／p=0.40」不是 McCullough 2009 可支持的內容；該 evidence 改標 🔴 並明記「原始介入研究待查」，沒有用正確 DOI 洗白錯誤主張。
- **目前 registry：477 筆，verified 102／unverified 375；bibliographic_search lane 58。** 當前分流為 47 ambiguous、10 no-candidate、1 near-year。`reports/source_bibliography_candidates.json` 保留首輪 67 筆不可變 review snapshot；最新剩餘數以 `reports/source_audit.json` 為準。
- 收尾實測：`python tools/audit_sources.py`、`python tools/build_indices.py`、`python tools/validate.py`、完整 unittest 均通過；仍為 **0 ERROR／651 WARN、135 tests OK**。

**S3c 作者＋年份候選搜尋第一批（2026-07-28）**

- 新增 `tools/search_source_bibliography.py`，對 67 筆 `bibliographic_search` lane 只查 Crossref、產生 `reports/source_bibliography_candidates.json`，不直接改 canonical；候選依作者覆蓋、年份差、display 詞彙重疊與 API rank 排序。429／5xx 有限次指數退避後，完整批次 **67/67 完成、0 lookup error**。
- 分流實測：52 `ambiguous_author_year`、10 `no_candidate`、1 `near_year_candidate`、1 `strong_review_candidate`、3 `unique_author_year`。即使唯一作者年份也只列 review candidate，不自動判定 matched；這批證實多數短作者字串無法安全自動寫回。
- 人工回正文脈絡審核四筆候選並以 identifier verifier 重跑，**4/4 matched**：`src.rohr-2004`、`src.sanders-1995-c`、`src.sanders-1995-d`、`src.welcher-2008-b`。原始 `display` 全部保留，權威 metadata／識別碼與差異說明寫入 source block。
- Rohr 2004 審核另攔到正文的實質錯誤：原文把鯨豚研究說成直接比較人類 UDK，並誤述海豚尾鰭運動方向。已改成「水平展開的尾鰭做背腹向拍動」，並明示跨到人類髖－膝－踝鏈是綜合推論，不是該研究的直接結論；certainty 同步降到符合證據邊界。
- **目前 registry：477 筆，verified 97／unverified 380；bibliographic_search lane 67 → 63。** 新增 6 tests，候選搜尋、失敗分流與 retry 契約均覆蓋。

**S3c review queue 收束（2026-07-28）**

- 前批留下的 17 筆（8 `matched_with_correction`／5 mismatch／4 needs-review）已逐筆回正文脈絡查核；另為 IM 轉身主張新增真正對應的 `src.born-2022-im`，合計 **18/18 經 PubMed／PMC／Crossref 重跑為 `matched`**，0 lookup error，全部以 block-surgical apply 寫回。
- 攔截並修正四個明顯錯識別碼：Benjanuvatra 2007（原誤掛 Vantorre 2014 PMCID）、Marinho 2010（原誤掛 bioinformatics PMID）、McCullough 2009（原誤掛跑鞋研究 PMID）、IM 蝶→背（原誤掛 Nicol 的自由式／蝶式 turn paper）。正文 URL、作者字串與 source ID 一併校正；原始 `display` 仍逐字保留作溯源錨點，差異寫入 verified metadata／notes。
- 其餘作者與期卷年誤植（Gonjo→Yamakawa、Hvid→Venckunas & Achramavicius、Takai→Takeda；online year vs issue year）皆按權威 metadata 收束。`src.gonjo-2018` 因錯誤用途被替換後成為唯一 orphan source，故新增 **W008 1**；保留記錄比刪掉錯誤歷史更可追溯。
- **目前 registry：477 筆，verified 93／unverified 384；identifier_dereference lane 已歸零。** 剩餘分流：作者＋年份書目搜尋 67、URL review 12、複合引用 75、內部錨點 73、人工重建 157。

**S3c 第一批：identifier-first 低 token 查證（2026-07-27）**

- 新增 `tools/audit_sources.py`：476 筆分流為 identifier dereference 92、URL-only 12、作者＋年份書目搜尋 67、複合引用 75、內部心理錨點 73、資訊不足需回原文 157；另標出 21 組識別碼碰撞與 176 筆疑似重複。
- 新增 `tools/verify_source_identifiers.py`：只打 PubMed／PMC idconv／Crossref authoritative metadata，先產 review report，**不直接寫 canonical**。92 筆結果：74 fully matched、8 matched 但原作者／年份需校正、5 明顯錯配、4 需人工判讀、1 因 DOI 字串夾帶註記而 lookup failed。
- 新增 `tools/apply_verified_sources.py`：預設 dry-run，只接受 `decision=matched`；以 source block 手術更新，套用前後 assert 所有 ID、display 與未選中條目完全不變。74 筆已寫回 verified。
- `src.mckenzie-2023-a` 的 DOI `10.1111/sms.14454` 另以 PubMed 37515375 + Wiley metadata 人工交叉核對，修正原 identifier 夾帶「（DOI」的轉錄錯誤並標 verified。
- **目前 registry：verified 75／unverified 401。** 這批主要消耗 API 查詢，不逐筆把全文送進模型；新增 17 tests（全專案 129），並對 verified 必填 metadata 做 fail-closed 契約檢查。
- 被攔下的真錯配例：`Benjanuvatra 2007` 的 PMCID 實為 Vantorre 2014 review；`Gonjo 2017 + PMID 28605694` 實為 Yamakawa；`Hvid 2024 + PMC11125574` 實為 Venckunas。未洗白、仍留 review queue。

**S5 四視圖機器索引完成（2026-07-27）**

- 新增 `tools/build_indices.py`，由 promoted canonical + 176 Drills 生成 deterministic JSON；drafts 與 `_` meta 檔不進內容索引，來源／taxonomy 則各讀自己的 canonical registry。
- `indices/content_index.json`：770 個穩定 ID（canonical 594 + Drills 176），含檔案、YAML path、標題、受控 tags、來源與機器關係。
- `indices/tag_reverse_index.json`：7 個 taxonomy field 的反向索引；目前唯一未使用的 taxonomy value 是 `development_stage: fun`（ADM 刻意沒有 FUN cells，屬已知結構空位）。
- `indices/source_reverse_index.json`：476 個已註冊來源及精確使用位置；與內容索引採 nested-entry ownership 邊界，心理 theme 不會誤吃 concept 的 tags／sources。
- `indices/gap_report.json`：高確定性無來源 0、未使用 taxonomy value 1、未連結條目 476；未連結語意刻意與驗證器 W003 完全一致，不把 `cross_ref_ids`／`source_ids` 偷算成內容關係。
- 新增 `tests/test_build_indices.py` 7 tests：巢狀 ownership／來源隔離、四視圖／ID 唯一性、反向索引可解析、gap scanner 活性與 summary、重生 byte-for-byte deterministic。
- **數字釐清**：`_sources.yaml` 的 476 個來源與 W003 的 476 個未連結條目只是同數，並非同一批資料；S3c 查來源識別碼不會自然解掉 W003。

**S3b 批次收尾：102 筆一次寫回（2026-07-27）**

分流實測結果與先前預估的「88 推導 vs 19 複述」**不同**：102 筆裡只有 **11 筆**是真的沒有任何可用來源的獨立主張，其餘 91 筆同 entry 早就有註冊來源，只是 `mechanism`／`physical_reason` 是 `evidence[]` 的**兄弟節點**，繼承規則（只在最近的 `id` 子樹內）拿不到。

| 動作 | 筆數 | 內容 |
|---|---|---|
| 補 `source_ids`（複述同 entry 已註冊的文獻） | 88 | 72 `mechanism` + 16 `physical_reason` |
| 改標 🔵（純物理／解剖推導，無兄弟證據） | 7 | free.tech.11／12／25／28／35、breast.tech.25、starts-turns.tech.45 |
| 改標 🔴（無來源的實證主張，誠實標待查） | 1 | udk.tech.5（核心肌群輪替激活是 EMG 型主張，全庫查無註冊來源） |
| `evidence_from`（綜述句，證據由子條目承擔） | 6 | breast.tech.31、udk.tech.27、starts-turns.tech.40 + psychology 三個 `premise` |
| 順帶降級 certainty | 4 | back.err16 🟢→🟡、breast.err15／starts-turns.err14 🟢→🟠、fly.tech.24 🟢→🟡（唯一來源是 2009 舊文獻或教練實測，原本標綠過頭） |

執行方式：逐行手術腳本（定位 `- id:` → block key → `certainty:`，於其後插入來源鍵），**不做 `yaml.safe_dump` round-trip**——那會摧毀全部註解與折行。套用前先程式驗過「88 筆的來源鍵全在 `_sources.yaml`」與「6 筆 `evidence_from` 的 ID 全解析得到」，零漏。3 個轉 🟠 的條目因帶 `source_ids`（`has_source_info()` 豁免）不會新增 W011。

**S3b 前段（契約 + 驗證器 + 試點）**

1. **證據分層契約落地**（`canonical/_taxonomy.yaml#evidence_contract` + `CLAUDE.md`「證據分層契約」節）。不套單一文獻門檻——那會讓感知層永遠不合格。改成文獻證據（🟢/🟡，需 `source_ids`）與實務證據（🟠，需 `observation_basis` 交代誰觀察／什麼族群／外推邊界，不冒充文獻）兩級並存；`certainty` 逐值寫了 `criterion`，擋「預設標綠」。
2. **W009 誤判 158 筆清除**（270 → 112）。HANDOFF 原本猜「多半是 certainty 標錯」是**錯的**：實測 101 筆是 `references[].citation` 這個 S3a 漏收的來源承載欄位、57 筆是祖先已帶來源的粒度差。驗證器改動：`has_display_source()` 認 `citation`、新增 `iter_blocks_with_source_inheritance()` 做來源沿樹繼承（不跨兄弟條目）。
3. **新增三項檢查**：`W011`（🟠 缺 `observation_basis`，63 筆）、`E010`（診斷型鍵名寫進 `public` 子樹 = 唯一實際洩漏路徑，0 筆）、`E011`（`evidence_from` 的 ID 必須解析得到——它是 W009 的豁免路徑，不驗證就是零成本免罪符，0 筆）。另修一個既存的靜默回報缺口：E008/E009/W010 早有檢查但沒進 `code_meta`，所以從來沒出現在 `reports/validation_report.md`。
4. **10 筆試點分流完成**（W009 112 → 102），驗證分流規則可批次化——批次結果見上表。

**下一步**：作者＋年份 lane 尚餘 **58 筆**。下一批優先審「正文脈絡最完整的重複家族」，建議順序：Nicol 2022 三筆 → Novais 2012 兩筆 → Strzała 2013 三筆；每一家族都先比正文主張再決定是否同篇，不能因同姓同年直接合併。其餘為 47 ambiguous、10 no-candidate、1 near-year；no-candidate 需更廣的權威書目搜尋，near-year 單獨判讀。12 筆 URL review、75 複合引用與 73 內部錨點另案，不與自動查驗混跑。之後進 S6。W002 111 筆可另以 S3a-3 純遷移批次處理。

**同期浮出的新項目（尚未動）**
- **W002 111 筆**：絕大多數是 `canonical/health/injuries.yaml` 的 `references[].citation`——有來源顯示字串但缺 `source_ids`，屬純遷移（S3a-3 候選，可派工）。⚠ `injuries.yaml` 是 build 產物，改動要進 `canonical/health/drafts/*.yaml` 再跑 `python tools/build_injuries.py`。
- **W011 63 筆**：🟠 條目缺 `observation_basis`，屬 S6 範圍。

### 進行中——canonical 資料契約升級（S0 + S1 完成）（2026-07-25）

**S1 已完成（commit a04df0a）**：`canonical/_taxonomy.yaml`（受控詞彙表，照現況反向抽取未歸一）、`canonical/_sources.yaml`（來源註冊表空殼 + 欄位契約）、`tools/validate.py`（8 項檢查，ERROR/WARN 兩級）、`tests/test_validate.py`（13 tests 全通過）、`reports/validation_report.md`。`build_knowledge_map.py` 未修改（它硬寫檔名清單，自然跳過 `_` 前綴檔）。

**驗證器首跑實測（規模：canonical 594 條目 + Drills 176 ID = 全域 770 ID）**

| 代碼 | 筆數 | 意義 |
|---|---|---|
| E001 | 6 | `l-indicators.yaml` 的 `levels[]` 用 `key` 不用 `id` — 需領域判斷是否該有 ID |
| E002 | 0 | ID 無重複 |
| E003 | **108** | 斷鏈。① `links.development_stages` 用短鍵 `l2t`/`t2t`，但 matrix.yaml 是 `dev.*.l2t` 全 ID（約 70）② `health/injuries.yaml` 的 `mechanism_link`/`technical_link`/`perception_link` 是中文自由文字（約 38） |
| E004 | 0 | tag 全合法（反向抽取的自洽性檢查通過，抽取邏輯無 bug） |
| E005 | 0 | 尚無條目引用 sources（空殼） |
| W001 | **61** | `cross_ref` 自由文字 → S4 工作量 |
| W002 | **88** | 🟢/🟡 但無 `source_ids` → S3 工作量 |
| W003 | 473 | 孤兒條目；修完 E003 後應大幅下降，不必單獨處理 |

**⚠ 修正先前盤點的錯誤數字**（S1 實測為準）：
- `category`：先前記 291 筆 / 44 相異值 — **錯**，實測 405 筆 / 36 相異值
- `certainty`：先前記 651 筆 — **錯**，實測 1,095 筆（health drafts 的 sub-dict 內也有 certainty，先前只算了頂層）
- `status`：先前記 complete + draft 兩值 — **錯**，實測只有 `complete` 單一值
- **S3 工作量：先前估「🟢🟡 約 164 筆」— 錯**，實際需補來源的是 W002 = **88 筆**

**S2 新發現**：`category` 欄位混用兩套語意 — 教學類別（kick / stroke-cycle…）與健康傷害類別（`A-`/`B-`/`C-`/`D-`/`E-`/`F-` 前綴）共用同一欄位。S2 需先決定是否拆欄位，再談歸一。

### 進行中——canonical 資料契約升級（S0 完成）（2026-07-25）

> 觸發：`CLAUDE.md` 新增「知識索引與證據規範（canonical）」一節（先前未提交，本次隨 S0 提交）。該規範宣告的四項設施 **目前 Vortex 一項都沒有**，本段記錄實作缺口，避免冷啟動誤以為已具備。

**規範 vs 現況落差（2026-07-25 盤點）**

| 規範要求 | 現況 |
|---|---|
| 受控 taxonomy 詞彙表 | ❌ 無檔案。`category` 291 筆 / 44 個相異值 / 7 個單次出現值，無中央登錄 |
| 來源註冊表（`source_id` → DOI/PMID/ISBN/URL） | ❌ 無。`source` 335 + `sources` 160 筆為自由文字，PMID/DOI 塞在括號內 |
| 引用完整性 / tag 合法性驗證器 | ❌ 無。`tools/` 只有 `build_knowledge_map.py`、`build_injuries.py`、`tag_coverage_report.py`，皆只做生成與統計 |
| 四個機器索引 + 缺口報告 | ❌ 無。只有人讀的 `KNOWLEDGE_MAP.md` |

**已具備的基礎（不必重建）**
- 穩定 ID：`domain.sub.entity` 格式，63 個 canonical 檔一致
- `links`（162 筆）已是結構化 ID 陣列 `{standards, drills, l_indicators}` — 本來就可驗證
- `certainty`（651 筆）已是受控 enum 🔵🟢🟡🟠🔴；`status`（70 筆）只有 complete / draft
- `canonical/periodization/_index.yaml` 已建立「`_` 前綴 meta 檔」慣例

**關鍵縮減點**：規範只要求 🟢／🟡 的外部主張需要來源註冊。以 certainty 分布（🔵 205 / 🟢 134 / 🟠 60 / 🟡 30 / 🔴 1）計，真正要遷移的約 164 筆，非 335 筆。

**與 knowledge-hub 的關係**：hub `registry/projects.yaml` 中 vortex 為 `status: planned` / `export_contract: pending` / `P4；必須先完成 public/private 匯出隔離`。hub 閘門要求「所有 tag、source ID、cross-reference 必須可解析」，Vortex 現況直接接 adapter 會全數 hard fail。本升級是 hub P4 的前置條件，**不是**把資料匯入 hub。

### 已完成——Race Club + Science of Swimming Faster 兩本書 4 批整合（2026-06-27 晚）

> 觸發：用戶看完菁英 drill 擴充後問「這兩本書有沒有可以提取到計畫的內容做交叉比對」。盤點 4 批高 ROI 主題，整批執行。中途用戶定下「未來所有書包含我們用的內容都要整理吸收後才寫出來；不要到處引用結果整個內容都是引用拼裝物」——存成 feedback memory `feedback_synthesize_not_citation_patchwork.md`，全程套用。

**Batch 1 — Race Club 結構性擴充（4 子任務）**
- B1.1 Three Styles of Freestyle：既有 free.tech.4/5/6 重寫成深綜述，加入 SPM 範圍、front-end/back-end 力學細節、菁英代表選手、Anthony Ervin 案例
- B1.2 6-phase 拉手週期：free.tech.8 升級加入升力相時長分風格（hip 0.6s+/shoulder 0.3s-）、前象限推進 0.15–0.21s、推進峰值位置依風格變動；新增 free.tech.27（入水手部位置與小指朝下、+13% 到 -9.5% 阻力對照）+ free.tech.28（手指微張製造紊流）
- B1.3 Coupling Motions：free.tech.16 升級加入走路類比、coupling 三必要條件、雙 coupling（旋轉 + 晚期回臂）；新增 free.tech.29（手砸水強度 = 肩旋轉速度同源驅動）
- B1.4 10 Points to Great Start：tech.4 加入頭部位置兩派並陳；新增 tech.41 重心前傾 vs 後仰、tech.42 hyperstreamline+hip lift+ toes pointed、tech.43 起跳三個 coupling 動作、tech.44 自由式 Breakout 七要點

**Batch 2 — Science of Swimming Faster 週期化交叉驗證（3 子任務）**
- B2.1 Ch 9 Periodization：structure.yaml 加入 GAS 三階段框架（Selye 1974/76）作為週期化生物學底層；microcycle 加入 6:1 vs 4:1 vs 7:0 休日模式
- B2.2 Ch 10 Tapering：taper.yaml swim_application 加入 level-stratified gains（高中 5–8% / 大學 2.6–3.2% / 國際級 1.5–2.5%）、no event specificity（跨距離跨泳式一致）、心理面與生理面同等重要
- B2.3 Ch 17 Growth/Development：matrix.yaml dev.physical.l2t/t2t 加入 pre-PHV 速度柔軟度窗口、年幼不是迷你成人生理、PHV-PWV-PSV 順序與肌力跟不上骨架的傷病風險；dev.mental.l2t 加入生理年齡 vs 實際年齡公平性、晚熟者留下機制

**Batch 3 — L4-L6 biomarker 補實測**
- l-indicators.yaml 新增 free.L5.coupling-timing（肩-髖旋轉 0.2–0.3 秒時間差）+ free.L5.lift-phase-duration（升力相時長與風格匹配）

**Batch 4 — 族群差異化（1 子任務 + 1 跳過）**
- B4.1 跳過：Science Ch 18 sports medicine 概論性內容對既有 45 個 health drafts 已無新增價值（rotator-cuff 等深度遠超 Ch 18 提供）
- B4.2 新建 `canonical/development/populations.yaml`：5 大族群（青少年/Masters/女性/開放水/Adaptive）每族群 4–5 個高 ROI 結構洞察 + 3 個跨族群共通原則；整本書 5 章內容綜述進 Vortex 自己的結構，非引用拼裝

**已補完（同日晚）**：populations 端到端 + 跨 repo 自動化
- `sync_vortex.py` 加 `sync_adm_populations`；VORTEX_SRC/HUGO_ROOT 改 env var 可覆寫
- my-site 新建 `layouts/vortex/vortex-populations.html` + content stub + sidebar 入口 + CSS
- `.github/workflows/sync-from-vortex.yml`（my-site）：on `repository_dispatch:vortex-content-updated` 或 manual；checkout 兩 repo → 跑 sync → commit + push hugo-source（觸發 deploy）
- `.github/workflows/notify-mysite.yml`（vortex）：push 到 master 且改 `canonical/**` 或 `Drills/**` 時自動 dispatch
- ⚠ **待用戶完成 PAT 設定才會真正動起來**：見 vortex repo Settings → Secrets → Actions 加 `MYSITE_DISPATCH_TOKEN`

---

### 已完成——drills 菁英層擴充：Race Club 12 新 drill + 4 retag（2026-06-27 下午）

> 觸發：用戶看完 9 軸 UI 後問「菁英 drill 哪裡來、為什麼少」。盤點現況 6 個 elite 全來自《There's a Drill for That》最難的幾個 + 我的 STSpat1，素材池本身就薄。

**動作**：
- 從 `resources/books/Fundamentals_of_Fast_Swimming/`（The Race Club / Gary Hall Sr 2020）派 Haiku agent 平行掃 24 章，extract 36 個 drill；過濾掉跟既有重複的（One arm / Catch-up / Breast Pull with Flutter Kick 等已收），確認 12 個全新 elite-tier 可加。
- 同時審 advanced tier 找出 4 個實質屬於 elite 的 retag：Fl27 每划四踢、UDK3 繫繩最大努力、UDK4 節拍器找頻率、Br20 時速拉手（mph 比賽配速隱喻）。

**12 新 elite drill**：
- 自由式 +8：FrEL1 六踢換邊、FrEL2 四踢二划（衝刺）、FrEL3 Snap 手掌板、FrEL4 高肘撥水（手掌板）、FrEL5 Race Club 全身旋轉、FrEL6 波頂/波底入水、FrEL7 比賽配速短反覆、FrEL8 三秒暫停趕上
- 仰式 +1：BkEL1 仰式 6K1S
- 仰式出發 +3：STEL1 階梯式出發、STEL2 腿驅動跳、STEL3 踢沙灘球（partner）

來源全部 cite Race Club 章節（Ch 6/7/10/13/16/24）。

**結果**：drill 總數 164 → **176**；elite 從 6 → **22**（自由式 8 / 仰式 2 / 蛙式 3 / 蝶式 2 / UDK 3 / 仰式出發 4）。

### 已完成——drills 9 軸特色指紋系統 + 25 個新 drill 填空白格（2026-06-27）

> 觸發：用戶反映「drill 全擠在 category=arm 或 L3 那 38 個泥裡，每個 drill 沒有特色出場機會」。要求重新分類 + 找空白格 + 補新 drill。

**① 設計 9 軸正交標籤系統（`Drills/TAG_SCHEMA.md`）**：
`body_position / constraints / movement_pattern / skill_focus / stroke_phase / drill_function / cognitive_load / tactile_anchor / difficulty_tier`。每軸有明確 enum 與判別準則，每個 drill 在 9D 空間有獨特指紋，可從 9 個角度被檢索（取代原本只能靠 category/L/abc_type 三軸的稀薄分類）。所有既有欄位保留，9 軸為附加，下游 `sync_vortex.py` pass-through 無影響。

**② 139 個既有 drill 全部補完 9 軸（5 commits，每泳式一檔）**：
自由式 28 → 仰式 26 → 蛙式 34 → 蝶式 31 → sculling/UDK/starts-turns 20。`python tools/tag_coverage_report.py` 驗證無重大碰撞（4 組碰撞均為跨泳式同概念 drill，設計上允許）。

**③ 寫 `tools/tag_coverage_report.py` 做 gap 分析**：發現重大空白格——`eyes_closed: 0`、`paddle_amplifier: 0`、`warmup: 2`、`partner_feedback: 1`、`standing: 4`。

**④ 補 25 個新 drill 填空白格（commit fc370b8）**：
- 自由式 +8（FrEC1 閉眼超人趕上、FrPad1 手掌板捕水靜止、FrSt1 站姿高肘軌跡、FrP1 同伴擊掌恢復、FrP2 同伴阻力帶拖游、FrSide1 側躺前手錨定、FrSide2 側躺滑行壓力、FrLow1 戴呼吸管輕鬆捕水）
- 仰式 +5（BkEC1 閉眼流線踢水、BkPad1 手掌板拉手、BkSt1 站姿划手模擬、BkP1 同伴並肩配速、BkLow1 六踢換邊）
- 蛙式 +4（BrEC1 閉眼水下拉手、BrPad1 手掌板外撇、BrSt1 站姿牆邊流線、BrLow1 拉拉踢）
- 蝶式 +3（FlEC1 閉眼蝶腿、FlPad1 手掌板水下恢復、FlSt1 站姿胸壓+髖前後）
- sculling +2（ScFist 握拳划水、ScUW1 水下寬 Y 懸停）
- starts-turns +1（STSpat1 閉眼靠水聲判斷牆距）
- UDK +2（UDKEC1 閉眼垂直蝶腿、UDKLow1 戴呼吸管水下巡航）

來源涵蓋 Counsilman 捕水傳統、Maglischo Swimming Fastest、USA Swimming Foundations、Salo & Riewald、Total Immersion 感知訓練、FINIS 教練資源。

**結果**：drill 總數 139 → **164**；`warmup 2→10` / `eyes_closed 0→6` / `paddle_amplifier 0→4` / `partner_feedback 1→4` / `standing 4→8`。

**⚠ 未做**：
- `DRILL_INDEX.md` 與 `MAP.md` 還沒更新 drill 計數（145/125 已過時，應 → 164）
- 下游 `sync_vortex.py` 還沒跑，my-site `data/vortex/drills.yaml` 仍是舊 139；下次 sync 自動會帶 25 個新 drill + 9 軸欄位過去
- swim-coach 未檢查（pin 在某 commit）

---

### 已完成——感知×週期化「缺口」：從 🔴 純假設升級為 🔵 作者綜合（2026-06-23）

> 觸發：用戶質疑「把感知×週期化叫缺口」的正當性——若兩者本是不同東西，硬找連結永遠不成；若有連結還叫缺口，就該去補而不是只貼標籤。要求掃描他處有無同類誤標。

**① 分類掃描結論**：全 canonical 的「缺口/空白/待補」標記分四類——A 概念橋接缺口（該不該連）、B 素材缺口（某族群無文獻）、C 研究空白（游泳專屬量測不存在）、D 引用待補（DOI/PMID）。B/C/D 都是誠實的資料缺位標記（正確做法，非誤標）；**A 類「硬湊連結」型全專案只有一個——感知×週期化**，且它本就不是「只貼標籤」（已含 hypothesis_zh 三點推論）。沒有需要撤標的假連結。

**② 跑 🔴查證工作流補實證**（CLAUDE.md 規定「不接受搜不到作為結束」）：原節點寫「目前無直接文獻支持此接點」**講過頭**。查證後分兩層——
- 通用層**有據**：Branscheidt et al. 2019（eLife 8:e40578，四來源交叉確認）證實疲勞損害技能「學習」本身非僅執行、延續隔天；Otte/Millar/Klatt 2019 PoST 框架（Front. Sports Act. Living 1:61）證實「技能週期化」是已發表框架；減量研究證實降頻掉 motor sensation。
- 真正仍 🔴 的只剩**水感知（L0–L6）專屬層**：無人直接量測過「水感知品質的週期化」。

**③ 改動**：`canonical/periodization/structure.yaml` perception_periodization_bridge 節點 cert 🔴→🔵、source/hypothesis_zh/status_zh/plain_zh 全改為分兩層誠實標記＋內嵌兩條查實引用；`canonical/periodization/_index.yaml` gist 同步；`FUTURE_RESEARCH.md` 新增 §0.6（水感知的週期化，⭐⭐）。三關校正通過。
- 同步 my-site `data/periodization/`，Hugo build EXIT=0，`public/vortex/periodization/index.html` 含新內容（Branscheidt/PoST/分兩層）。週期化頁 layout 第 166–173 行渲染此節點。

---

### 已完成——背式誤區 5→9 + udk/starts-turns drills 0→5 + Ward 引用全式統一（2026-06-23）

> 觸發：my-site 全站健康檢查（4 路 inventory agent → Claude grep → M3 三輪審查）抓出三個真缺口。用戶授權「該做的就去做、改整理得全部整理好」。全程 canonical-first，補完 sync 進 my-site + Hugo build 驗證。

**① 背式 teaching-errors 5 → 9（`canonical/instructional/teaching-errors.yaml`）**
- 新增 back.err6（直臂划手 / pull / A型）、err7（呼吸無節律 / breathing / C型）、err8（僵直腿過度矯正 / kick / B型，與 err5 踢向錯不同軸）、err9（拱背 / body-position / C型）。
- **刻意停在 9 不灌水到 14**：嚴格套「教練主動這樣教」收錄標準後，多數背式「常見錯誤」文獻實為選手習慣（crossover、高頭位）非教練錯口令。M3 列的 4 條補充候選（划手到大腿/頭不要動/膝蓋出水/永遠六拍）經查證**無一通過收錄標準**——反向驗證 9 是把關非偷懶。
- **邊界透明**：err6/err9 是收錄標準邊界案例（M3 A3/A4 合理質疑），內容已自帶 🟠＋明文揭露爭議（不偽裝鐵案）。

**② udk + starts-turns drills 各 0 → 5（新建 `Drills/drills_udk.yaml`、`Drills/drills_starts-turns.yaml`）**
- UDK1–5（垂直打水 / 流線換面 / 繫繩最大努力 / 節拍器找頻率 / 比賽配速），ST1–5（中池翻滾 / 翻牆踩牆 / 流線測距 / 旗下數划手 / 轉體出水）。
- 管線原本**無此兩 slot**：另在 my-site `tools/sync_vortex.py` 的 `DRILL_STROKES` 加 `udk`/`starts-turns`、layout 補分類名「出發轉身」。
- UDK3「4×5 繫繩」經 WebSearch 確認 yourswimlog 原文逐字相符（M3 B1-1 疑為自創，證偽）。

**③ Ward 引用全式補 2018（資料層＋散文層）**
- `canonical/instructional/technical-analysis.yaml`（蛙式 late-kick）、`canonical/technica/l-indicators.yaml`（breast.L4/L5 兩處）→ Ward 2018（碩士論文 U Hawaii Manoa；亦見 JSR Vol.26）。
- 散文層 `Instructional/蛙式深度技術分析.md`（3 處，含書目行補 (2018)+JSR）、`Technica/技術指標_L級對應框架.md`（2 處）→ Ward 2018，全式統一。
- scope 驗證：三處引用全為 stroke:breast，無跨式 scope creep。

> ⚠ 本輪只動我的 7 檔（teaching-errors / technical-analysis / l-indicators / 2 散文 md / 2 drills）。其餘 untracked（periodization plans、canonical/perception/、蝶式 md 等）為他輪未提交工作，**未 stage**。

---

## 當前狀態（2026-06-22 · 夜）

### 已完成——呼吸訓練輔助軸畢業進 canonical + 呼吸感知 drills 上脊椎（2026-06-22）

> 觸發：MiniMax-M3 v2 審查（Hestia VM `/home/hangsau/vortex-review-2026-06-22.md`）指出呼吸內容單薄。我先驗證 M3 聲稱（filter「bug」其實是內容缺口=只有 1 個呼吸 drill；誤區「沒正確版」半錯=correct_concept 有渲染、真缺的是 cross_ref 連結）。用戶授權「整理要做哪些→規劃→一次執行完」。**未照 M3 處方（身份/topic 入口、L 自評測都違反既有設計原則），只做有價值且原則相容的部分。**

**框架決策：呼吸拆「兩條線」**
- ① 感知線（水中呼吸節律/吐氣/換氣）= 水感一部分，按 L0–L6 分級，住 drills。
- ② 生理線（呼吸肌 IMT/RMT + CO2 耐受）= 硬體側輔助軸，定位**平行於 dryland**，**按負荷分級不按 L 分級**。

**① 感知線：新增 4 個呼吸 drill 進 `Drills/drills_freestyle.yaml`**
- FrBr1 韻律呼吸(L0) / FrBr2 放鬆下沉(L0) / FrBr3 連續涓流吐氣(L1) / FrBr4 兩側換氣(L2)。皆描述「物理/呼吸力學」(吐氣連續、浮力)非規定內在感覺，可分級。誠實標 source「通用游泳教學法（Vortex 整理）」（非 Sherret 書，避免假歸因）。FrBr2 failure_signal 明標偏瘦/低體脂者沉=硬體浮力低非緊張（硬體 vs 感知反推）。sync 後 drills 125→129。

**② 生理線：新建 canonical `health/breathing-training.yaml`（5 節點，安全置頂）**
- **safety（🟢，渲染必置頂）**：缺氧昏迷(SWB)機轉 + CDC MMWR 2015（紐約 1988–2011，16 DUBB / 4 死，17–22 歲男）+ 美國紅十字會/YMCA/USA Swimming 三方聯合聲明（缺氧訓練只能水面做、不能水下）。本軸所有方法零水下憋氣。
- **overview（🔵）**：兩條線框架 + 作者立場（先問瓶頸是感知還是呼吸肌）。
- **imt_rmt（🟡）**：IMT/RMT 證據**分距離看**——MIP 必進步(robust)、但短中距(≤200m)游泳成績無顯著、長距/有氧 modest；協議 **50% MIP**(非 30%，30% 是臨床病人劑量)→80%、30 breaths×2/day、6–12 週、POWERbreathe。誠實反例 Cunha 2019 (PMID 33501396) 菁英 null。
- **co2_tolerance（🔴）**：CO2 表對游泳表現**無實證=游泳脈絡的 bro-science**；陸上做無溺水風險但有迷走暈厥、勿獨自；自由潛水脈絡不外推游泳。
- **grading（🔵）**：回答用戶「呼吸能不能分級」——能，但兩套軸：感知線按 L、呼吸肌按負荷(%MIP)、CO2 表不列入游泳分級。
- **查證**：bounded 證據蒐集派 general-purpose（Sonnet）跑 WebSearch 驗 PMID/DOI，三關校正+框架整合由我做（同 dryland 不派 m3 之理）。
- ⚠ 此檔**未進 _INDEX.md/RESEARCH_PLAN**（health 域非 periodization _index 管轄；injuries 也是獨立 health artifact）。

### 已完成——陸上力量訓練軸畢業進 canonical + 上站（2026-06-22）

> 觸發：能量系統內容上站後，用戶問「接下來要做什麼」→ 我建議把陸訓建成獨立輔助軸（如同 injuries），用 WebSearch 查證非派 m3 → 授權「去做吧」（含最終 commit/push）。

**① 全光譜證據蒐集（WebSearch + 三關校正，非派 m3）**
- 6 輪 WebSearch 涵蓋四軸：B1 整體轉移效果、B2 游泳肩傷害預防、B3 青少年負重安全/PHV/年齡門檻、B4 null/反例。**理由同上批**：m3 走 MiniMax 後端無 WebSearch，撈引用＝吐捏造 PMID，故自做。
- **關鍵反例（三關抓出）**：增強式「有效」多指出發/轉身，對 50/100m 整體游速證據不足（618 人 SR 對水中垂直跳/敏捷無效）；16 篇約 7 篇對游泳表現無顯著效果；臥推未必預測衝刺速度——誠實並列，不只報正向。

**② 新建 canonical `periodization/dryland.yaml`（7 節點）**
- overview（🔵 真正爭論=轉移/排程/成熟度非「能不能變強」）/ transfer_evidence（🟡 有條件成立）/ methods（🟢 最大力量 vs 增強式 vs 專項阻力）/ concurrent_scheduling（🟢 傍晚陸訓+12h 睡眠隔天 100m 無殘留疲勞，JFMK 2023 PMID 37489300 n=8）/ injury_prevention（🟢 內旋>外旋失衡=游泳肩；Kabat D2 彈力帶 RCT PMC10679734；動力鏈優於孤立肩肌）/ youth_safety（🟢 成熟度>實齡；PHV 前只徒手；AAP 2020 e20201011；**成人初學/masters/para 明標 🔴 素材缺口不外推**）/ null_caveats（🟡 誠實反例彙整）。
- 註冊進 `_index.yaml`（新增 dryland 區塊 7 entry）。兩 YAML 經 yaml.safe_load 驗證 OK。

**③ my-site 上站（完整鏈：canonical→sync→layout→build→push）**
- `sync_vortex.py` 的 `PERIODIZATION_FILES` 加入 "dryland"；sync 已跑，`data/periodization/dryland.yaml` 到位。
- **關鍵（rendering-gap 教訓）**：`vortex-periodization.html` hardcode 各節點渲染、不 iterate _index——故新增「主題 5 · 陸上力量訓練」section（7 個 `<details>`）+ 概覽 path-item + 左欄 rail link + zones flow nav 前進連結，全部手動接線；各 section 計數 /4→/5。`hugo` build 通過，grep `public/vortex/periodization/index.html` 確認 7 節點全渲染、3 條 dryland 導航連結到位。

---

## 當前狀態（2026-06-22 · 下午）

### 已完成——週期化內容畢業進 canonical + 建三大能量系統入門 + sync my-site（2026-06-22）

> 觸發：用戶質疑「既然有內容為什麼沒上 vortex；不夠就去捕足夠；m3 流量回來了有缺就補；這些章節有歸類成類型嗎；做陸上訓練 or 更詳細三大能量系統運作+可訓練方式？」→ 授權「好 去做吧」（含最終 commit/push）。修正：先前把已查證內容停在散文層而自滿於「分層紀律」是過度保守，有價值的查證內容該讓它上站。

**① 修 canonical Crowley→González-Ravé 歸因（散文層上批已修、canonical 漏修導致線上版仍錯）**
- `canonical/periodization/zones.yaml`（line 20 註解 / school_polarized source / swim_caveat_zh / plain_zh）、`structure.yaml`（schools_overview polarized weakness_zh）、`_index.yaml`（zones gist）四處全部 Crowley→González-Ravé et al. 2021（PMID 33952709, IJSPP 16(7):913–926）。grep 確認 canonical 已零 Crowley。

**② TID 依距離分流正式補進 swim_tid 節點**
- 新增 `pyramidal_majority_zh`（162 筆 TID：金字塔 89/極化 65/閾值 8）、`distance_split_zh`（短=極化+閾值/中=閾值+金字塔/長=金字塔）、`distance_split_caveat_zh`（觀察歸納非 RCT，9 篇僅 3 篇 1b）；source 加 González-Ravé 2021；plain_zh 與 _index gist 同步更新。

**③ 新建三大能量系統入門節點 `energy_systems_primer`（用戶明點的最高價值缺口）**
- 補上 swim_energy_by_distance（供能比）與 table_11_2（HR 對照）之間缺的「系統本身怎麼運作」入門框架：磷酸原(ATP-PCr,0–10s 爆發,無乳酸)/糖酵解(10s–2min,乳酸限制)/有氧(2min+,持續+負責恢復)三系統 × 主導時長 × 燃料 × 限制因子 × 恢復 × 主導距離 × 訓練方向。系統運作標 🟡（教科書級公認生理），訓練方向標 🔵。caveat 明標三系統連續重疊非開關。已註冊進 _index.yaml。
- **訓練協議已補入**（原規劃派 m3，技術判斷後改自做）：m3 走 MiniMax 後端無 WebSearch（Anthropic 伺服端工具），派它撈引用＝吐捏造 PMID 的最高幻覺風險，故撤回派工、改由 Claude 自己 WebSearch 查證。`training_protocols` 區塊（5 條）：磷酸原 6–15s/休90–120s/5–10reps 🟠；糖酵解-乳酸生成 25–50m 最大努力/長休/300–500m 🟠（British Swimming 指南）；乳酸耐受 35–100m/50m 常用/48h 恢復 🟠；SIT 實測 4×50–8×50 誘發 12–18mmol 🟢（PMC8607769）；有氧交叉引用 liee_methods+Maglischo 🔵。保留 1 🔴 `protocol_caveat_zh`：多為教練指南/共識層非 RCT 最適化，RCT 級協議比較仍是研究空白。

**④ my-site 同步（已執行，與上批不同）**
- `python tools/sync_vortex.py` 已跑：periodization 三檔 + 上批已提交的 instructional（水下蝶腳/出發轉身）+ drills/technical-analysis 全部propagate 到 my-site `data/`。canonical 三 YAML 經 `yaml.safe_load` 驗證 OK。

---

## 當前狀態（2026-06-22）

### 已完成——整合 Hestia VM 兩份游泳研究報告進 research/instructional 散文層（2026-06-22）

> 觸發：用戶指示「VM 內 /home/hangsau/.claude/research 有游泳報告，拉回看 TheVortexProject 有沒有用 → 研究怎麼擴充銜接進去 → 規劃好直接動手不用再問」。兩份報告經 SCP 拉回 `research/_incoming-hestia-2026-06-20/`：① water-training-breakthroughs（有用）② dryland-vs-water（邊際價值）。

**整合原則**：全部進 research/ 與 instructional/ 的**散文底稿層**（下游 my-site 不讀此層），**未動 canonical**。每筆引用動筆前逐一 WebSearch 查證，校正報告多處歸因錯誤。

**週期化 research 層（補 4 + 新建 2）**
- `極化訓練_Seiler.md`：新增「TID 依主項距離分流」（González-Ravé 2021；短=極化+閾值/中=閾值+金字塔/長=金字塔，標證據等級限制）；**修正既有檔的 PMID 33952709 歸因錯誤**（原誤標 Crowley→實為 González-Ravé，WebSearch 確認）。
- `板塊週期化_Issurin.md`：新增 6.5 游泳板塊/反向週期化仍缺 RCT 驗證（9 篇 SR 僅 3 篇 1b）。
- `Sweetenham_游泳訓練實作.md`：新增反向週期化缺 RCT 註記；報告的「2022 reverse periodization review」聲稱**無法獨立查證 → 標 🔴 未寫成事實**。
- `頂尖教練訓練哲學_Sandbakk.md`（新）：Sandbakk 2025（PMID 40278987，12 挪威世界級教練/380+ 獎牌/8 奧運耐力項目）。**校正報告蒸餾**：報告把「傳統週期化+taper」「高量低強度+2–3 關鍵日」投票駁回(0-3)，但 WebSearch 追原文(PMC12031707)確認這正是原文結論 → 以原文為準。
- `低通氣訓練_VHL_RSH.md`（新）：Woorons 2016（PMID 26741118）+ Trincat 2017（PMID 27294771）+ Précart 2025 統合分析（Sports Med Open 11:55）；機制=無氧糖酵解；限制 n=16 小樣本；明標不涉感知層、對兒童/初學無外推。保留 2 🔴（Woorons 秒數待追原文、Précart PMID 待核）。

**Instructional 層（補 2 檔）**
- `水下蝶腳技術分析.md`：新增 3.6 末段速度衰退與垂直波幅控制（Veiga 2023 PMID 36756980；η²=0.65 速度受損，軀幹傾角為因，垂直波幅為控制槓桿）+ 4.4 新增即時生理指標盲區（Marinho 2022 PMID 35177993；HR/即時乳酸無差異、RPE 顯著升高）。**釐清 Marinho 與既有 Hvid 2024 為互補非矛盾**（即時小差距 vs 賽後累積，協議不同不可直接比）。
- `出發與轉身技術分析.md`：新增 1.5 陸地肌力訓練對出發的加成（Thng/Pearson/Keogh 2019 SR + Yang 2025 RCT PMC11877300），框定「**增益器非分水嶺**」、效益集中出發/轉身/衝刺、介入效果仍未定論。**校正報告歸因錯誤**：報告把此 SR 誤標 Beattie 2020、且兩篇不同論文重複給同一 PMID 32149877 → 改用正確歸因 Thng et al.。新增 1 🔴（轉身陸地訓練證據稀薄），全檔 🔴×8。

**三關校正結論**：所有新內容過「符合研究 / 反問 / 反推」三關；報告的二手再詮釋與原文落差均已標注並以查證後原文為準；無法獨立查證的聲稱一律標 🔴 不寫成事實。

**my-site 同步**：本批**未觸發**——全部落在 research/instructional 散文層，canonical 未動，故 my-site sync 不需執行（待這些內容日後升格進 canonical 才觸發同步）。

**待清理**：`research/_incoming-hestia-2026-06-20/`（兩份 raw json + md + INDEX）為暫存區，內容已整合，可保留作來源存證或清除。

---

## 當前狀態（2026-06-21）

### 已完成——運動傷害層完整建立 + 接入 Vortex 網站（44 條傷害，獨立軸）（2026-06-21）

> 觸發：用戶指示「從渦流計畫出發、最後寫進 vortex 網站，盡量找出所有常見游泳運動傷害，一條線做完整（文獻＋如何避免＋發生後如何解決），盡量派工，Opus 規劃 / minimax-m3 審稿」。**關鍵定位：傷害是與水感技術軸正交的獨立軸，不掛 L0–L6 水感脊椎**（核心命題「所有技術建立在水感知上」只管技術、不管傷害）。**全光譜紀律：族群差異一律並列，文獻偏壓某族群是素材缺口不是受眾界定。**

**內容（canonical/health/injuries.yaml，44 條 + 1 meta）**
- 七大分類：A 肩部與上肢(7) / B 腰椎與泳式特異(6) / C 非肌骨醫療(9) / D 全身急性(7) / D 內分泌與骨骼(5) / E 急性外傷(5) / F 兒童生長(5)。
- v2 schema（每條）：mechanism{summary/trigger_phase/who} · epidemiology{prevalence/certainty/evidence_grade(A=RCT/SR,B=cohort,C=case,Expert=consensus)/caveat/sources} · risk_factors · prevention · management{red_flags/acute/pain_rules/rehab/RTC/prognosis} · population_notes（youth/adult/masters/sex/para 全光譜並列）· contested · references{citation/certainty/verified}。
- 整合走 `tools/build_injuries.py`：載入 drafts/*.yaml → 正規化 schema drift（scalar→list、stroke_phase→trigger_phase、補 who）→ 一致性稽核 → 輸出單一 canonical 檔。重建結果：44 條、0 異常、14 處 drift 修正、49 處 pending_verification。

**獨立審查（Phase 3）**
- minimax-m3 撞月費上限（429 Token Plan limit），改派獨立 Sonnet subagent（fresh context = 真獨立、非 Opus 自審）。
- 結論：**無 P0、無安全風險、無全光譜違規**；4 處 certainty 矛盾（references 標 🟢 高信度但 verified:false）→ 全降 🔴；exercise-amenorrhea 82% 數字加樣本警語。已修並重建。

**網站接入（my-site，commit e8736fa，CI 建置中）**
- `sync_vortex.py` 加 `sync_injuries`（剝 audit + flags.pending_verification，meta_references 不公開）→ `data/vortex/injuries.yaml`（44 條、0 洩漏）。
- `layouts/vortex/vortex-injuries.html` + `vortex-injuries.css`：左欄按七分類折疊、緊急傷害置頂橫幅、「你怎麼了」四處境入口（受傷當下/慢慢開始痛/非外傷不舒服/長期系統）、每條 panel 渲染機制/流病/grade 徽章/危險因子/預防/處置(red_flags 優先)/族群並列/爭議/連結/引用。sidebar 加「運動傷害」導航。

⚠️ 剩 49 處 pending_verification（含 6 個降 🔴 的引用：IOC RED-S / ACSM / ILCOR-AHA / SIPE pathophys / Sein 2010 / McKenzie 2023 DOI）待 W3 派工查證（見下一步建議）。

---

## 當前狀態（2026-06-20）

### 文件校正——FUTURE_RESEARCH.md 過期狀態判斷修正（2026-06-20）

> 觸發：在 my-site Vortex「內容還缺什麼」的缺口盤點中，誤把 `FUTURE_RESEARCH.md`（2026-04-18）的舊狀態句當現況，得出「L4–L6 感知描述薄弱／四式不對稱」的錯誤結論。實際核對 `Technica/water-sense-levels.yaml` 後發現四式 L3→L6 早已補完（訓練重點 + 里程碑 + 三型 quick-card）。
> 已修 `FUTURE_RESEARCH.md` 三處過期判斷並加 2026-06-20 狀態註：①§3.1「L4 以上描述薄弱」→ 已補完，缺口收斂為與 L0–L6 正交的「感知深度」軸；②§4.2 三條 bullet 逐條標修正（L4–L6 已補完／渦流感知非「完全缺席」已有 Tornado Drill·蛙式蹬腿渦流整合·Tanaka 指標但未系統化／時序感知已擴展到蝶式 C 型與自由式里程碑）；③§五優先表理由句對齊。其餘 md 無同類過期句（grep 確認）。
> ⚠️ 教訓：規劃文件的狀態句有時效，引用前要對現行內容檔（yaml）核對，不可拿兩個月前的判斷當現況。

---

## 當前狀態（2026-06-19）

### 內容校正——A-1 自由式髖部驅動因果方向（2026-06-19）

> 觸發：my-site Vortex 內容邏輯稽核（minimax 初版 + Claude 抽查）發現 `technical-analysis.yaml` 同檔自打嘴巴。`free.tech.4` 原寫「髖旋轉先行帶動肩膀（髖帶肩）」，與同檔 `free.tech.15` ／ Pink et al.(1991) EMG「肩胛肌群是旋轉的主動發動者、髖部被動跟隨」離群衝突。
> 已改寫 `free.tech.4` mechanism：移除因果敘述，改述大幅髖旋轉(45–60°)為外顯特徵、肌肉啟動仍由肩胛肌群主導（對齊 free.tech.15）。已 resync 到 my-site。稽核全表見 my-site `research/vortex-content-logic-audit.md` §0。

---

## 當前狀態（2026-06-16）

### 已完成——Phase 2：心理層完整接入 Vortex 網站（八主題「心理地圖」全部上線，62 概念）（2026-06-16）

> 觸發：研究層完整化（B1–B4）達成後，用戶指示「繼續」，進入 Phase 2 網站接入。**用戶關鍵糾正 1：直達網址＝孤兒頁，不算接入 Vortex；必須有導覽入口。** **用戶關鍵糾正 2（「為什麼一直停下來，不直接做完」）：不要交付 pilot+stub 就停，一次把全部主題寫完。** Phase F 凍結的是「首頁重設計」，加入口卡＋本頁不在凍結範圍。
> 設計回應用戶「心理層有沒有分級」：分級＝水感 L0→L6／初學→競技這條脊椎本身。著陸頁＝「心理地圖」，8 主題沿脊椎排三帶（初學端 L0–L2／貫穿全程 L0–L6／進階競技端 L3–L6）。

**心理地圖（八主題三帶，全 complete）**：
- canonical `psychology.yaml`：8 主題、**62 概念**，每概念 public/diagnostic 兩層。fear theme（7，手寫 pilot）+ 其餘 7 主題由 7 個並行 Sonnet agent 各讀對應 dossier 寫出，每條過三關校正：
  - 初學端：①水中恐懼(7) ②心理-感知-生理交互(8)
  - 貫穿全程：③動機與動機氣候(9) ④意象與心理演練(6)
  - 進階競技端：⑤注意力焦點(6) ⑥自我對話與心理技能(8) ⑦喚醒焦慮與壓力崩潰(8) ⑧心流與去再投資(10)
  - theme 加定位欄位 band/l_band/level_tag/concept_count；merge 用 ruamel round-trip（保留 fear 手寫格式與檔頭註解）。
- **三關校正沒過清單（各 agent 自報，剔除不收）**：interaction 剔 Noakes CGT 獨立概念（反推：競技配速≠初學）、Pain/Effort 分離（🔴空白+🟠二手數字）；motivation 剔量表 α/factor%、need-thwarting 重複、Sarrazin 手球外推；imagery 剔意象量表信度、多巴胺 BCAA 機制（反推荒謬）、最佳劑量（證據初步）；self_talk 剔 beat-average 70%（🟠灰文獻）、感知導向自我對話（🔴空白）、PST 多模態打包（品質 critically low）；attention/arousal/flow 無剔除（全過）。
- `sync_vortex.py` pass-through theme 層 band 欄位；`vortex-psychology.html` 概覽＝三帶地圖（complete→is-ready 卡可點入、planned→is-planned＋建置中；現全 complete）；`vortex.css` 加 `.vx-band*`/`.vx-theme-*`；首頁入口卡（vortex-home.html）。
- 已驗：hugo build exit 0，8 ready 卡 0 planned、**62 concept panel**、9 rail group；sync 後 my-site data **0 diagnostic 洩漏**（reading_signals/abc_link/probe 全剝除）；清掉 2 處 §dossier 段號洩漏（§1.6/§6）；headless Edge 截圖視覺確認三帶全亮。


- **新 canonical domain `canonical/psychology/psychology.yaml`（commit 36d51f5，Vortex repo）**：theme→concept schema（跨泳式、跨族群，對應 perception `free.yaml` L16 預授權的 psychology domain）。pilot 主題「水中恐懼」7 概念，每概念 public/diagnostic 兩層。
  - 7 概念：失控不是怕水（control_loss）、恐懼關掉水感（perception_masking）、凍結是反射（freeze_reflex）、CO₂ 換氣過度恐慌（co2_breath_panic）、潛水反射冷靜（diving_reflex_calm）、安全前置（safety_precondition）、族群恐懼臉孔（population_faces）。
  - **public/diagnostic 分層**：public = 現象機制／生理硬體邊界／L0–L6 映射／誤區校正／可做介入／族群差異；diagnostic（泳者說 X→判斷、A/B/C 診斷、感知探針）**不公開**，sync 時剝離。
- **my-site 接入（commit 3df8b56，CI success，hugo-source）**：
  - `tools/sync_vortex.py` 加 `sync_psychology()`：iterate themes→concepts，只輸出 public 欄位（drop diagnostic），寫 `data/vortex/psychology.yaml`。已驗 0 diagnostic 洩漏。
  - `layouts/vortex/vortex-psychology.html` master-detail 頁（重用 vortex.css/vortex.js，左 rail 按 theme→concept、右 panel 渲染現象/邊界/誤區/介入/族群/來源/flow nav）。
  - `content/vortex/psychology/_index.md`（layout: vortex-psychology）。
  - **首頁入口卡**（`vortex-home.html`「更底層·感知的地基」section，現有 `.vx-toc-row` 樣式，主題數動態讀 data）——孤兒頁→真正接入導覽。
- **三關校正沒過清單（剔除 4 條，不收）**：US poll 百分比🟠（二手委託民調）、FWAQ 98.2%/α=0.831（反問不過：量表內部信度非教學可用結論）、Wolpe 90%🟡（舊文獻過度精確）、US 4.3%/40%🔴（待查）。三處 🔵 反推防護：perception_masking 標🔵附研究空白註、diving_reflex 附安全前置、呼吸介入限低強度（淺水昏迷風險）。

### 已完成——心理層 8 dossier 系統性引用查證 B1–B4：4 處誤歸因/誇大結果攔截 + 全數文獻 🔴 收斂（2026-06-16）

> 觸發：用戶指示「先做完整研究、把心理部分整理好，再看怎麼接入 vortex 網站」。先做研究層完整化（網站接入留待 Phase 2）。分 4 批逐檔查證每一條 🔴 待查引用，每個人名/DOI/PMID 都實際追到 Crossref / NCBI eutils 一手核對，不靠搜尋摘要。**過程攔到 4 處高風險幻覺/誤記，全部更正。**

- **B1（02+04，commit 9df3267）**：02 收斂 5 條（Scott & Gijsbers 1981 PMID 6789949、Hardy/Parfitt/Pates、Hanin 年鑑章節、Masters/Eves/Maxwell 2005 會議論文、O'Leary & Morris 2017 修作者序）；04 把 Teixeira et al. 2020 從 🔴 ResearchGate 升 🟢（PMID 31578934 / DOI 10.1080/17461391.2019.1675768），關閉 🔴02。
- **B2（03+05，commit fdde682）**：03 §2 盛行率溯源——WMH 22 國 2.3% 升 🟢（Wardenaar 2017, PMID 28222820 / 勘誤 28994357），美國 46/64/32–39% 追到 1998 Gallup × Miracle Swimming 委託民調維持 🟠；05 Hall et al. 1998 補 IJSP 29(1):73–89、Simonsmeier 2021 補 DOI 升 🟢，兩個「🔴PMID 待查」關閉。**關鍵辨識：IJSP / IRSEP 等刊物未被 PubMed 收錄，「無 PMID」是制度性而非「待查」——此前誤標待查。**
- **B3（06+07+08，commit cb7f038）— 攔到 3 處誤歸因**：
  - **06 ①** 「more/less successful 隊伍賽前準備」更正歸 **Gould, Guinan, Greenleaf, Medbery & Peterson 1999**（TSP 13(4):371–394, DOI:10.1123/tsp.13.4.371），v1 誤植為 Gould & Dieffenbach 2002（該 2002 篇實為奧運冠軍心理特質，不同主題）。
  - **06 ②** 游泳 PPR 研究作者更正 **Moraes → Richard, Mason, Alvarez-Alvarado, Perry, Lussier & Tenenbaum 2021**（TSP 35(2):97–107, DOI:10.1123/tsp.2020-0023）。**且 v1 誇大結果**——原寫「對表現/動作效能/自我效能/情緒均有正向效果」，實際速度/動作效能/自我效能皆「不顯著」，僅情緒顯著；正確結論是「PPR 對客觀指標效果有限、主要作用在情緒與主觀層面」。Zach 2024 補 DOI:10.32725/sk.2024.004。
  - **07 ③** Masters & Maxwell 2008 更正為 IRSEP 期刊論文「The theory of reinvestment」1(2):160–183, DOI:10.1080/17509840802287218，v1 誤植為「Hirsch 編書章」。Jackson 1995 補 DOI:10.1080/10413209508406962，並更正「PMID 8735997」誤植（該 PMID 屬 Jackson 1996 *RQES* 篇，非 1995 JASP 篇）。
  - **08**：補完 P07–P10 文獻層 🔴——Tucker 2004 40°C（PMID 15138825）、Tucker 2009（PMID 19224911）、Easterbrook 1959（**更正「1959 年無 PMID」誤記，實為 OLDMEDLINE PMID 13658305**）、Miu et al. 2009 HRV（PMID 19059813，補足三位作者）。
- **B4 收尾（本次）**：00 總覽的 Liao & Masters 桌球更正先前已傳播（§54/135/167），G2 已含「感知導向自我對話」第三類——無需再改。各 dossier footer 計數自核對齊（05 🔴6 = 5 編號空白 + 1 量表空白；08 文獻 🔴 歸零，剩 🔴-01~09 九項研究空白 + §4.3 未讀檔一處）。
- **總結**：心理層 8 dossier 的「待查引用」🔴 已全數收斂——剩餘 🔴 皆為**真研究空白**（已逐條標界「目前文獻無此數據」），可作未來實驗設計起點，非未完成查證債。**研究層完整化達成；下一步才是 Phase 2 網站接入評估。**

### 已完成——`隱性_顯性學習.md` 升 v2 + 攔截並更正一處跨檔誤歸因（2026-06-16）

> 承上方批次路線圖剩餘跨檔工程第①項。修 escape-bug + 用 dossier 02/07 素材擴成 v2。**升級過程中強制查證攔到一處重大誤歸因，連帶更正心理層多檔（含本人批次 B 的傳播）。**

- **`Research/感知科學/隱性_顯性學習.md` v1→v2**：原檔整檔一行字面 `\n`（escape-bug）渲染全壞。重寫為 7 節 clean v2：§1 隱性 vs 顯性對照、§2 再投資理論機制核心（Masters 1992 DOI 10.1111/j.2044-8295.1992.tb02446.x；動作 vs 決策再投資 Masters & Maxwell 2008 DOI 10.1080/17509840802287218；Beilock & Carr 2001 PMID 11757876）、§3 類比學習（**正確歸給桌球**）、§4 de-reinvestment=L5→L6、§5 L0–L6 教學映射、§6 研究空白、§7 dossier 連結。
- **⚠️ 攔截的誤歸因（高風險幻覺，自查時抓到）**：Liao & Masters 2001 的著名「analogy learning」研究**是桌球**（正手上旋、「直角三角形」拍路），**不是游泳**。心理層先前把它描述為「游泳第一手實證」，並附**無法核實、疑捏造**的 DOI（10.1080/026404101300149327）、頁碼（369–375）、標題（「…in swimming」）。正確版：DOI 10.1080/02640410152006081，pp 307–319，標題「Analogy learning: A means to implicit motor learning」。游泳應用是**外推**（🔵），非第一手實證。
- **連帶更正的檔**：`00_心理層總覽.md`（3 處，含**本人批次 B 寫的主軸 B 引用**——屬自我傳播的更正）、`07_心流與最佳表現.md`（內文 §250 + 研究空白 §287 + 資料來源 §306）、`_INDEX.md`（§126）、`RESEARCH_PLAN.md`（§123 Masters DOI tb02440→tb02446 修正 + §124 把無法核實的 Liao PMID 11354610 換成已核 DOI）。所有殘留的舊 DOI/頁碼字串都已被包進「⚠️ 更正」說明內，不再作為事實宣稱。
- **游泳專屬類比學習對照研究確認為研究空白**（v2 §6 + 07 §287 已標 🔴），不強行補。

---

### 已完成——新增 Research/心理/ 層：感知優先重讀運動心理學（2026-06-15）

> 目標：補上專案一直缺的「心理」環節。用戶指示「opus 負責規劃給其他做，再做最後整理，資料蒐集多一些」。Opus 規劃 8 個子主題 → 子代理（Claude + 預定 minimax）並行蒐集 dossier → Opus 整合。

**流程與產出：**
- Opus 把心理層拆成 8 個子主題，派 8 個子代理並行蒐集文獻 dossier（每份附 PMID/DOI + 確定性標記 + 游泳第一手 vs 跨運動外推分層 + 與水感框架的連結 + 🔴 研究空白）。
- 子代理在「生成回報訊息」時撞 Claude 限額（回報 token=0），但 **8 份 Write 都已落盤**；查證磁碟確認完整（每份 8–31 個 🔴/研究空白標記），無需重跑。
- Opus 收尾：① 查證並修正 dossier 02 兩個可疑引用（倒 U 曲線 TiCS 2024 DOI 格式錯誤→改用真實標題+PII S1364-6613(24)00078-0；ACTH 研究作者名「Frontaini」是捏造→移除，改用真實標題+PMID 34868421 並補正數據）② 8 份 dossier 從 `_raw/` 升到 `Research/心理/` 正式位置 ③ 寫 `00_心理層總覽.md`（Opus 整合骨架，非第九份 dossier）。

**`00_心理層總覽.md` 的整合價值（單一 dossier 看不到的）：**
- 五條貫穿全部 8 cluster 的主軸：A 感覺水=注意力焦點第三類（2024 Bayesian meta PMID 39480294 推翻 EF 全面優越）/ B Flow↔Reinvestment 軸線與 de-reinvestment（=L5→L6 機制）/ C EMG 悖論心理橋（焦慮過度控制證據最強，但意象 forward model 保留解釋 #2）/ D 動機氣候=感知探索土壤（感知目標語言=精熟氣候工具）/ E 恐懼=「失去動作控制」簽名（接 L0 閘門）
- 心理層 × L0–L6 對照表 + × A/B/C（C 型=全身張力，由 EMG 悖論機制鏈解釋）
- 5 項框架原創貢獻（感知耦合焦點/感知導向自我對話/「水在幫我」可操作指標/感知目標語言=動機工具/de-reinvestment 機制）—— 皆 🔴 文獻空白等級但具生成性
- 6 條跨 cluster 🔴 研究空白

**連帶更新：** `_INDEX.md`（新增 Research/心理/ 區）、`FUTURE_RESEARCH.md` §0.5 EMG 悖論（從「純推測」升級為「兩條有文獻支撐的競爭假說」，引心理層證據）。

**重要連結：** `Research/感知科學/隱性_顯性學習.md` 已存在（v1 stub，2026-04-25，僅 3KB）；dossier 02 + 07 提供大幅擴充素材（再投資動作 vs 決策分離、Liao & Masters 2001 完整方法、Beilock 明確監控假說），可把該 stub 升級為 v2。
> ⚠️ 順帶發現：該 stub 檔內容是**字面 `\n` 而非真正換行**（escape-bug，整檔一行），渲染全壞——需單獨修一次（非本次心理層任務範圍，先記錄）。

---

### 已完成——心理層查證債清理 + 教學對象框架釘入（2026-06-15，第二 session）

> 觸發：用戶檢視心理層問「還有沒有要補的」。先做缺口評估（4 個 haiku 平行讀完 8 dossier），再從最安全的查證債批次動手。

- **教學對象框架釘入 `CLAUDE.md`**：用戶澄清「客群涵蓋全光譜、無單一主客群」（兒童 / 兒童競技 / 青少年競技 / 鐵人三項 / 成人初學；未來加自由潛水成人+兒童）。寫入 CLAUDE.md 專案本質區，明令 AI / 子代理**不得自行推斷主客群**、文獻偏壓某族群只是素材缺口。**起因：缺口評估時一個 haiku 子代理把「成人休閒學習者=主客群」當事實塞進回報，被原樣轉述，用戶糾正——故釘入文件防複發。**
- **08 查證債全清（六條 🔴-P → 全數查證）**：逐條追 PubMed / 期刊原始頁。P01 Tucker, Lambert, Noakes 2006 → PMID 19116437；P02 Noakes 等 2005 → PMID 15665213；P03 → **更正**為 Noakes, Peltonen, Rusko 2001（DOI 10.1242/jeb.204.18.3225，原誤標第一作者 St Clair Gibson）；P04 Paulus & Stein 2010 → PMID 20490545（原誤記來源為 ScienceDirect Topics）；P05 Chambers 等 2009 → PMID 19237430；P06 PMC4152223 = Pappens 等 2014 → PMID 25181542。§七標題改「全數查證完成」。
- **修三處誤歸因**：① §六 🔴-07 漱糖水機制原歸 Tucker 2006 → 改 Chambers 2009 ② P03 第一作者 ③ P04 來源。
- **06 Bauman 兩條 🔴**：Gould, Dieffenbach & Moffett 2002 DOI 查得（10.1080/10413200290103482，運動心理期刊無 PMID），但其主題（奧運冠軍心理特質）與 dossier 描述（區分 more/less successful 隊伍）**不符** → 標為「篇目待原書核對」，不強行對齊以免製造新誤歸因；>X̄ Sydney 2000 訪談確認為**灰色文獻**（Bauman 書中自述，無發表原始資料）。

**心理層缺口路線圖（本 session 評估；批次 A 查證債已完成，B/C/D 待續）：**
- **B 整合缺口**（低風險，🔵 推導 + 可查文獻）：恐懼×動機氣候交互（00 總覽五主軸與 G1–G6 皆漏的整合缺口）、呼吸中斷的認知負荷（swimming-specific，補進 08，解釋水中 RPE 膨脹）、發展軌跡型 flow（07 只談「已達成」flow，缺 L2→L3 / L4→L5 過渡期）
- **C 族群覆蓋**（中風險；因「客群=全部」而從誤判升級為真缺口）：03/04 文獻偏壓兒童泳課+競技隊，缺成人初學 / 鐵人三項 / 青少年競技各自的恐懼·動機特異性，須分族群並列、查無則標 🔴
- **D 補厚單薄段**：07 IPS（僅 3 行就跳「已被取代」）、04 HMIEM（純理論占位無游泳實例）、08 中樞調節（自承二手）、02 Reinvestment 專節壓縮（與前文核心理論重疊約 40%）
- 另：`隱性_顯性學習.md` escape-bug（整檔字面 `\n`）+ 用 dossier 02/07 素材升 v2（見上方心理層主塊）

---

### 已完成——心理層批次 B：三條整合缺口補齊（2026-06-15，第二 session 續）

> 承上方缺口路線圖批次 B。全部建立在已驗證引用之上（🔵 推導明確標界，新數據缺口標 🔴），無憑空斷言。

- **B1 恐懼×動機氣候交互**（跨 cluster 03+04，總覽五主軸與 G1–G6 皆漏的二階整合）：
  - `00_總覽` §1 新增「主軸交互 D × E — 動機氣候調節恐懼的閘門效應」：表現氣候把私下「失去控制」恐懼放大成公開能力判決 → 抬高 L0 閘門；調節變項=知覺勝任感（低勝任+ego 最毒）；低勝任=所有初學族群共同起點，故同一交互在初學族群卡 L0、在競技族群壓縮 L4–L6 再探索（分族群並列，不一概而論）。支持文獻 🟢：Masters 泳者 Frontiers 2025（DOI 10.3389/fpsyg.2025.1574429）、統合分析 DOI 10.3390/ejihpe14040064。
  - `03` 新增「恐懼×動機氣候」小節（接 cluster 04，減敏/暴露須先卸評價威脅才生效）；`04` 新增命題六（互引 00 §1）+ **修正 §命題五原「成人=本框架主要使用對象」**改為「知覺勝任感調節、初學族群最脆弱」（消除與新教學對象框架的矛盾）。
  - 總覽 §5 加 🔴G7（氣候×恐懼交互的泳池實驗數據空白）。
- **B2 換氣的週期性認知負荷**（補進 08）：新增 §1.9「換氣作為週期性認知負荷注入」——換氣是必須與划臂對時的運動任務，未自動化者每次換氣抽走流場感知頻寬→水感節律性閃斷→換氣側水感系統性較差。定位為 C 型的**第二條獨立路徑**（與 §1.2 焦慮肌張力並列，介入方向不同：降喚醒 vs 換氣自動化）。🔵 推導，建立在已引用的雙重任務+Easterbrook 注意力窄化上；量值缺口標 🔴-09。總覽 §3 C 型條目同步改為「兩條獨立機制」。
- **B3 發展軌跡型 flow**（補進 07）：新增「心流的發展軌跡：flow 不是 L6 的專利」——挑戰-技能匹配是相對技能水平的，flow 在每個 L 級皆可發生、內容隨層遷移（L0–L2 控制感初獲 / L3–L4 局部融合 / L5–L6 場共振）。意義：早期 flow=動機燃料（連 04）、教學落點=主動工程化各層挑戰-技能匹配、兒童易進成人初學需更刻意去評價（連 03/04 交互）。🔵 建立在 Csikszentmihalyi 挑戰-技能模型；跨層 FSS-2 實測缺口已在 §6。

**批次 B 全程無新增未驗證 PMID；所有人名/DOI 均沿用已查證來源或標 🔵/🔴。** commit 90f2cbf。

---

### 已完成——心理層批次 C：族群覆蓋分列（2026-06-15，第二 session 續）

> 因「客群=全光譜、無單一主客群」，族群特異性從誤判升級為真缺口。03/04 文獻偏壓兒童泳課+競技隊，補上其餘族群並列。3 條 WebSearch 取得可用來源；查無者標 🔴（素材缺口非受眾界定）。

- **03 新增「族群特異性：恐懼的不同臉孔」**（分族群表）：兒童初學（代際傳遞，🟠 文獻默認）/ 成人初學（疊加社會性羞恥+自我意識+恐慌史，🟢 Educ Sci 2025 DOI 10.3390/educsci15060760）/ 鐵人三項（非怕水本身，怕開放水域情境=有能力泳者賽境 L0 退行，🟠 二手 ~22% Ironman 2004 Grand'Maison，原研究未核）/ 青少年競技（轉表現焦慮，跨指 cluster 02）。教學意涵：四群指向不同介入點，把鐵人/青少年用兒童 L0 水性課介入=族群混淆。加 🔴11/12。
- **04 新增「族群特異性：動機的不同引擎」**（分族群表）：兒童樂趣優先 / 青少年競技流失懸崖（參與 ~11 歲達峰→17 歲谷底女~64%男~45%下降，系統回顧 PMID 29910410 + 連既有 Difernand 2025 存活分析）/ 成人初學目標導向+勝任感脆弱 / 鐵人三項游泳=手段（🔴 動機結構幾無第一手）。加 🔴07/08，footer 條目數更新。
- **族群百分比數字標界**：Ironman 22%、流失 64%/45% 均標 🟠「原始未核」，不當硬數據用。

---

### 已完成——心理層批次 D：逐項覆核，只補真缺口（2026-06-15，第二 session 續）

> 對前 session haiku 評估的 4 個「單薄段」逐一覆核實際內容後判斷——**只有 1 項是真缺口，其餘 3 項評估過時或屬低值重構，不硬補**（避免製造填充內容）。

- **04 HMIEM 游泳實例（真缺口，已補）**：原 §7 純理論占位無游泳實例。新增三層模型（Global/Contextual/Situational）× 游泳情境 × L0–L6 對照表 + **bottom-up 動機修復槓桿**（單次成功 L0 感知體驗反覆累積 → 由下而上修復情境層動機、鬆動「我不是水裡的料」整體層自我認定，連 cluster 07 早期 flow，對成人初學尤關鍵）。🔵 推導，建立在 Vallerand 1997 既有框架，無新增未驗證引用。
- **07 IPS（覆核：非真缺口）**：§7 實含 Loehr + Hanin IZOF + Hardy/Jones/Gould 三源並誠實註明 IPS 已被取代，覆蓋足夠，不硬補。
- **08 中樞調節（覆核：評估過時）**：批次 A 已升級為 Noakes 一手（PMID 9140893 / 15665213 / 10.1242/jeb.204.18.3225 + Tucker 2009），非二手。僅殘 1 個 🔴（Tucker 40°C 閾值原始 PMID），低優先。
- **02 Reinvestment（覆核：不壓縮）**：§5 與「Reinvestment 專節 A–G」確有重疊，但分屬「核心理論條目」vs「深掘附錄」兩種角色；用戶意圖是補缺口非修剪冗長，且壓縮有損 nuance 風險，保留原狀。

**心理層 A/B/C/D 四批次全部收束。剩餘為跨檔大工程（非心理層收尾範圍）：① `隱性_顯性學習.md` escape-bug 修復 + 用 dossier 02/07 素材升 v2；② 各 dossier 殘餘 🔴 的逐條查證（多為研究空白等級，已標界）。**

---

### 已完成——週期化知識研究擴充 + 白話重寫 + 一源兩消費全鏈打通（2026-06-10）

> 目標：外部文獻研究擴充週期化 canonical，加 plain_zh 白話層（學員/家長/教練），並打通 canonical → my-site 呈現 + swim-coach FTS 兩個消費端。承接上方 Phase 1（canonical 建檔）。

- [x] **R1 外部文獻研究**（4 並行 Sonnet sub-agent，嚴守反幻覺）：可用 primary 來源——減量 Mujika 系列（PMID 12840640 / 8775162 / 12439774）+ Bosquet 2007（PMID 17762369）；能量系統 Toussaint & Hollander 1994 / Rodríguez & Mader 2011（跨研究區間不合併，如 400m 有氧 40–84%）；分區 Maglischo 2012《Training Zones Revisited》(J Swimming Research 19:2)；TID Papadimitriou 2025（DOI 10.1007/s00421-025-06064-x）；年度 Hellard 2019（PMC6470949）/ González-Ravé 2022（PMID 36247944, n=1）；LTAD Swimming Canada（windows of trainability **contested**——Ford 2011 PMID 21259156 + van Hooren 2020 批判）。
- [x] **canonical 三檔擴充 + plain_zh**：structure（+swim_annual_structure +swim_youth_ltad）、taper（修掉幻覺「1.62%」→ +2.18% PMID 12439774、補 +2.90/+3.20% PMID 8775162）、zones（+Maglischo 六分區 +三區乳酸 +各距離供能 +TID）。每節點加 plain_zh（白話），source/數字/cert 並排保留。
- [x] **_index.yaml 概念目錄**：28 節點（gist_zh 一句白話 + stages），index↔real id 零死連結。commit 7d03619（已 push remote）。
- [x] **my-site 呈現**：`sync_vortex.py` PERIODIZATION_FILES 加 `_index`；verbatim 搬 4 檔到 `data/periodization/`；`vortex-periodization.html` §1–§6 渲染 plain_zh + §5 加 4 游泳區塊 + 新增 §7 游泳年度結構 §8 青少年 LTAD（contested 警示）。hugo build 綠。my-site commit 31cea81（待 push 觸發 CI）。
- [x] **swim-coach FTS 被動繼承**：vendor/vortex submodule bump ce3a183→7d03619；`build_knowledge_index.py` 加 `_`-prefix skip（_index.yaml 非 FTS 內容）；FTS index 31 列（structure12/taper10/zones9），0 null source_id / 0 _index 列 / 0 重複；新增 swimming 區塊全 FTS 命中；加 2 behavioral test；pytest 73/73。swim-coach commit 6375496（未 push，Phase 3 政策）。

### 已完成——canonical/periodization/ 新 domain：Bompa 週期化收編為唯一真相源（Phase 1）

> 目標：把 Bompa《Periodization》(6th ed.) 週期化知識收進 canonical，成為唯一真相源，供兩個下游消費——my-site vortex 給 ADM 年度計畫補「週期化理論骨幹」、swim-coach 自動學課表能力的知識基礎。架構複製剛完成的 ADM 模式（一源兩消費）。**Phase 1（建 canonical）為本次範圍；Phase 2 vortex 呈現 / Phase 3 swim-coach 唯讀引用 / Phase 4 swim-coach rules schema 提案，後續進行。**

- [x] **Phase 0 來源核對**：5 章正文全讀自正確 body 檔（`XX_Summary_of_Major_Concepts.md`，非僅含參考文獻的 `Chapter_X.md`）。檔對照：11_=Ch5 / 13_=Ch7 / 14_=Ch8 / 15_=Ch9 / 18_=Ch11。每個數字溯源至章節/表格 + 標確定性。修正 Haiku 草稿兩處：taper 改為 41–60%（重負荷 60–90%）/ 8–14 天；macrocycle 3:1 確認正確（Bompa "probably the most common"）。
- [x] **structure.yaml**：年度計畫結構。3 階段（準備/競賽/過渡 + subphases）；4 計畫類型（mono/bi/tri/multipeak，Table 5.1 週數分配，dotted ID `periodization.structure.annual.*`）；macrocycle（2–6 週，3:1 預設負荷型態）；microcycle（4 分類）；detraining 安全表（🟢 Table 8.2 / Mujika & Padilla 2000，swim-coach 休賽/傷停課表關鍵安全參數）。
- [x] **taper.yaml**：賽前減量與達峰（Ch9 / Mujika & Padilla 2003 🟢 / Bosquet 2007）。四變數（量 41–60%主旋鈕 / 強度維持 / 頻率≥80% / 時長 8–14 天）；曲線型態（快速指數 ≈4–5% 為首選 vs 階梯 ≈1.2–1.5%）；達峰窗 7–14 天；游泳應用（文獻 50–90% 量遞減、三週減量 +2.2%、雪梨2000 名次差 1.62%）。
- [x] **zones.yaml**：能量系統強度分區。Table 7.1 六分區（賽配速=zone 2）；Table 11.2 HR/VO2/能量系統對照；Table 11.1 LIEE 六法；耐力週期化三階段；游泳配速分區（🔵 只映射 Bompa 框架不發明百分比）。
- [x] **三項驗證（Python，跑完即棄）**：① 三檔 YAML parse OK；② 跨 domain link 完整——所有 `links.development_stages` 引用（l2t/t2t/t2c/t2w）皆命中 development/matrix.yaml stages[].key，BAD=NONE；③ 22 個 ID 全唯一、全 `periodization.` 前綴，DUPLICATES=NONE。
- **整合點**：ADM matrix T2W 格已寫「48 週年度計畫；一年兩巔峰（春季選拔 + 夏季國際賽）」= bi-cycle，本 domain 提供其週期化理論背景，links 雙向可串。
- **下游待接**：Phase 2 my-site `sync_vortex.py` 加 periodization sync + vortex 呈現層；Phase 3 swim-coach `build_knowledge_index` 收進 L1 FTS；Phase 4 交付 `rules/periodization.yaml` schema 提案（Hang 自填教練參數，A-zone 不外包）。

### 已完成——canonical/development/ 新 domain：ADM 知識收編為唯一真相源

> 目標：把 ADM（Swimming Canada 運動員發展矩陣 / LTD）知識收進 TheVortexProject canonical，成為唯一真相源（一源兩消費：my-site 與 swim-coach 各自消費）。my-site `data/adm/` 為下游 sync 產物。**模組化為本次重點；橋接/呈現（Phase 4）不在此次範圍。**
> **更正（2026-06-10）**：原寫 swim-coach `rules/ltad_stages.yaml`「退役成下游 sync 副本」是錯誤 framing。用戶裁定：swim-coach（教練系統）與網站是兩個不同東西，沒有誰退役；兩邊各自消費同一份 canonical。swim-coach 自動繼承 canonical stages 為另案，rules 判斷值仍人工填。

- [x] **matrix.yaml**：`canonical/development/matrix.yaml`；4 支柱（physical/technical/mental/life）× 5 階段軸（fun/l2t/t2t/t2c/t2w；fun `has_cells:false`）+ 16 cells（`dev.{pillar}.{stage}`）。public.{summary,points} 逐字搬 my-site `data/adm/matrix.yaml`（週期化處方屬正當 prescriptive，全留 public）+ diagnostic null（ADM 無 A/B/C 感知判讀語）。technical 三格 links 串 22 std + 真實 drills/tech/l_indicators。修死連結 Fr28→Fr16。
- [x] **technical-standards.yaml**：`canonical/development/technical-standards.yaml`；附錄 A 技術基準 22 筆（`std.{stroke}.{aspect}`）= 4 式划水（free/back/fly/breast）+ 起跳×2（dive/back）+ 轉身×6（free/back/breast/fly/im-breast/im-free）。public{title/framework/applies_from:t2t/phases.criteria} + diagnostic null。左右鏡像小節（free/back pull+push）合併為單筆（側中性 criteria + note）。links 串「形式↔感知」l_indicators，全用已驗證 ID。
- [x] **驗證（throwaway script，跑完已刪）**：parse OK；cells=16 / stages=5（fun has_cells:false）/ standards=22；zero-drift（16 格 public.{summary,points} vs my-site 源檔逐格逐條零差異）；死連結=0（canonical ID universe 378，link refs 95，差集空）；appendix-a coverage 完整（22 未逐字命中者全為左右鏡像 bullet，已被 4 筆合併記錄語意涵蓋）。
- **下游待接**：my-site `sync_vortex.py` 尚未加 `sync_adm_matrix` / `sync_adm_standards`（Step 6）。~~swim-coach `rules/ltad_stages.yaml` 退役~~（取消——framing 錯誤，見 2026-06-10 更正；swim-coach 自動繼承 canonical 為另案）。

### 已完成——canonical/ 結構化資料層：散文→YAML 模組化（my-site 探索器來源）

> 目標：把 Vortex 主題層散文模組化成 my-site 可掃描 / 可篩選 / 可展開的探索器。canonical-first：結構先進 canonical/（public/diagnostic 兩層），再經 sync_vortex.py 只帶 public 傳到 my-site，diagnostic 留給 swim-coach。

- [x] **教學誤區**（commit 82f6fe0 + 9e68ffb）：6 式 76 條 → `canonical/instructional/teaching-errors.yaml`；public{misconception/physical_reason/evidence/correct_concept/perception_impact} + diagnostic{type}。my-site `vortex-errors.html` 探索器。
- [x] **技術分析**（commit 6ad36ea）：6 式 188 技術點 → `canonical/instructional/technical-analysis.yaml`；全 public（物理層）。my-site `vortex-tech.html` 探索器。
- [x] **L 指標矩陣**（commit 34090b6）：`Technica/技術指標_L級對應框架.md` → `canonical/technica/l-indicators.yaml`；43 indicators（6 levels × 5 strokes，30 格全填）；public{indicator/framework_state/quant_ref/evidence} + diagnostic{failure_signal（6 common 格）/ type（3 格 A/B/C：free.L3.evf=A / back.L4.roll-stability=C / fly.L4.outsweep=A）}。my-site `vortex-matrix.html`（ADM matrix 範式：rows=levels × cols=strokes，aspect chip → 共用 detail panel，泳式 focus 篩選 + deep-link / hash-jump）。
- 下游：my-site commit 3cf6069（Hangsau/cortex，CI green run 27053437843）；sync_vortex.py `sync_l_indicators()` 只帶 public，built HTML 診斷洩漏審查 = 0。swim-coach submodule 未 bump（l-indicators diagnostic 尚未被 vendor 消費，Phase G 再驗）。
- [x] **水感層級**（Phase D）：4 式 `Technica/*水感框架.md` → `canonical/technica/water-sense-levels.yaml`；26 levels（free/back L0–L6，breast/fly pre+L2–L6）。public{description/methods/indicators/quant/stagnation/milestone + 各式特有 four_problems/state_description/fatigue_collapse_four_layers/kaizen/stress_test} + diagnostic{type_diagnosis/type_states/type_training/type_milestones/stagnation_by_type} + 頂層 three_types/appendices。公開層三型/A/B/C 全數淨化：per-stroke 字面替換（如「重新做三型診斷」→「重新確認感知缺陷的主要方向」、移除「（A型）」標記）+ 把 stagnation 內的 A/B/C 型專屬尾段抽出搬到 `diagnostic.stagnation_by_type`；審查 regex（三型|A型|B型|C型|哪型|不論主型|typical_speech|main_problem|chain_breakpoint|failure_trigger）over public = 0 leaks。⚠ 訂正：本 Phase D 只完成 canonical + sync，my-site 呈現頁當時**並未實際建出**（曾誤記為「vxl- 縱向序列卡已建」，但 my-site layouts 從未有該檔，data 一直是孤兒）。my-site `vortex-levels.html` 於 **2026-06-11**（my-site commit 85546b6）才真正建出，設計是泳式 rail + 各級 `<details class="vx-level">` ladder（重用 vortex.js 面板切換，非 vxl- 卡片），並設為首頁第四塊主入口。
- 下游：my-site `sync_vortex.py` `sync_water_sense_levels()` 只帶 public（three_types/appendices/每 level diagnostic 整塊不取），built HTML 診斷洩漏審查 = 0。swim-coach submodule 未 bump（water-sense-levels diagnostic 尚未被 vendor 消費，Phase G 再驗）。

### 已完成——Drills/ 補入 how_to 操作步驟（commit a4ddee1）

- [x] 5 個 `Drills/drills_*.yaml` 全部 125 個動作補入 `how_to` 操作步驟（block list，插在 `purpose_zh` 之後）
- [x] 來源：*There's a Drill for That*（Laurie Sherret），每條過三關校正（符合研究 + 反問 + 反推）
- [x] commit `a4ddee1` 已 push 到 origin/master（524 insertions，純 how_to，0 deletions）

### 同步下游

- [x] **my-site 公開層**（commit ff69013，Hangsau/cortex）：`data/vortex/drills.yaml` 經 `sync_vortex.py` 的 `sync_drills` 合併重生；`vortex-drills.html` 渲染 how_to + 「要去感覺什麼」（`perception_goal` 改框）、移除 `failure_signal`（什麼是錯的）與成功/失敗對照、加 `#drill-<id>` 錨點；`vortex-explorer.js` drill chip 改為可點連結（對得上 `name_zh→id` 就連到 drill DB 卡片）。CI 綠、已部署
- [x] **swim-coach 診斷層**（commit 9a1fed3）：`vendor/vortex` submodule bump 到 `a4ddee1`
- 公開層原則重申：drill 內「要去感覺什麼」（perception_goal）屬可公開的感知目標；「感覺錯了是什麼樣」（failure_signal）只留在 canonical 診斷層，不上公開網站

---

## 當前狀態（2026-06-05）

### 內容修正
- [x] **物理數值/歸因三關校正回原始資料（2026-06-05，配合 my-site explorer 沒過清單）**：
  - 波阻定律 `F ∝ v⁴` → `F ∝ v³`，並改為「接近競速時約佔總阻力 25%（低速時較低）」（`Bridge/自由式感知橋接.md` + `Instructional/自由式深度技術分析.md`）
  - 小指轉朝下入水「阻力降低約 9.5%」→ 改為「有助降低入水阻力（教練觀測，主要見於 hip-driven 自由式，非通用物理量）🟠」，移除偽精確數字（`Bridge/自由式感知橋接.md`）
  - PMID 24290609 歸因修正：`Arellano, Pardillo & Gavilán 2013` → `Atkison et al. 2014`（WebFetch PubMed 確認真實作者；`Bridge/水下蝶腳感知橋接.md` + `Instructional/水下蝶腳技術分析.md` ×2 + `Instructional/水下蝶腳教學誤區深探.md`）。註：誤區深探 line 90 一處 `Arellano 2013`（無 PMID）依高風險歸因規則暫留不動
  - 蛙式「約 29% 體重出水」無可信來源 → 改為「上身過度出水（具體出水比例待查 🔴）」（`Instructional/蛙式深度技術分析.md` ×2）
- [x] `Bridge/自由式感知橋接.md`：刪除頭部位置的「頭頂放水瓶（Gary Hall Sr.）」教練觸發條件——頭頂水瓶是臉朝上的平衡訓練（仰式），自由式臉朝下且轉頭換氣放不住，屬仰式訓練誤掛到自由式。保留「蛙鏡鏡片不超過水面基準線」這個自由式有效視覺參考。此錯誤自 initial commit 起就存在，之前的口頭糾正未寫入檔案，導致重新生成 my-site explorer YAML 時再次出現；同步修正 my-site 兩層副本。

### 已完成——Drills/（新建）

- [x] `Drills/drills_freestyle.yaml` — Fr1–Fr24（24 個動作，含 Vortex 感知層標注）
- [x] `Drills/drills_backstroke.yaml` — Bk1–Bk26（26 個動作）
- [x] `Drills/drills_breaststroke.yaml` — Br1–Br34（34 個動作）
- [x] `Drills/drills_butterfly.yaml` — Fl1–Fl31（31 個動作，含水下蝶腳標注）
- [x] `Drills/drills_sculling.yaml` — Sc1–Sc10（10 個划水感知動作）
- [x] `Drills/DRILL_INDEX.md` — 完整索引（Schema / L級對應 / ABC型 / 快速查找）
- 來源：*There's a Drill for That*（Laurie Sherret），每個動作均有 `perception_goal`、`success_signal`、`failure_signal` 感知層標注

### 已完成——my-site 網頁（對應）

- [x] `data/vortex/drills.yaml` — 125 個動作合併檔（供 Hugo 讀取）
- [x] `layouts/vortex/vortex-drills.html` — 可篩選動作資料庫（泳式/L級/類別/ABC型四維篩選）
- [x] `static/css/vortex.css` — 新增 vxd-* 樣式（卡片 / 篩選鈕 / 感知行 / 分類/ABC型徽章）
- [x] `vortex-home.html` — 首頁加入動作練習資料庫入口
- [x] commit + push 到 Hangsau/cortex，CI 已觸發

---

## 當前狀態（2026-04-17）

### 已完成——Instructional/

- [x] 四式深度技術分析（自由式 / 仰式 / 蛙式 / 蝶式）
- [x] 出發與轉身技術分析（查證深化版）— Swimming Canada ADM + 實證文獻 + 背→蛙三種轉法比較（PMC7918682）+ 機制說明；剩餘 🔴×7 均確認為研究空白
- [x] **水下蝶腳技術分析.md**（獨立建立，深化版）— 壹～陸章；波動力學 / 渦流回收 / Strouhal / 踢腿力學 / 踝關節量化 / 代謝穩定性；剩餘 🔴×2
- [x] 自由式回臂入水教學誤區.md
- [x] 仰式水下動作教學爭議.md
- [x] 蛙式教學誤區深探.md
- [x] 蝶式教學誤區深探.md
- [x] **水下蝶腳教學誤區深探.md**（13條，外部來源全查証）
- [x] **出發與轉身教學誤區深探.md**（查證版，9條全查證，🔴×4 保留待深探）
- [x] **自由式教學誤區深探.md**（2026-04-17）— 23條全補完；7節；4條🔴查證完成；最終品質確認（USRPT 作者修正等）

### 已完成——Technica/

- [x] 水感指南.md（理論基礎 Part 1–6，原完整指南拆分而來）
- [x] 自由式水感框架.md（L0–L6 + 附錄，原完整指南 Part 7 提取）
- [x] 技術指標 L 級對應框架
- [x] 仰式水感框架 v4.2 / 蛙式 v5 / 蝶式 v2
- [x] **自由式水感框架.md**（2026-04-16）— 從完整指南第七部分提取；三型定義改為感知層面語言；A型確立為「分不出手跟水的互動」；四式框架齊全

### 已完成——Bridge/

- [x] 自由式感知橋接.md
- [x] 仰式感知橋接.md
- [x] 蛙式感知橋接.md
- [x] 蝶式感知橋接.md
- [x] 出發轉身感知橋接.md（完整版，2026-04-17）— 8 感知時刻 + IM 轉身（背→蛙三種轉法感知 + 蝶→背）+ Pullout 三技術感知差異 + 三型識別 + 指導語速查
- [x] **水下蝶腳感知橋接.md**（2026-04-16）— 7感知時刻 + 三型識別 + 疲勞崩潰 + 指導語速查 + SQ應用

### 已完成——Research/感知科學/

- [x] 因果倒置假設.md（主張A精確化 + L5 修訂）
- [x] 動態系統理論.md
- [x] 內臟感知與迷走神經.md
- [x] 神經學對照組三點座標.md
- [x] 感知量化SQ框架.md

### 已完成——Research/其他 + Observations/

- [x] RESEARCH_PLAN.md / FUTURE_RESEARCH.md / _INDEX.md
- [x] Observations/ 三份（L0漂浮三態診斷 / 小划手板實驗 / 指令層次設計）
- [x] **機械感受器.md**（2026-04-17）— 四類皮膚感受器特性 + 水環境影響 + 側線演化對比 + 訓練工具悖論（划手板/阻力手套）+ L級框架連結 + A型失敗神經說明；🔴×3

---

## 缺失/待建立（優先順序）

### 確認研究空白（不再追查）

- [x] **水下蝶腳技術分析 🔴×2**（2026-04-17 確認）
  - 膝蓋角度 30–40° vs 60–70°：假說合理（下踢前 vs 上踢峰值），無單一研究同步確認，**確認為研究空白**
  - Strouhal 縱向訓練後變化：現有文獻僅橫斷面描述，無縱向追蹤，**確認為研究空白**

### 中期（研究層擴充）

- [x] Research/感知科學/機械感受器.md（2026-04-17 完成）
- [x] Research/感知科學/感知學習.md（2026-04-17 完成）
- [x] Research/感知科學/feedforward機制.md（2026-04-18，整合自 Talos feedforward_mechanism.md）
- [x] Research/感知科學/隱性_顯性學習.md（v1 stub 已存在，2026-04-25，commit 33e49d8）— ⭐ 可用 Research/心理/02 + 07 的豐富素材升級為 v2；另需修 escape-bug（整檔字面 `\n`）
- [x] Research/心理/（2026-06-15 完成）— 8 份 dossier（注意力焦點/喚醒焦慮/水中恐懼/動機/意象/自我對話/心流/感知-生理）+ 00 Opus 整合總覽；感知優先重讀運動心理學，補上專案缺的心理環節
- [x] Research/物理現象/渦流回收.md（2026-04-18 完成，Talos 輔助研究）— 6 篇文獻全查證；🟢 Hochstein 2011（UUS 再捕獲）/ Takagi 2014（划水 wake capture）/ Garayev 2021（螳螂蝦跨物種）；🔴×3 待補
- [x] Research/物理現象/推進力理論演變.md（2026-04-18 完成，從 raw/notes 整合）— 阻力/升力/現代三階段；「找靜水」邏輯謬誤；🔵×2 🟡×4 🟢×1；連結 渦流回收.md / 機械感受器.md / 誤區深探
- [x] Research/物理現象/自然頻率.md（2026-04-25 完成，Talos + Claude 協作，v1 committed，c500f7b）
- [x] Research/物理現象/彈性蓄能.md（2026-04-25 完成，Talos + Claude 協作，v4 committed）

### 長期（需累積素材）

- [ ] Observations/ 更多教學案例（需實際教學素材）
- [ ] SQ框架最小可行觀察計畫執行（見感知量化SQ框架.md）

---

## 下一步建議

### 最高優先——只剩 `udk.kick-initiation` 一格，而它要的是一次範圍裁決，不是資料

**先前列的四個「待決事項」現在全部處理完**（2026-09-03 四次更新後重寫，舊清單保留在下方僅供追溯）：

| 舊編號 | 狀態 |
|---|---|
| a（`>40°` 門檻＋相位歸屬） | ✅ **已解，但不是用原先設想的方式**。使用者裁決：不去取得 Willems 2014 全文，門檻直接刪除，相位兩說並列。原判斷「否——取得全文前無法定案」是**把量化驗證當成唯一出路**，而本圖譜本來就不是量化處方 |
| b（蛙式髖內旋 vs 外旋） | ✅ **已解，但問題本身被否定**。使用者裁決：「他的動作就是一個有衝突的動作」——這不是待裁決的證據衝突，是動作的固有性質。已改寫為兩向並列 ＋ 四條辨識規則。原建議的 `claim_status: disputed` 沒有採用（`disputed` 表示庫內尚未判定，但這裡已判定為「兩向皆真」） |
| c 之「結構決策」半（flip／wall-rotation） | ✅ **已解，前提是錯的**。不需要新參考系，見上方錯誤 8 |
| c 之「補量測」半 | ✅ **從四格降為零格，四格沒有一個是量測問題**。`breaststroke-pullout`（錯誤 11）、`udk.down-to-up-transition`、`starts-turns.underwater-dolphin-kick`（錯誤 12）都是翻書就有並已寫完；`udk.kick-initiation` 是範圍未定案 |
| c 之 `underwater-dolphin-kick` 分母 | ✅ **已決：分母維持 59，除名提案撤回**（見錯誤 10），且該格已於本日補上內容，起跳轉身 13/13 |

**「三個相位缺關節層量測」這句話現在零個成立。** 先前這裡寫著「一次水下側視高速拍攝可全數回答」，並列了貼標記、≥100 fps、三種下水條件的拍攝協議——**那份協議已整段刪除**，因為它要回答的三個問題裡，兩個翻書就有答案（都已寫完），第三個根本不是量測問題。

**唯一剩下的一格：`udk.kick-initiation`，要的是一次範圍裁決。** 它的獨有內容是**起踢時機**（速度交叉點，群體起點 1.9–2.2 m/s，`udk.tech.17`／`tech.29`），自變項是速度不是關節；若只寫關節組成會與 `down-kick` 重複。唯一可能的獨有關節內容是 Ch 22 第 188 行的「全程頭與手臂維持超流線、動的只有髖膝踝」——但 `udk.streamlined-glide` 已有四筆擁有超流線組成，要寫必須先釘死兩邊的擁有權分工（本專案 W10–W12 已建立過這種分工表的作法）。**這是撰寫範圍的判斷，不需要任何新資料。** 若判定不足以獨立成筆，正確處置是把它登錄成明寫的「本層無獨有內容」而不是留白——`breast.leg-outsweep` 是同型先例。

**判別法（本專案已用四次，中間三次都用錯）**：問「這個相位裡有哪些關節在動」——素材答得出關節名就是問法或**查找**的問題，只答得出距離、速度、時機、策略才是量測問題。**錯誤 11、12 顯示這條要配一個強制前置動作才有用：判定「答不出關節名」之前，必須實質檢索 `resources/books/` 一次，不能只憑既有 canonical 素材下判斷。** 同一個錯誤在同一天被抓到三次，代表它不是偶發——**往後任何一格要標成量測缺口之前，先翻書，並在該格的理由欄寫明翻過哪一本哪一章；沒寫來源的「缺量測」一律視為未查。**

**~~第二條待辦（錯誤 13 帶出來的）：把 `cross_ref` 契約檢查擴到 `diagnostic` 層。~~ 已完成（同日）。** `validate.py` 的主迴圈原本只對 entry 頂層與 `public` 跑 E006／W001／W006，`diagnostic.cross_ref_ids` 的斷鏈完全沒有人檢查；本輪是靠手動 grep 才確認目標存在。現已改成對 `("public", "diagnostic")` 兩層迴圈檢查。**全庫實測：6 個 `diagnostic.cross_ref_ids` 區塊納入檢查後全部可解析，0 個 `diagnostic.cross_ref` 自由文字，WARN 維持 599、ERROR 維持 0** ——盲區補上但沒有既存債務。

**補這條時挖出第二個盲區：`tests/test_validate.py` 的測試框架自己重寫了一份 driver 迴圈，不是呼叫產品端那份。** 第一次跑新增的迴歸測試是紅的，產品端已經改對了、測試框架仍只跑 entry 與 `public`。也就是說**產品端加一層而框架沒跟上時，那一層在測試裡永遠是零覆蓋，而且測試全綠**。兩邊都已補上層別清單，並在框架該處寫明它是產品主迴圈的鏡像。新增迴歸測試 `test_unresolvable_cross_ref_id_in_diagnostic_triggers_e006` 釘住這件事（tests 211 → **212 passed**）。這是「commit + tests pass ≠ 實際生效」的又一個實例，只是這次反過來：**改對了，但測試證明不了它改對了。**

**可推廣的一條**：**當一項待辦被標成「需要外部資料才能定案」時，先問這筆內容是否真的需要那個精度、以及那個資料是否其實已經在手上。** a 卡在「要幾度」、b 卡在「哪個方向對」、flip 卡在「要不要換框架」、pullout／down-to-up-transition／underwater-dolphin-kick 卡在「以為要新量測」——六者的共同結構是**把可寫的內容誤設成待取得的資料**。六個都在改問法或翻書之後當場可寫。

---

<details>
<summary>舊清單（2026-09-03 裁決前）——保留供追溯</summary>

(A)(B)(C) 三組把相位覆蓋推到 **52/59**、(D) 組把介入層推到 **7 筆**。兩條線現在都碰到同一種天花板：**再往上不是「多派一批」，是要先做決定或先補量測。** 沒有任何一項可以直接發包。

**四個待決事項，按建議處理順序**：

1. ✅ **已完成（`acf22e8`）：taxonomy 缺口兩個一次補完，31 → 33。** ⚠ **但本項原寫的理由是錯的（錯誤 7）**：「前者卡住 `breast.tech.15` 進不了介入層」不成立——那是**來源方向衝突**（兩筆 published 需求依解剖教科書歸給髖**外**旋 vs 單一 🟠 教練觀測主張髖**內**旋），補詞不會解鎖。實際採用的是結構理由。詳見本檔最上方一段與 `plans/D組_介入層素材盤點.md` §5。回填檢查也做了：唯一標了缺口的記錄（`udk.terminal-down-kick.*`）其素材**不足以**把 `hip.adduction` 掛進 `action_ids`（素材只說「還可能包含」內收，沒量到），因此只改敘述不改 `action_ids`，ID 不改名（穩定鍵）。
2. ✅ **已完成（`d2d7d38`），但不是微 diff，查下去比預期深。** `udk.tech.28` 已改寫（mechanism 🟢→🔵、移除不支持該句的 source_ids、加 `cross_ref` 指回介入層）。順帶的來源衛生變成**刪掉兩筆假來源**：`src.pmc9402090-a` 是複合顯示字串且 identifier 錯掛 pmid，`src.sciencedirect-2014` 查證後就是 Willems 2014 本人——後者害 `udk.tech.14` 把**同一篇論文排成兩條獨立證據**。另外查全文拿到一條庫內原本沒有的陰性結果（增加蹠屈**未**提升游速與效率），據此推翻了 `udk.tech.14` 原本「蹠屈越大推進力越大」的 🔵 推導。**新增兩項未動待辦見本檔最上方（`udk.tech.15` 的相位歸屬與 >40° 無來源門檻，需 Willems 2014 全文）。**
3. **相位覆蓋的三個 (D) 類缺口需要補量測**（`udk.kick-initiation`／`udk.down-to-up-transition`／`starts-turns.breaststroke-pullout`）——庫內沒有關節層素材，要寫必須先蒐證。這是研究工作不是填充工作。
4. **相位覆蓋的 (E)(F) 需要結構決策**——`starts-turns.flip`／`wall-rotation` 是剛體空間重定向，不改變體節間角度，要覆蓋得引入新參考系或新需求類型；`starts-turns.underwater-dolphin-kick` 與 udk 七相完全重複，**除名會把分母 59→58 而分母已印在 my-site 公開頁上**，改分母要連帶改公開文案。

**1、2 清完後，實際剩下的順序**（2026-09-03 更新）：

| # | 項目 | 需要什麼 | 能不能派工 |
|---|---|---|---|
| a | `udk.tech.15` 相位歸屬（上踢 vs 下踢）＋ `>40°` 無來源門檻 | Willems et al. 2014 全文（PMID 24984154，非開放取用） | 否——取得全文前無法定案，猜就是造假 |
| b | 蛙式「腳尖朝外」的髖內旋 vs 髖外旋方向衝突 | 裁決。一邊是兩本解剖教科書 ＋ 兩筆 published 需求，一邊是單一 🟠 教練觀測（自註非學術控制數字） | 否——這是裁決不是撰寫。W7 `fly.entry` 的 `disputed` 前例可套：**兩邊並列、標 `claim_status: disputed`，不選邊** |
| c | 上方原 3、4 兩項（補量測、結構決策） | 見下 | 否 |

**b 的處理建議**：不要因為「有兩本教科書」就直接判 `breast.tech.15` 錯。教科書支持的是**髖外旋能造成腳掌朝外**，不等於**蛙腿翻腳不需要髖內旋**——這兩個命題可以同時成立（不同相位、不同起始髖屈曲角度下，同一條腿可以先內旋再外旋）。要判的是「素材各自在講哪個相位、哪個起始位置」，而現有素材都沒有明確寫。**在拿到相位化資料前，`disputed` 並列是唯一誠實的狀態。**

**不建議的做法**：為了把介入層數字做大而降低門檻。(D) 組的判定不寫清單（`joint` 類 6 點明文寫「本條不對介入方式下結論」、starts-turns 膝角度兩點的結論是反處方、fly.tech.25 無來源無 evidence 區塊）都是**素材本身就沒有到介入層**，硬塞就是 (C) 組錯誤 5 的反向版。

</details>

---

### 上一輪的規劃記錄——Step 17：W4 四區圖譜填充（2026-09-02 起，已由 (A)–(D) 四組執行完畢）

C 類 39 條蒐證與裁決已全部完成，W4 的前置條件（相位 registry、`derived_from_ids` 橋、`evidence-gap` 代價）也都清空。Step 17 是**把四份證據包的裁決結論寫成 `canonical/movement/` 條目**，不是重新研究。

**執行順序（一區一個 gate，不並行）**：shoulder-arm（14 條，證據包最厚）→ ankle-foot（3 條，已有 W2 pilot 切片可比對）→ hip-knee（5 條）→ spine-neck（12 條）。每區寫完先跑 `python tools/validate.py` 與人工 gate，通過才進下一區。

**每份證據包文末的「對 W4 的直接輸入」段落是唯一派工依據**，它已列好三份清單：可直接產出 demand、不得落成 demand／intervention、數值處理規則。寫的人不需要回頭讀三層檢索過程。

**四批累計的跨區硬規則（寫 demand 前必須內化）**：

1. **零條原封不動通過**——39 條 C 類主張沒有一條可以照抄進 canonical。預設動作是改寫，不是引用。
2. **數值一律不進 demand**，只能以定性條件式存在，且必須連同量測方式與終點一起寫（Strzała 的 r=0.35、Jagomägi 的 11.1%、FoFS 的 25–30°／0.12 s 都適用）。
3. **canonical 不得出現「沒有／零」的絕對運動學宣稱**，一律改寫為「非主要機制」＋條件（BR-40、BF-35）。
4. **不得出現未附正負向與參考系的「同側／對側」**（FR-10）。
5. **`body line`／`racing streamline`／`hyperstreamline` 三詞不得互換**（BR-43、ST-09）。
6. **凡引用相位一律綁 `phase_model`**（W017），同一條目內不得混用兩套分期；蛙式與蝶式在 SoSF 與 FoFS 各有一套。
7. **`evidence-gap` 條目必須配 `action_status: do-not-prescribe` 且 `dosage_source_ids` 為空**（W016）。
8. **傷害終點與效能終點分屬不同條目，不得互相引用**（ST-09 的教訓）。

**兩個待決欄位已於 2026-09-02 定案並落地（Step 17 前置，原規劃在 Step 21，理由同 W3 gate 提前定案 `derived_from_ids`：欄位晚於填充定案就是百筆返工）**：

- **`action_reference_frame`**（受控，`joint-local`／`body-fixed`／`poolside-fixed`）——第 3 批 FR-40 的產出。宣告本筆 `action_ids` 是以哪個基準成立的。`joint-local` 是唯一可寫關節角度需求的取值，代價是 `source_ids` 非空，豁免只有 `action_status: do-not-prescribe`（誠實宣告待驗證候選，與 W016 對 evidence-gap 同邏輯）。`poolside_direction` 降為輔助觀察欄，三種取值都可並存帶它。**demands[] 必填**，由 W018 強制。
- **`measurement_conditions`**（list，六個必填子鍵：`source_id`／`quantity`／`value`／`conditions`／`endpoint`／`extrapolation_boundary`）——第 4 批 FR-44 的產出。條目文字一旦出現量化主張（百分比／角度／秒數／r／d）就必填，由 W019 強制；正則刻意排除裸數字，`n=15`、`L0–L6`、`2D／3D` 不觸發。`endpoint` 同時是「傷害終點與效能終點不得互相引用」（ST-09）的落點。

契約寫在 `canonical/_taxonomy.yaml#fields.action_reference_frame` 與 `#movement_measurement_contract`，執行者是 `tools/validate.py` 的 W018／W019，兩邊必須同時改。三筆既有 demand 已回填（皆 `joint-local`），`tests/test_movement_atlas.py` 加 19 條測試涵蓋正反案例，211 tests OK、validator 0 ERROR。

**順帶修掉的既存漏洞**：`phase_model` 在 Step 16.5 登錄 taxonomy 時漏收進 `tools/build_indices.py` 的 `TAG_FIELD_ALIASES`，導致它在 `indices/tag_reverse_index.json` 永遠是空 list——即該欄位註記寫的「使用數以反向索引為準」是假的。已與 `action_reference_frame` 一併補上，兩欄現在都正確反查到 3 筆 demand。

**併案項**：BF-32（第 3 批）與 BF-36（第 4 批）是同一個蝶式體波的兩種錯誤寫法，W4 應併為同一則體波規範條目。

**派工**：Step 17 起仍走 codex（訂閱制獨立池，Sonnet sub-agent 與主 session 吃同一個 5H 配額）。但 W4 是**寫 canonical**，不是產出 plans/ 文件——`git diff` 驗收範圍與前四批相反，須逐欄檢查 `evidence_profile`、`certainty`、`action_status`、`phase_model`、`derived_from_ids`，以及 public／diagnostic 分層（E010 是 ERROR 級）。

### 呼吸章的後續（2026-08-11 起）

章節骨架已立、內容已上站，剩下的是把它接回既有軸線。按優先序：

1. **感知線的實質接續**——本章刻意把感知線留給 drills（FrBr1–FrBr4），但那 4 個 drill 是舊有的，還沒按本章 `framework.grading` 的 L0–L2 分級對過帳。下一步是回 `Drills/freestyle.yaml` 檢查這 4 條的 L 級標記與本章是否一致，不一致的以本章為準（框架比 drill 晚寫，drill 那邊沒有這條線的概念）。
2. **心理層互指**——`regulation.yaml` 的喚醒調節線與心理層既有的水中恐懼／喚醒調節／迷走張力是同一條線的兩端，目前只有單向文字提及，還沒建 `cross_ref_ids`。兩邊都要加，否則從心理層那頭進來的人找不到呼吸協議。
3. **本章的 W002／W011 補完**——本章貢獻了新的 `source` 顯示字串（未遷 `source_ids`）與 🟠 條目，併入 S3c／S6 批次處理即可，不單獨開輪次。
4. **自由潛水擴充時的邊界**——`framework.boundaries` 已預先立了「自由潛水是另一個脈絡」總則。未來真的寫自由潛水內容時，兩邊結論要各自標適用脈絡，**不得共用本章的 CO2 耐受與安全結論**（本章的立場是水下憋氣一律禁止，自由潛水脈絡下規則不同，混用會出人命）。

### 最高優先——canonical 資料契約升級 S1–S5（2026-07-25）

分段規劃如下。**S1 先行**：其驗證器跑完會產出真實錯誤清單，那份清單才是 S2/S3 的正確定量依據；現在直接承諾整套遷移是矇眼估工。

| 段 | 內容 | 性質 | 派工 |
|---|---|---|---|
| S0 | 提交 CLAUDE.md 規範 + 本缺口條目 | 文件 | ✅ 已完成 2026-07-25 |
| S1 | `_taxonomy.yaml` + `_sources.yaml` 空殼 + `tools/validate.py` + `tests/` | 純機械，零內容風險 | ✅ 已完成 2026-07-25（commit a04df0a） |
| S2 | `category` 36 個值：先決定教學類別 vs 健康傷害類別（`A-`~`F-` 前綴）是否拆欄位，再談歸一與 alias | 需領域判斷 | ✅ 已完成 2026-07-26（不拆欄位，改 per-value `scope`；新增 E008/E009/W010；my-site 硬編標籤字典全清） |
| S3a／S3a-2／S3b | 來源註冊表建置 + 證據分層契約 + W009 歸零 | 最大宗 | ✅ 已完成 2026-07-26／27（476 筆 `src.*` 註冊；W009 270→0；新增 W011／E010／E011） |
| S3c | 476 筆已註冊來源補 DOI／PMID／ISBN + 查驗日（W003 的解） | 機械查詢 | 可派工 |
| S3a-3 | W002 剩 111 筆（多為 `injuries.yaml` `references[].citation`）→ `source_ids` | 純遷移 | 可派工 ⚠ 改 `canonical/health/drafts/` 再 build |
| S4a | 校正驗證器誤判 + 補 fail-closed | 機械 | ✅ 已完成 2026-07-25（6ae575e、634b298） |
| S4b | injuries 的 **20 筆** `*_link` 散文欄位加 `*_link_ids` 機器鍵（**不**拆成 ID 陣列，同 S4c 的「加欄位不換內容」） | 需讀內容判斷 | ✅ 已完成 2026-07-26（W004 20→0，新增 E007/W007） |
| S4c | **W001 = 61 筆** `cross_ref` → 穩定 ID（新增 `cross_ref_ids` 機器鍵；節號類列為遺留債） | 機械為主 | ✅ 已完成 2026-07-26（W001 61→0，新增 E006/W006） |
| S5 | `tools/build_indices.py`：四視圖（內容／tag 反向／來源反向／缺口報告） | 機械 | ✅ 已完成 2026-07-27（770 records／476 sources／7 tests） |
| S6 | public/private 匯出隔離（hub P4 前置）+ W011 63 筆補 `observation_basis` | 需分層判斷 | 未規劃 |

**風險與預案**：S3 是唯一有資料損毀風險的一段（動 164 筆條目內容欄位）。對策＝`source_display` 保留原文字不刪，遷移只做「加欄位」不做「換內容」，任何時候可回退。S2 的歸一會改變既有 tag 值，須先跑「哪些條目會受影響」的預覽再動。

**驗收**：`python tools/validate.py` 綠燈 + 缺口報告產出 + `build_knowledge_map.py` 仍能跑通且 `KNOWLEDGE_MAP.md` 無非預期 diff。

#### S4a 驗收與當前基線（2026-07-25，commit 634b298）

`python tools/validate.py`：**2 ERROR / 645 WARN**；`python -m unittest discover -s tests`：**28 tests OK**。

| 代碼 | S1 初測 | 現在 | 說明 |
|---|---|---|---|
| E001 缺 id | 6 | **0** | 全是驗證器誤判——`l-indicators.levels[]` 用 `key` 是 Vortex 既定慣例（詞彙定義表用 `key`、內容條目用 `id`） |
| E003 斷鏈 | 108 | **2** | ~70 筆是同一誤判（`links.development_stages: l2t` 是 `matrix.yaml stages[].key` 的合法詞彙值，不是條目 ID）。剩 2 筆是真斷鏈 |
| W001 cross_ref 自由文字 | 61 | 61 | 未動，S4c |
| W002 🟢/🟡 缺 source_ids | 88 | 88 | 未動，S3 |
| W003 孤兒條目 | 473 | 476 | ⚠ 差 3 未解釋（撞配額前沒查完） |
| W004 `*_link` 散文無 ID | — | **20** | 新增檢查揭出的真債（見下） |
| W005 未知 links 子鍵 | — | 0 | 新增，堵住 fail-open |

**S4a 過程中攔截的一次品質事故**：第一版 S4a 把 `mechanism_link` / `technical_link` / `perception_link` 歸為「自由文字類，跳過驗證」，等於讓真實的連結債從報告中消失；且未知 `links` 子鍵走 `else` 靜默放行（fail-open）。已要求補 W004/W005 修正。**教訓：驗證器的「誤判修正」與「把問題改成低風險類型」只有一線之隔，每次縮小檢查範圍都要問「這是誤判，還是把債藏起來」。**

**剩餘 2 筆 E003**（真斷鏈，可直接修）：`canonical/periodization/structure.yaml` 條目 `periodization.structure.gas` 的 `links.related` 用短名 `macrocycle` / `microcycle`，應為 `periodization.structure.macrocycle` / `periodization.structure.microcycle`。

**S4b 的 20 筆定位**：全在 `canonical/health/injuries.yaml`（三個欄位各 44 次出現、共 132 處，其中 112 為 null，20 有散文值）。⚠ **`injuries.yaml` 是 `tools/build_injuries.py` 產生的 promoted artifact，不可直接改**；一律改 `canonical/health/drafts/*.yaml` 後重跑生成器。

~~**S2 待用戶裁定（阻塞中）**：`category` 的 36 個值混了兩種語意……要拆成兩個欄位，還是保留單欄位用命名空間前綴？~~ → 已於 2026-07-26 解決，見下方「S2 驗收」：**不拆欄位**，改用 per-value `scope` + `domain_of()`。

#### S4c 驗收（2026-07-26）

`python tools/validate.py`：**0 ERROR / 584 WARN**；`python -m unittest discover -s tests`：**42 tests OK**（原 28 + 新增 14）。

**資料契約決定（不可回退成陣列）**：`cross_ref` 維持自由文字顯示層，**逐字不動**；新增 `cross_ref_ids`（list of string）當機器鍵。理由：下游 `my-site/layouts/vortex/vortex-database.html` 第 103 行把 `cross_ref` 當純字串渲染（`{{ with .cross_ref }}{{ . }}{{ end }}`），改成陣列會在線上印出 Go slice 字面值 `[a b c]`。語意約定：`cross_ref_ids: []` = **已檢查、確認無 ID 可連**；欄位缺席 = **尚未處理**（觸發 W006）。

**61 筆的實際分類（重新統計，與用戶估計不符處已標出）**：

| 項目 | 用戶估計 | 實測 | 差異說明 |
|---|---|---|---|
| 分佈檔案 | 全在 `teaching-errors.yaml` | **45 在 `teaching-errors.yaml` + 16 在 `technical-analysis.yaml`** | ⚠ 估錯。S4c 範圍依「W001 = 61 筆」這個錨點，兩檔都做了；只做 45 筆會留 16 筆警告 |
| 內嵌可解析 ID | 26 | **27**（teaching-errors 12 + technical-analysis 15） | 多 1 筆 |
| 節號／散文指向 | 35 | **34**（teaching-errors 33 + technical-analysis 1） | 少 1 筆 |

**「看起來像 ID 但解析不到」的 token：0 筆**。但這一項查出更值得記的東西——**S4c 之前 W001 的抽取邏輯本身是漏的**：舊 `_CANDIDATE_ID_RE` 要求命名空間最後一段必須是純數字、且不允許連字號，所以 `back.err2`、`starts-turns.err10`、`starts-turns.tech.44` 這類真實 ID **從來沒被抽出來過**。第一輪分析因此誤報 22/39，修正 regex 後才得到 27/34。也就是說：舊 W001 不只是「沒解析」，是**連候選都少認**。修正後重跑，W004 區塊逐字無差異（確認 regex 改動沒有外溢影響）。

**臨機規則（僅存在於一次性補欄腳本，此處存證）**：`free.tech.4/5/6` 這種斜線簡寫（出現在 `free.tech.32`、`free.tech.35`）展開成三個 ID 寫入。已先確認 `free.tech.5` / `free.tech.6` 確實存在才展開。驗證器**不**內建此規則——未來若有人再寫斜線簡寫，會正常觸發 W001 要求手動處理，這是刻意的。

**遺留債（S4c 範圍外，未動手）——34 筆節號類 `cross_ref`**：這些指向 `Instructional/` 散文的節號，例如 `技術分析 §2.1`、`技術分析 §伍（身體旋轉）`、`技術分析 貳2.2 動力傳遞鏈`、`技術分析 拾壹11.3 不同距離技術差異化`。**canonical 目前沒有散文章節的穩定 ID**，`Instructional/自由式深度技術分析.md` 的標題是 `## 壹、分析框架：自由式的物理本質` 這種形式，無 ID 可指。

- 建議：**在 `Instructional/` 散文層建立章節級穩定 ID**（如 `doc.free-tech-analysis.§2.1`），登錄進全域 ID 集合後回填這 34 筆。
- 理由：這 34 筆不是壞資料，是**指向了一個還沒被納入 ID 體系的層**。若不做，`cross_ref_ids: []` 會永遠停在「已檢查、無 ID 可連」，等於承認散文層永遠只是顯示層、不可機器追蹤——那 knowledge-hub 的關係圖會缺掉「教學誤區 ↔ 技術分析」這條最密的連結（34/61，超過一半）。
- 成本：要先決定散文章節 ID 的粒度（章 vs 節 vs 小節）與命名法，並確保散文標題改寫時 ID 不漂移。這是 schema 決策，不是機械工作，**不適合順手做**。

**順帶查出、未修的資料品質問題 1 筆**：`technical-analysis.yaml` 的 `fly.tech.12`，其 `cross_ref` 值是「2024–2025 外划幅度縮小趨勢已成為精英教學主流演進方向」——這根本不是交叉參照，是一句趨勢陳述被誤填進 `cross_ref` 欄位。已給 `cross_ref_ids: []`（依約定正確），但**欄位誤用本身沒改**，因為改它等於動 `cross_ref` 顯示層內容，超出 S4c「只加欄位不改內容」的界線。這是 technical-analysis 唯一那筆非節號類的散文。

**刻意不做的變更**：W003 孤兒偵測仍只讀 `links.*`，`cross_ref_ids` **不**計入出向連結。若計入，W003 會從 476 掉下來——但那是把「顯示層參照」偷渡成「結構化關係」，屬於用計算方式讓數字變好看，不是真的補了連結。要改應是明確決策，不是 S4c 的副作用。

**新增檢查碼**：E006（ERROR，`cross_ref_ids` 內含無法解析的 ID，fail-closed 已實測：塞入 `free.tech.999` → exit=1）／W001 重新定義（`cross_ref` 內的疑似穩定 ID 未列入同層 `cross_ref_ids`）／W006（`cross_ref` 有值但 `cross_ref_ids` 欄位整個缺席）。測試 harness 原本自行複製一份驗證邏輯（**導致語意改動後 28 tests 仍全綠的假陽性**），已改為直接呼叫 `validate.build_global_id_set()` 與 `validate.check_cross_ref()`。

**當前基線**：E001–E006 全 0；W001 **0**（原 61）、W002 88、W003 476、W004 20、W005 0、W006 **0**。`python tools/build_knowledge_map.py` 跑通且 `KNOWLEDGE_MAP.md` 無 diff。

#### S4b 驗收（2026-07-26）

`python tools/validate.py`：**0 ERROR / 564 WARN**（原 584）；`python -m unittest discover -s tests`：**53 tests OK**（原 42 + 新增 11）。

**資料契約決定（與 S4c 同型，不可回退成陣列）**：`mechanism_link` / `technical_link` / `perception_link` 維持自由文字顯示層，**逐字不動**；新增同名 + `_ids` 的機器鍵（list of string）。理由同 S4c：下游 `my-site/layouts/vortex/vortex-injuries.html` 第 262–264 行把三個欄位當純字串渲染（`{{ with .mechanism_link }}{{ . }}{{ end }}`），改陣列會在線上印出 Go slice 字面值。語意約定：`*_link_ids: []` = **已檢查、確認無 ID 可連**；欄位缺席 = **尚未處理**（觸發 W007）。112 筆 null 的 `*_link` 不補欄位（無值可檢查）。

**20 筆的實際分類（重新統計）**：

| 項目 | 用戶估計 | 實測 | 差異說明 |
|---|---|---|---|
| A 類：值本身就是合法傷害 ID（裸 slug） | 7 | **7** | 一致 |
| B 類：散文內嵌可解析 ID（`free.tech.10`） | 1 | **1** | 一致 |
| C 類：純散文、canonical 無對應目標 | 12 | **12** | 一致 |
| 分佈檔案數 | 12 | **16 個 drafts 檔** | ⚠ 唯一估錯處。`swimmers-shoulder` 與 `breaststrokers-knee` 各自三個欄位都有值，所以 20 筆散在 16 檔而非 12 檔 |

**C 類 12 筆為什麼連不上（逐類）**：

- **水感層級（6 筆）**：`perception_link` 寫 `L4–L6 手感與全身張力`、`L2–L4 腳感層`、`可接 L0 呼吸感知` 這類裸層級。canonical 的水感 ID **全是泳式限定**（`free.L0` … `fly.L6`，另有 `breast.pre` / `fly.pre`），沒有跨泳式的 `L0`／`L4`，所以裸層級與區間寫法（`L4–L6`）都解析不到。
- **不存在的技術條目（4 筆）**：`蛙式踢腿技術分析(外翻角/髖帶動)`（散文自己就寫「待對應 canonical technical 條目」）、`racing start` 出發台技術（`diving-cervical-injury` 與 `starting-block-impact` 各一筆，兩者以中文互指「與出發台撞擊傷共享預防」／「與跳水頸椎傷共享水深/角度預防」）、`翻滾轉身技術`。canonical technical 層目前沒有出發／轉身的獨立技術條目可指。
- **機制敘述而非參照（2 筆）**：`swimmers-shoulder` 的 `mechanism_link`（前鋸肌耐力→EVF 硬體前提）與 `breaststrokers-knee` 的 `mechanism_link`（踢腿外翻負荷可接「硬體邊界 vs 感知缺陷」判斷）。這兩筆是把欄位當說明文字用，指向的是**概念**不是條目。

**刻意不推論**：`diving-cervical-injury` ↔ `starting-block-impact` 用中文名互指，兩邊 ID 其實都存在，但該欄位的實際指向是「racing start 技術條目」而非對方傷害條目；把對方 ID 填進去等於改寫語意。兩筆都給 `[]`，列為發現不動手。

**遺留債建議 1 —— 水感層級該不該建可被 health 層引用的穩定 ID**：**建議建**，但要當 schema 決策做，不是順手。現況是水感 ID 綁泳式（`free.L4`），而傷害條目講的是**跨泳式的感知層級本身**（「手感與全身張力」不分自由式蛙式）。若不建，這 6 筆會永遠停在 `[]`，knowledge-hub 的關係圖會缺掉「傷害 ↔ 感知層級」這條軸。可行做法是在 taxonomy 登錄 `L0`–`L6` 為跨泳式層級 ID（與泳式限定 ID 並存、互為 parent/child），但要先決定區間寫法（`L4–L6`）是展開成三個 ID 還是禁用。

**遺留債建議 2 —— 出發／轉身技術條目缺席**：4 筆 C 類裡有 3 筆指向出發台入水角度、racing start、翻滾轉身。canonical 已有 `starts-turns.*` 命名空間（`starts-turns.tech.44` 等），但沒有可被傷害層引用的「技術動作」層條目。這是內容缺口不是資料缺陷，補內容時順手回填即可。

**顯示層債（記錄，S4b 範圍外，未動手）**：A 類 7 筆的 `*_link` 值本身就是裸 slug，網站上現在會渲染成「機制關聯 red-s」「機制關聯 female-athlete-triad」這種**未翻譯的英文 slug**，對讀者不友善。涉及的 7 筆：`exercise-amenorrhea`→`female-athlete-triad`、`female-athlete-triad`→`red-s`、`stress-fracture-swimmer`→`swimmer-low-bone-density`、`swimmer-low-bone-density`→`female-athlete-triad`、`salter-harris-physeal-fracture`→`diving-cervical-injury`、`scheuermann-kyphosis`→`extension-low-back-pain`、`youth-swimmer-apophysitis`→`rotator-cuff-tendinopathy`。修法有兩條（顯示層改中文名／`*_link_ids` 存在時改渲染成連結），**兩條都是改顯示內容或改 my-site 模板，超出 S4b「只加欄位不改內容」的界線**，未動。

**新增檢查碼**：E007（ERROR，`links.*_link_ids` 內含無法解析的 ID 或型別非 list）／W004 重新定義（`*_link` 內的疑似穩定 ID 未列入對應 `*_link_ids`）／W007（`*_link` 有值但 `*_link_ids` 欄位整個缺席）。

#### ⚠ S3 範圍重估：W002 = 88 是**嚴重低報**，實際約 510（2026-07-26）

動手 S3 前先量了一次，發現 W002 的檢查範圍有覆蓋缺口。`tools/validate.py` 的 W002 只查兩個位置——`entry.certainty` 與 `entry.public.mechanism.certainty`。但 canonical（不含 drafts）裡帶 🟢／🟡 的區塊實際分佈是：

| 位置 | 數量 | 有 `source` 顯示字串 |
|---|---|---|
| `evidence[]` | 201 | 多數有 |
| `references` | 101 | — |
| `mechanism` | 88 | **全無** |
| `phenomenon` | 44 | 部分 |
| `epidemiology` | 37 | 部分 |
| `physical_reason` | 19 | 部分 |
| `intervention_refs` / `hardware_boundary` / `premise` / 其他 | 19 | 部分 |
| **合計** | **510** | 201 有 / 309 無 |

**所以 S3 的真實工作量是 ~510 個區塊、138 個不重複來源字串，不是 88。** 先前 HANDOFF 寫的「S3 = 88 筆」要作廢。

**兩種債性質完全不同，必須分開處理**：

1. **有 `source` 顯示字串的 201 筆**：格式是 `Staunton, Ruiz-Navarro & Born 2025`、`Maglischo 2003`、`Nicol et al. 2022`（出現 11 次，最高頻）這種作者＋年份，**沒有 DOI／PMID／ISBN**。這批可機械處理：去重成 138 個 `src.*` 條目寫進 `_sources.yaml`、`display` 逐字保留、`locator: null` + `verification_status: unverified`，條目加 `source_ids`。**零內容改動、零捏造風險**。
2. **完全沒有 source 字串的 309 筆（含 mechanism 全部 88 筆）**：這批不是「忘記填來源」，而是**確定性標記本身可能標錯**。實例 `free.tech.3` 的 `mechanism.certainty: 🟢` 但文字是「SR 提高而 SL 下降是『技術沒有同步支撐划頻』的結果，不是物理必然」——這是**從 evidence 推導出的詮釋**，按專案的確定性階梯應該是 🔵推導，不是 🟢近期文獻。**逐筆判斷是內容工作，不可機械批次，也不可外包給不懂框架的 agent 亂降級。**

**因此 S3 拆成三段**：

| 段 | 內容 | 性質 | 風險 |
|---|---|---|---|
| S3a | 138 個來源字串 → `_sources.yaml` 註冊 + 201 筆加 `source_ids`；同時修 W002 覆蓋缺口（改成掃所有帶 `certainty` 的區塊） | 純機械 | 低。加欄位不換內容 |
| S3b | 309 筆無來源的 🟢／🟡 逐筆判定：該降 🔵推導，還是漏填引用 | 內容判斷 | **高**。動確定性標記＝動對外可信度宣告 |
| S3c | 138 個來源補 DOI／PMID／ISBN（WebSearch + 追一手） | 查證 | 中。**嚴禁捏造識別碼**，查不到就留 `unverified` |

S3a 可立刻派工；S3b 建議先做一個 10 筆的 pilot 看判定準則穩不穩，再決定要不要批次；S3c 是既有查證債（HANDOFF 別處已記錄 49 處 `pending_verification`）的同類工作，可合併規劃。

**順帶補的抽取漏洞**：舊 `extract_candidate_ids()` 只認命名空間 ID 與 Drill ID，**認不出裸 slug**（無點號）——而 A 類 7 筆正好全是裸 slug，等於新 W004 對主流形態零覆蓋。修法是在共用的 `missing_declared_ids()` 裡加一種候選：整個字串本身就是可解析 ID 時列為候選（**不是**加第二套 regex）。此改動同時作用於 W001，實測 `cross_ref` 目前 0 筆屬此形態，故 W001 維持 0，無外溢。

**測試誠實性**：harness 原本自帶一份 W004 邏輯副本（S4a 事故同型），已刪除並改為直接呼叫 `validate.check_link_ids()`。用突變測試驗證過覆蓋率——把產品端迴圈掏空 → 7 個測試失敗；還原 → 53 OK。

**`tools/build_injuries.py` 未改**：確認它是整筆 `yaml.safe_load` / `safe_dump`，新鍵自動帶過。`injuries.yaml` 由重跑生成器產生（+28 行：20 個新欄位，其中 8 個非空清單以 block style 各佔 2 行），**未手改**。

**刻意不做的變更**：同 S4c，W003 孤兒偵測**不**把 `*_link_ids` 計入出向連結，所以 W003 維持 476 無位移。要改應是明確決策。

**當前基線**：E001–E007 全 0；W001 0、W002 88、W003 476、W004 **0**（原 20）、W005 0、W006 0、W007 **0**。`python tools/build_knowledge_map.py` 跑通且 `KNOWLEDGE_MAP.md` 無 diff（地圖不呈現 `*_link_ids`，符合預期）。

**另記**：4 個 drafts 檔完全沒有 `links` 區塊——`_asian-epidemiology-supplement`、`iron-deficiency-swimmer`、`oral-contraceptives-performance`、`sci-hip-flexor-contracture`。未觸發任何警告（無 `*_link` 值可檢查），但值得日後確認是刻意還是漏填。

#### S3a 驗收（2026-07-26）

**已完成**：138 個來源登錄進 `canonical/_sources.yaml`，201 個 🟢／🟡 區塊加上 `source_ids`（`technical-analysis` 121、`teaching-errors` 46、`l-indicators` 34），孤兒來源 0、斷鏈 0。`source` 顯示字串**一字未動**（前兩檔是純插入 0 刪行，`l-indicators` 是 flow style 只在 `}` 前追加 `, source_ids: [...]`）。

**`_sources.yaml` 契約改到 v2，改了什麼、為什麼**：

v1 把 `title` / `authors` / `year` / `identifier` / `retrieved_on` 全列必填，且 `identifier` 至少要有一個可重取識別。但實際 138 筆裡，多數只有「作者＋年份」，有些連作者都沒有（`PMC6409673`、`PLOS ONE 2020`），5 筆根本不是文獻（「通用游泳醫學共識」「歷史背景」）。照 v1 走，唯一能填滿的辦法就是去猜 DOI／期刊／標題——正是明文禁止的捏造。**所以是契約錯，不是資料錯。**

| 欄位 | v1 | v2 | 理由 |
|---|---|---|---|
| `verification_status` | 無 | **無條件必填**，封閉值域 `verified`／`unverified` | 把「查沒查過」變成資料本身的欄位，而不是靠註解 |
| `display` | 無 | **無條件必填** | 逐字保留原顯示字串當溯源錨點，S3c 靠它對回原文位置 |
| `id` / `type` | 必填 | 維持無條件必填 | 不查證也能確定為真 |
| `title` / `identifier` / `retrieved_on` | 必填 | **僅 `verified` 時必填** | 沒查過就沒有標題／識別碼／查驗日可填 |
| `authors` / `year` | 必填 | **僅 `verified` 時必填**（超出原指示） | 原指示只點名 title/identifier/retrieved_on，但實測有無作者、無單一年份的字串（複合字串、純 PMC 編號），不放寬同樣會逼出捏造 |
| `container` / `et_al` / `notes` | 無 | 選填 | `et_al` 用布林標記「作者蓄意不完整」，而不是把字面 `et al.` 塞進 `authors` 讓它看起來像人名 |

**138 筆全部 `unverified`——包含那 40 筆有識別碼的。** 原指示允許把帶 DOI／PMID 的標成 `verified`，但我的契約要求 `verified` 必填查驗日，而我一筆都沒有 dereference 過，標 `verified` 就得編一個查驗日，違反最重要那條。折衷是：識別碼照樣**逐字轉錄**（23 筆來自顯示字串內的 PMID／PMCID／DOI，17 筆來自同層 `url:` 欄位，合計 40 筆），但狀態留 `unverified`。S3c 只要把這 40 筆查一遍就能直接翻成 `verified`，零資訊損失。

**順帶更正原任務書的一個前提**：任務書寫「這批**沒有 DOI／PMID／ISBN**」，實際上 138 筆裡 23 筆字串內就帶識別碼，另有 30 個區塊帶同層 `url:`（各顯示字串對應的 url 無衝突）。

**刻意不合併的疑似重複（25 組、共 64 筆）**：碰撞者各給獨立 ID（依 display 排序加 `-a/-b/-c`），notes 互指「疑似同一文獻，待 S3c 查證後合併」。**寧可留可合併的重複，不可誤併成一筆**——誤併會把兩篇不同文獻的主張混在同一個 `source_id` 底下，事後從資料上看不出來；重複只是暫時多幾筆，S3c 查到 DOI 後合併是安全的單向操作。典型無法判定的例子就是 `Staunton et al. 2025` vs `Staunton, Ruiz-Navarro & Born 2025`。

- 4 筆組（4 組）：`staunton-2025`、`sanders-1995`、`maglischo-2003`、`pmc8960438`
- 3 筆組（6 組）：`atkison-2014`、`gonjo-2020`、`gonjo-2021`、`nicol-2022`、`strzala-2013`、`tanaka-2024`
- 2 筆組（15 組）：`benjanuvatra-2007`、`colman-1998`、`gonzalez-rave-2025`、`journal-pone-0241345`、`mason-1992`、`mccullough`、`mccullough-2009`、`novais-2012`、`pink-1991`、`pmc4234766`、`pmc6409673`、`pmc8442910`、`pmc9402090`、`pmid-40252339`、`welcher-2008`
- 另有 **13 組跨消歧組共用識別碼**（如 pmid 24290609 橫跨 `atkison-2014-a/b/c`、pmid 27149652 橫跨 `takai`／`takai-2016`、pmid 24984154 橫跨 `pmid-24984154`／`pmc9402090-a`），同樣在 notes 互相標注、同樣不合併。

**其他 S3a 沒動、留給 S3c 的**：20 筆是複合字串（一個字串含多筆文獻，以 `;`／`；` 分隔）→ 待拆；5 筆非文獻引用（通則／共識敘述）→ 須判定改標確定性或補實際來源；34 筆無識別碼且缺作者或年份，不足以唯一定位。全部已寫進各筆 `notes`。

**`tools/validate.py` 改動**：

- **W002 覆蓋缺口已修**：改成遞迴掃描任何含 `certainty` 的 dict（新增 `iter_blocks()`），不再只看 `entry.certainty` 與 `entry.public.mechanism.certainty`。覆蓋從 88 跳到 510。
- **W002 拆成兩碼**（原指示允許同碼不同訊息或拆碼，選了拆碼，因為兩者修法完全不同、且 W002 應該歸零而 W009 是長期債）：
  - **W002 = 39**：🟢／🟡 且**有**來源顯示字串但缺 `source_ids`。這 39 筆全是 `sources`（**複數清單**）格式，來自 `health/injuries.yaml` 與 `psychology.yaml`，不在 S3a（`source` 單數字串）範圍。S3a 該歸零的部分**已歸零**。
  - **W009 = 270**：🟢／🟡 且**完全沒有**任何來源資訊 → S3b 範圍。（39 + 270 = 309，與 S3 範圍重估的 309 對得上。）
- **E008 沒有新增，改為擴充 E005**：查過既有 E005，語意已經就是「`source_ids` 指向 `_sources.yaml` 不存在的 ID → ERROR」，只是**只跑條目頂層**，對全部落在巢狀 `evidence[]` 的 201 筆機器鍵零覆蓋。新增第二個碼會是重複定義，所以改成遞迴，並補了型別錯誤與非字串元素兩種情況。
- **W008（新增）**：`_sources.yaml` 有登錄但無任何條目引用的孤兒來源。目前 0。

**測試誠實性**：harness 原本自帶一份 E005／W002 邏輯副本（與 S4a、S4c 同型事故）。已刪除，改為呼叫產品端新抽出的 `check_source_blocks()` 與 `check_orphan_sources()`。53 → **67 tests OK**（原 2 個 W002 測試改寫成 7 個涵蓋 W002／W009 分流與巢狀掃描，另加 6 個 E005、3 個 W008）。

**當前基線**：E001–E007 全 0；W001 0、**W002 39**（原 88，語意已變）、W003 476、W004 0、W005 0、W006 0、W007 0、**W008 0**、**W009 270**。總計 0 ERROR / 785 WARN（原 564；增加的 221 是原本就存在、只是掃不到的債）。`python tools/build_knowledge_map.py` 跑通且 `KNOWLEDGE_MAP.md` 無 diff。

**發現但沒處理的問題**：

1. **176 個帶 `source` 顯示字串的區塊不在任何檢查裡**（canonical 共 377 個 `source` 區塊，S3a 只覆蓋 201）——它們的 certainty 是 🟠 118／無 57／🔵 1，不觸發 W002/W009。分佈：`teaching-errors` 93、`technical-analysis` 20、`periodization/structure` 20、`periodization/zones` 17、`periodization/taper` 10、`periodization/dryland` 7、`l-indicators` 6、`health/breathing-training` 3。其中 `periodization/*.yaml` 那 54 筆的 `source` 字串**帶真 DOI／PMID**（如 `Mujika & Padilla 2003 (PMID 12840640)`、`DOI 10.3389/fphys.2025.1638739`），品質比 S3a 這批高，卻因為所在區塊**沒有 `certainty` 欄位**而完全落在網外。這是**檢查條件綁 certainty 造成的盲區**，值得單獨決策：要不要改成「有 `source` 就該有 `source_ids`」（那樣 W002 會從 39 跳到 215）。
2. **`sources`（複數清單）與 `source`（單數字串）是兩套並行格式**，前者用在 `injuries.yaml`／`psychology.yaml`（49 + 62 個清單），且已含已驗證的 PMCID。S3a 沒碰。要不要統一、以及複數清單怎麼對到 `source_ids`，需要先決策再動。
3. **`title` 全部留空**（138/138）。這是刻意的——寧可空白也不編。但代表 `_sources.yaml` 目前對人類讀者的可讀性只靠 `display`。
4. **W003 = 476 未動**：同 S4b/S4c，孤兒偵測不把 `source_ids` 計入出向連結。要改應是明確決策，不順手改。

#### S3a-2 驗收（2026-07-26）

處理 S3a 發現 ① ②。**決策：來源檢查與 `certainty` 解耦**——「這個區塊有沒有標確定性」跟「這個來源該不該被註冊」是兩件事，綁在 `certainty` 上是原始 W002 框架的殘留。

**`tools/validate.py` 檢查語意改動**：

| 碼 | 舊條件 | 新條件 |
|---|---|---|
| W002 | 🟢／🟡 **且**有 `source`／`sources` 但缺 `source_ids` | **有 `source`／`sources` 就必須有 `source_ids`**，不看 `certainty`（訊息尾綴標 `certainty=green/yellow` 或 `無 certainty`，兩態可分辨） |
| W009 | 🟢／🟡 且完全無來源資訊 | **維持不變**——「宣稱高確定性卻連顯示字串都沒有」的語意本來就以 `certainty` 為前提，綁對了 |

**掃描範圍另外加上 `Drills/*.yaml`**（176 個帶 `source` 的區塊原本完全在網外）。只把 Drills 納入**來源契約這一組**檢查（E005／W002／W009），**不**併進 `validate_files`——後者會連帶把 E001/E004/W003/W005 等 canonical 專屬規則套到 Drills 上，那是另一個決策，不在本批範圍。

**`sources`（複數）不改名。** `my-site/layouts/vortex/vortex-injuries.html:180` 是 `{{ with .sources }}{{ range ... }}`，改名直接打壞線上頁面。改法是驗證器**同時接受兩種形態**、兩種都要求 `source_ids`。格式統一列為 legacy debt（見文末）。

**遷移成果**：`_sources.yaml` 138 → **476 筆**（+338），全部 `verification_status: unverified`，130 筆帶逐字轉錄的 `identifier`。**既有 138 筆的 `id` 一律釘住不動**——新來源若與既有 base 碰撞，只能往後續排字母（既有無字母的 `src.<base>` 視同佔用 `-a` 位，新成員從 `-b` 起）。舊筆只有 6 筆被改動，且**只改 `notes`**（`src.mccullough-a/-b`、`src.pmc6409673-a/-b`、`src.race-club`、`src.ward-2018`，各追加一句「疑似與 … 為同一來源，待 S3c 查證後合併」）。

`source_ids` 補齊 **463 處**，分佈：`Drills/*.yaml` 176、`teaching-errors` 93、`psychology` 62、`injuries`（經 drafts 重生成）49、`technical-analysis` 20、`periodization/structure` 20、`zones` 17、`taper` 10、`dryland` 7、`l-indicators` 6、`health/breathing-training` 3。**`source` 顯示字串逐字未動**——65 個改動檔全數比對 HEAD，0 字串變更。`injuries.yaml` 未手改，由 `tools/build_injuries.py` 重生（149 插入／0 刪除）。

**`periodization/*` 的識別碼照原則處理**：字串內的 PMID／DOI（`Mujika & Padilla 2003 (PMID 12840640)`、`DOI 10.3389/fphys.2025.1638739` 等）**逐字轉錄進 `identifier`，但狀態留 `unverified`**——沒 dereference 過就不能標 `verified`（會逼出捏造的查驗日）。

**測試**：67 → **75 tests OK**。新增 `TestW002DecoupledFromCertainty`（4：無 certainty 的 `source` 仍觸發、`sources` 複數同樣觸發、無 certainty 也無來源時靜默、補 `source_ids` 後解除且不製造 W008）與 `TestSourceCheckCoversDrills`（4：Drills 的 W002／E005／W008 計數／W009）。harness 一樣直接呼叫產品端 `check_source_blocks()`，無邏輯副本。**突變測試驗過覆蓋率**：把 W002 重新綁回 `certainty` → 5 個測試失敗；把 Drills 移出掃描範圍 → 4 個失敗。

**當前基線**：E001–E007 全 0；W001 0、**W002 39 → 0**、W003 476（未動，同前批決策）、W004 0、W005 0、W006 0、W007 0、W008 0、**W009 270（不變，解耦不影響其語意）**。總計 0 ERROR / 746 WARN。`build_knowledge_map.py` 跑通且 `KNOWLEDGE_MAP.md` **無 diff**（地圖不呈現 `source_ids`，符合預期）。

**仍未被任何檢查覆蓋的帶 `source` 區塊：49 個，不是 0。** 全部在 `canonical/health/drafts/`（48 檔各 1 個 `epidemiology.sources`，`_asian-epidemiology-supplement.yaml` 2 個）。原因是 `is_excluded()` **刻意**把整個 `drafts/` 排除在所有檢查外——drafts 是 `injuries.yaml` 的建構來源，納入掃描會讓每個傷害條目都觸發 E002 重複 ID 誤報。**資料本身已被覆蓋**：這 49 個區塊的內容經 `build_injuries.py` 升格進被掃描的 `injuries.yaml`，且該 49 個 draft 區塊本身也都已補上 `source_ids`。所以這是**檢查器覆蓋的缺口，不是資料的缺口**。要真正歸零需先讓驗證器分辨「來源建構層 vs 升格產物」，屬獨立決策。

**legacy debt（本批刻意不動）**：

1. **`source`／`sources` 兩套格式並存**。統一需同時改 canonical 資料、`build_injuries.py` 與 `my-site` 模板，跨 repo 且會動到線上頁面，須獨立決策。
2. **90 筆識別碼已轉錄但未 dereference**，S3c 查一遍即可翻 `verified`，零資訊損失。
3. **55 筆複合字串**（一個字串含多筆文獻，以 `;`／`；` 分隔）待拆。
4. **73 筆是內部交叉參照**（`Research/心理/NN_*.md#anchor`），已給 `research-psych-NN` 系列 ID，但它們是專案內部檔案錨點而非外部文獻，日後可能該改用另一種指涉機制。
5. **Drills 的書籍章節來源缺頁碼**（如 `There's a Drill for That`），只能定位到書不能定位到段落。

#### S2 驗收（2026-07-26）——canonical 側完成，my-site 側待做

**核心決策：`category` 不拆欄位，改用 per-value `scope`。**

拆欄位（`category` → `technique_category` + `injury_category`）要同時改四份 my-site layout 與 `vortex-database.html` 的 `where $injuries "category" "D-systemic-acute"`，跨 repo 且會動線上頁面。實際上 `category` 是**三個互不相交的值空間共用一個欄位名**：instructional（技術面向）、health（傷害類別，`A-`–`F-` 前綴排序即嚴重度分層）、drills（練習環節）。只要在 `_taxonomy.yaml` 每個值上宣告 `scope`，再由 `domain_of(rel)` 從檔案路徑推網域，驗證器就能擋跨域誤用——**欄位名一個字都不用動**。三個重疊值（`kick`／`timing`／`turn`）語意相容故共用 scope。

**標籤不上收 taxonomy。** 同一個 key 在不同檔可有不同措辭（`kick` 在 technical-analysis 是「踢水與腿部機制」，在 teaching-errors／drills 是「踢腿」）。所以 `_taxonomy.yaml` 只擁有**合法 key 集合 + scope**，各資料檔自己的 `categories:` 區塊擁有**標籤**。新建 `Drills/_categories.yaml` 補上 Drills 缺的那一份（7 個 key）。

**內容歸一（逐筆有證據，非猜測）**：

| 動作 | 值 | 依據 |
|---|---|---|
| 合併 | `body-position`（back.err9）、`core`（back.err13）→ `posture` | `posture` 原本**宣告了但零條目**（孤兒），這兩個是未宣告條目卻正屬於它——一次解掉一個孤兒 + 兩個未宣告 |
| 合併 | `approach`（starts-turns.err11）→ `turn` | 內容是「轉身 approach 速度」，本就是 turn 環節 |
| 合併 | `tactic`（free.tech.31）→ `fatigue` | 內容是「30 秒後系統性下降」，是疲勞不是戰術 |
| 合併 | teaching-errors 的 `breathing` 12 筆 → `head` | 兩者標籤**同為「頭部與換氣」**、內容全是換氣時的頭位；統一到 `head` 後 `breathing` 收斂為 drills 專用（標籤「呼吸」），三網域 scope 乾淨切開 |
| 保留宣告 | `coupling` | 橫跨 **8 個檔案**的框架級概念，不是雜訊 |
| 補宣告 | `breakout`（2）、`recovery` | 真實且相異的類別，補進所屬檔的 `categories` 區塊 |

**驗證器新增三碼**（`load_category_scope()` / `domain_of()` / `check_category_scope()` / `check_file_categories()`）：

- **E008** 值合法但 scope 不含本檔網域（跨域誤用）。**未宣告 scope＝空集合＝報錯**，不是靜默放行。
- **E009** 條目的 `category` 未宣告於**該檔自己的 `categories` 區塊**。這正是本批在 my-site 抓到的兩個線上 bug 的機制：Hugo 的 `{{ index $dict .key }}` 查不到 key 會回**空字串且不報錯**，標籤就這樣人間蒸發。
- **W010** 死標籤（宣告了沒條目用）。

**E008 一度是死碼——突變測試抓到的。** 前兩個突變（health 值塞進 drill 條目、把 `arm` 的 scope 清空）都回報 **E008: 0 筆**，因為 per-entry 迴圈跑的是 `validate_files`，而它**刻意排除 `Drills/`**（S3a-2 的決策）。先用「把 `arm` 塞進 canonical teaching-errors 條目」證明 E008 本身會動（1 筆），再把 E004／E008 補進 Drills 專段。重跑四個突變全部攔下：突變 2 → E008 1 + E009 1；突變 3 → **E008 51**；突變 4（Drills 塞不存在的值）→ E004 1 + E009 1；還原 → exit 0。**教訓同 S4a：新檢查上線前必須突變測試，否則「0 筆」分不清是乾淨還是沒跑到。**

**測試**：75 → **90 tests OK**。新增 `TestE008CategoryScope`（6）、`TestE009FileCategories`（5）、`TestDomainOf`（4），全部直呼產品端函式。

**當前基線**：`python tools/validate.py` **0 ERROR／746 WARN**（E001–E009 全 0；W003 476、W009 270 未動，同前批決策；W010 0）。`KNOWLEDGE_MAP.md` diff **恰為 16 行 category 改名**，無非預期變動。兩份 instructional 檔 0 未宣告／0 孤兒 category。

**同批修掉的兩個 my-site 線上 bug**（已 push，CI 綠）：

- `vortex-stroke.html:40` 的 `$drillCatName` 漏了 `turn` → starts-turns 頁 9 張 drill 卡的分類標籤全空（commit `0597861`）。
- `vortex-database.html:15` 硬編了一份漂移的 `$injCatName`，而 `injuries.yaml` 早已自帶 `categories` 區塊 → 改成從資料 merge，同時修好三個標籤漂移（肩與上肢→肩部與上肢、內分泌→內分泌與骨骼、急性創傷→急性外傷）（commit `6bdd91f`）。

**S2 的 my-site 側——已完成**（commit `ba03da8`／`19da9d2`，CI 綠）：

1. `sync_vortex.py` 的 `sync_drills()` 現在把 `Drills/_categories.yaml` 帶進 `data/vortex/drills.yaml` 的 `categories` 區塊（與 teaching-errors／technical-analysis 同一模式）。
2. `vortex-drills.html:16` 與 `vortex-stroke.html:40` 兩處 `$drillCatName` 改成從資料 merge。**站上已無任何硬編分類標籤字典**（`grep "CatName := dict \""` 零命中）。
3. 同批把 canonical 累積未同步的內容一併帶下去（`source_ids`、S2 的 category 歸一、`periodization.structure.related` 短名修正、兩筆 🟠→🟢）。**24 行刪除逐條稽核過**，全數為預期改名／修正，無內容遺失。
4. **驗證**：176 張 drill 卡的分類標籤逐筆比對 `drills.yaml`，7 類數量全中（呼吸 5／平衡 13／踢腿 43／划手 51／銜接 42／搖櫓 13／出發轉身 9），**0 空標籤**。
5. 規則寫進 `my-site/CLAUDE.md`（「Vortex 分類標籤：一律從資料讀，禁止在 layout 硬編」），含 Hugo 靜默失敗的成因說明。

**legacy debt（本批刻意不動）**：

1. **`A-`–`F-` 前綴留著**。前綴同時承載排序（嚴重度分層），去前綴要協同改 my-site，屬獨立決策。
2. **`build_injuries.py` 的 `CATEGORY_ORDER` 仍是第二套排序真相源**。考慮過在 taxonomy 加 `sort_order` 收攏，未做。

### Hestia 報告整合後續（2026-06-22）

研究/instructional 散文層整合已完成、查證已逐筆把關。剩餘為可選後續：

- [ ] **殘餘 🔴 收束**：`低通氣訓練_VHL_RSH.md` 2 處（Woorons 2016 進步秒數 −3.7/−6.9/−13.6 待追原文摘要核對；Précart 2025 PMID 待從 PubMed eutils 核）；`出發與轉身技術分析.md` 1 處（轉身環節陸地訓練證據）；`Sweetenham` 1 處（報告「2022 reverse review」聲稱待獨立查證）。皆屬查證債，不阻塞。
- [ ] **（評估）升格 canonical**：本批新內容若要上 Vortex 網站，需先進 `canonical/periodization/*.yaml`（TID 分流、缺 RCT 證據缺口）或對應 instructional canonical（Veiga/Marinho/陸地訓練），再經 `my-site/tools/sync_vortex.py` 同步 + push。**目前停在 research/ 散文層，未觸發同步**（符合分層紀律）。觸發條件＝用戶要這些上線。
- [ ] **清理暫存區**：`research/_incoming-hestia-2026-06-20/`（raw json + md + INDEX）內容已整合，可清除或保留作來源存證。

### 運動傷害層：Phase 1 W3 引用查證（待派工）（2026-06-21）

骨架 + 整合 + 獨立審查 + 網站接入已完成、已上線。剩餘為查證債，**不阻塞發布**（pending_verification 欄位已使未核數字不進公開層）：

- [ ] **49 處 pending_verification 逐條查證**（人名/DOI/PMID/數字皆高幻覺區，須追到 PMC/PMID 一手核對，WebSearch 摘要數字不算）。優先含 6 個降 🔴 的引用：IOC RED-S consensus、ACSM position stand、ILCOR/AHA 溺水演算法、SIPE pathophysiology review、Sein 2010 (BMJ/BJSM)、McKenzie 2023 (DOI:10.1111/sms.14454)；另含台灣溺水數據、Scheuermann OR 值等。**派工 Sonnet**（並行 WebSearch + eutils），查完更新 drafts → 重跑 `build_injuries.py` → resync。
- [ ] **（可選）minimax-m3 最終複審**：MiniMax 月費明早 reset 後，可把 injuries.yaml 給 m3 做第二輪獨立審（用戶提過此選項，省 Claude 配額）。
- [ ] **（可選 Phase 2 精煉）**：把 `_asian-epidemiology-supplement`（現為獨立 meta_references）折進相關傷害的 population_notes/epidemiology。
- [ ] **（可選）** 釐清 swimmers-shoulder（傘狀）vs rotator-cuff-tendinopathy（具體）重疊——現兩條並存、傘狀條已註明 subtypes。

### 心理層：A/B/C/D 四批次已收束（2026-06-15）

心理層的缺口補強任務完成（查證債 / 整合缺口 / 族群覆蓋 / 補厚單薄段）。跨檔工程剩一件：
1. ~~**`隱性_顯性學習.md` 升 v2**~~ **已完成（2026-06-16，見當前狀態）**——並攔截更正一處 Liao & Masters 桌球/游泳誤歸因（連帶修 00/07/_INDEX/RESEARCH_PLAN）。
2. ~~**各 dossier 殘餘 🔴 逐條查證**~~ **已系統性收束（2026-06-16，B1–B4 全 8 dossier 引用查證，見當前狀態）**：所有「待查引用」🔴 已全數查證或釐清（含攔截 4 處誤歸因/誇大結果）；殘餘 🔴 皆為真研究空白（已明確標界「目前文獻無此數據」），保留為未來實驗設計起點，非未完成查證債。
3. ~~**Phase 2：心理層接入 Vortex 網站**~~ **全部完成（2026-06-16，見當前狀態）**——8 主題 62 概念全上線，三帶「心理地圖」著陸頁＋首頁入口＋public/diagnostic 分層 0 洩漏＋三關校正，my-site CI success。

### Phase 2 量產：心理層 8 主題全部完成 ✅（2026-06-16）

~~pilot+stub~~ → **全部 complete**。8 主題 62 概念，每條過三關校正、public/diagnostic 分層。其餘 7 主題由 7 個並行 Sonnet agent 各讀對應 dossier 寫出，ruamel round-trip merge 進 canonical（保留 fear 手寫格式）。沒過清單見當前狀態區。**族群全光譜紀律**：各 population_note 五族群分列、不窄化。
> **後續可選增強**（非必需）：① 加 concept 級 `populations`/level tag 做跨主題「依族群/分級篩選」（類似 database 的依需求找）；② 抽查各 agent 寫的 concept 內容品質（並行產出，未逐條人工複核 phenomenon 文字，建議 Hang 讀過一輪挑語氣/誇大）；③ database 跨泳式查資料頁是否納入心理層誤區。

### 週期化白話重寫 + 模組化（一源兩消費，plan-check 已備）

**plan-check 已完成（2026-06-08，Opus）**：`plans/periodization_integration_plancheck.md`。用戶需求：把週期化資訊整合、用 Claude 白話重寫（不照搬 Bompa 抽象敘述）、可整合的全整合、模組化讓 AI/人都好查。
- **核心架構決策**：在 `canonical/periodization/*.yaml` **各節點加 `plain_zh` 欄**（不另立白話模組）+ 新增 `canonical/periodization/_index.yaml` 概念目錄（source_id + 一行白話摘要 + cert）。本 repo 是「源」，主體工作在此。
- 靠 my-site `sync_vortex.py` 的 verbatim pass-through → 白話欄與 _index 自動流到 my-site `data/periodization/` 與 swim-coach submodule 兩端。
- **接手第一步**：讀該 plan-check 檔 → `/implement`（內含 8 步執行路徑、3 風險與預案、驗收、4 個待定案點、派工建議）。白話重寫不可外包（需 Claude 統一語感 + 反幻覺把關），列 manual。

### 當前最高優先——ADM 收編下游接通（Phase 2/3）

canonical/development/ 兩檔已落地（見當前狀態）。剩餘：

- [ ] **Step 6 my-site sync**：`my-site/tools/sync_vortex.py` 加 `sync_adm_matrix` + `sync_adm_standards`（仿 `sync_l_indicators`：讀 canonical development 兩層→剝 diagnostic→還原成 `adm-matrix.html` 現讀格式 `matrix.pillars[].stages[].{summary,points}`；納入 sync_state 追蹤）。
- [ ] **Step 7 my-site 驗證**：`--dry-run`→正式 sync→`hugo` build→ADM 頁面截圖比對渲染不變→commit+push（驗 CI 綠）。
- ~~**Step 8 swim-coach 退役**~~ **（取消——framing 錯誤，2026-06-10 用戶裁定）**：swim-coach 與網站是兩個不同東西，沒有「退役」這回事；原①②③作廢。canonical 是唯一真相源、swim-coach 與 my-site 各自消費；查得到的數據層可自動繼承，rules 的 # JUDGMENT 判斷值仍人工填。swim-coach 自動繼承 canonical stages 屬另案，不綁本 tracker。
- [ ] **Step 9 code-audit**：Phase 1+2+3 程式與資料改動的品質審查（push 前必跑）。

### Vortex 主題層模組化（散文→探索器）

進度（canonical-first：結構先進 canonical/，再經 my-site `sync_vortex.py` 只帶 public）：

- [x] **Phase A/A'/B/C**：教學誤區 / 技術分析 / L 指標矩陣 / Drills how_to → 已上線（見「當前狀態」）
- [x] **Phase D 水感層級**：4 式水感框架 → `canonical/technica/water-sense-levels.yaml`（26 levels，公開層三型 0 leaks）+ sync。⚠ my-site 呈現頁當時未實際建出（誤記，見上方訂正）；my-site `vortex-levels.html` 於 2026-06-11 才真正上線（rail+ladder 設計，首頁第四塊入口）。
- [ ] **Phase E 退役 Bridge/**：Bridge/ 散文已被 `canonical/perception/*.yaml`（public/diagnostic 兩層）+ stroke explorer 的 `data/vortex/{stroke}.yaml` 取代 → 冗餘。做法：① Bridge/*.md 加 deprecated 標頭（不刪）② my-site `sync_vortex.py` 移除 Bridge layer ③ 清空 `content/vortex/bridge/` ④ 首頁移除感知橋接卡。水感指南（基礎理論長文）保留為唯一散文（single.html）。
- [ ] **Phase F 首頁重設計**：把首頁做成真正的「感知地圖」= 泳式×層 矩陣／控制台，單一視覺語言。⚠️ 用戶已兩次不滿目前排列 → **此階段必須先取得用戶明確方向確認，不可自走**。
- [ ] **Phase G 收尾**：full sync + `--dry-run` 驗證、文件對齊（_INDEX / 兩邊 HANDOFF / vortex_sync_state.json）、swim-coach submodule 僅在 diagnostic 真被消費時才 bump。

待用戶決定：① 輪替先前暴露的 TheVortexProject token；② 是否把本 repo 既有未提交 WIP（CLAUDE.md / 蝶式深度技術分析.md / canonical/perception/ / 教學競技框架_v1.md / 沒過清單）併入或另行處理（本 session 未動）。

---

**前次 session（2026-04-25）完成：**
- `Research/物理現象/彈性蓄能.md` v4 — Talos + Claude 6 輪蘇格拉底教學協作完成
  - Richards 2012 整合（水阻衰減 SSC）
  - 🔵 推導格式重寫（物理演繹不需引用）
  - 所有假文獻描述清除（v1 subagent 幻覺根源識別）
  - committed to GitHub master；GitHub strikethrough bug 修正（`~` → `≈`）
- `Research/物理現象/自然頻率.md` v1 — Talos + Claude 5 輪蘇格拉底教學協作完成
  - 🔵 諧振子公式 + 水阻修正，0.8-1.5 Hz 物理推導
  - 🟢 Morris 2016（PMID 27052972 / DOI 10.1007/s00421-016-3372-4）
  - 🔴 4 項確認為研究空白（泳姿共振直接測量等）
  - committed to GitHub master（c500f7b）
  - ⚠️ 🟡 部分條目缺標題/DOI（PMID 36065966/34186517/31601852），v2 可補
- COLLAB.md Task #1、#2 標記完成
- `/check-talos-reply` skill 重大更新：新增草稿審閱 Step 4a（SCP+審閱清單），確保驗收後才宣告 goal_achieved

### 當前最高優先

**`Research/感知科學/隱性_顯性學習.md`（Task #3）**
- COLLAB.md 最後一份待建立文件
- 理論成熟但框架應用需討論，等下一輪教學 session 啟動
- Masters 1992 是起點文獻；Talos 已透過 claude-inbox 收到通知（2026-04-25）

### 已確認研究空白（彈性蓄能.md + 自然頻率.md）
- 自由式肩帶 in-vivo 彈性蓄能測量（無此文獻）
- 蝶式 dolphin kick SSC in-vivo 測量（無此文獻）
- 各泳式彈性貢獻量化 %（研究空白）
- 泳姿共振（stroke resonance）直接測量（PubMed 0 hits）
- 游泳 in-vivo 自然頻率測量（研究空白）

---

## 重要知識更新記錄

**2026-04-10** 確立：
- 感知優先的神經科學基礎（預測編碼、小腦模型、張力閘門）
- 前沿研究方向（渦流回收、感受器訓練、身體頻率、彈性蓄能）

**2026-04-11**：
- 內臟感知框架、神經學三點座標（嬰兒/魚/菁英）、L5 修訂、SQ框架、EMG悖論詳細版

**2026-04-14**：
- 出發起跳角度修正（精英 21–27°，非傳統 30–40°）
- UDK 深度修正（0.4–0.6m 實用範圍）、速度數據修正
- Kick Start 前後腳角色（後腳水平、前腳垂直，與傳統教學相反）
- 查出 3 篇文獻期刊名稱錯誤

**2026-04-16（本 session 上半段）**：
- 自由式回臂入水教學誤區.md 新建
- 仰式水下動作教學爭議.md 新建
- 蛙式教學誤區深探.md 新建
- 蝶式深度技術分析 + 蝶式教學誤區深探.md 新建（含多處文獻錯誤修正）
- 出發轉身感知橋接.md 新建
- 水下蝶腳技術分析.md 獨立建立、深化（含代謝穩定性節 Hvid 2024）
- 水下蝶腳教學誤區深探.md 新建
- **UDK 🔴×3 查證**：踝關節代償 → 🟢（PMC9402090 + PubMed 24984154）；其餘保留 🔴
- **水下蝶腳感知橋接.md 新建**（Bridge 層完整）
- **出發與轉身教學誤區深探.md 新建**（9 條全查證）

**2026-04-16（本 session 下半段）**：
- **出發與轉身技術分析第二輪查證**（🔴 8 → 7）：
  - 填入：膝蓋角度 100–120°（PMC6409673）+ 背→蛙規則（FINA SW 6.4）+ 蝶→背效率（PubMed 30694108）
  - 補充機制說明：過淺入水（PubMed 25455956）+ Pullout 三技術（PMC9445308）+ 翻滾啟動 + 仰式 OBL2（PubMed 28975846）
  - 剩餘 🔴×7 確認為研究空白或個體差異大，近期無需再查

**2026-04-17**：
- **出發轉身感知橋接補強**：IM 轉身感知（背→蛙 + 蝶→背）+ Pullout 三技術感知差異 → 感知時刻由 6 擴充至 8
- **背→蛙三種轉法補完**（技術分析 + 感知橋接兩層）：
  - Open / Bucket / Crossover 動作機制、PMC7918682 數據（推出速度差異）
  - 關鍵發現：Crossover 推出最快（2.17 m/s）但 7.5m 成績無差異——四個機制說明
  - 核心教學原則：執行穩定性 > 技術選擇
- **Technica 層重組**：
  - `游泳水感完整指南.md` 拆分為 `水感指南.md`（理論 Part 1–6）+ `自由式水感框架.md`（L0–L6，已於本 session 建立）
  - 原完整指南刪除；仰/蛙/蝶框架引用更新；重複內容消除
- **自由式教學誤區深探.md 完成**（2026-04-17 下半段）：
  - raw/notes 七份整合後刪除；七節 23 條全補完
  - 4 條 🔴 全查證：誤區 13（膝蓋角度）/ 14（踝關節訓練時程）/ 16（旋轉幅度）/ 23（CI → 特異性原則）
  - 最終品質確認：USRPT 作者 Bob Ernie 幻覺 → Dr. Brent Rushall；八/九表格殘留行清除

---

## ⚠️ 給下一個 AI 的注意事項

**本專案已發生 AI 生成虛假數據的事件，以下是核心風險點：**

1. **數字精確度陷阱**：AI 傾向用精確數字填補不確定性（來源混搭、過強用詞），使虛構內容看起來有學術感。

2. **近期文獻優先查證**：任何 2024、2025、2026 年文獻，必須用 WebSearch 實際查到才能標 🟢。

3. **確定性層次標記是信任核心**：有疑問先標 🔴，不要為了好看降低門檻。
   - 🔵 邏輯推導 / 🟢 近期文獻 / 🟡 有效舊文獻 / 🟠 教練觀測 / 🔴 待查

4. **文獻查證工作流**：
   - 物理邏輯（🔵）不需文獻
   - 教練觀測（🟠）需能指向具體來源
   - 學術文獻（🟢🟡）必須 PubMed/Google Scholar 可查到再標注

---

**2026-04-26**：
- `Research/物理現象/教學競技框架_v1.md` 新建（本地）
  - Talos swarm（talos-swarm-evolve）產出：PubMed 80+ 篇 gap 分析 + [[swimming-trends]] fuse
  - 核心 gap：真人肩/踝自然頻率泳中數據缺、渦流肩實測缺、彈性蓄能長數據缺
  - 教學 5 動作模板 + 競技 5 優化方向
  - GitHub：branch `talos-teaching-v1` → merge 入 master（PR #1）
  - 狀態：初稿 v1.0，待自測驗證 + 3 泳友小樣本
  - 後續：文獻擴充方向考慮 Claude + Talos 協作，應用方向由 Hang 決定

*最後更新：2026-06-16（Phase 2 完成：心理層 8 主題 62 概念全接入 Vortex 網站——三帶「心理地圖」著陸頁〔沿 L0→L6／初學→競技脊椎，8 主題全 complete〕+ 首頁入口。canonical/psychology/ 8 theme/62 concept〔fear 手寫 pilot + 7 主題 7 並行 Sonnet agent 寫、ruamel merge〕，每條過三關校正、public/diagnostic 0 洩漏，各 agent 沒過清單已記。my-site CI success）*
*下次更新時機：my-site 週期化知識整合（B）動工後*
