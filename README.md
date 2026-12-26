# 老陳說故事

網站：https://yilungchen-prog.github.io/success-notes/

老陳把自己的職場經驗整理成筆記，給剛進職場的新人。版型與運作方式沿用「老陳的原始佛學指南」。

## 內容（2026-12-26）
- 逆襲故事 100 篇（v o p q s）＋新人故事 100 篇（x 基本功、y 說到做到、z 會學習、u 會合作、c 會選擇）＋歷史故事 100 篇（h 用計、i 忍耐、j 會說話、k 人心、l 看世界）＋心理學故事 100 篇（a 愛、b 本能、d 傷口、e 別人、f 自己）＋哲學故事 100 篇（g 古希臘、m 近代、n 中國、r 現代、t 難題）
- 首頁三顆按鈕切換三區，上方分頁只顯示目前那一區

## 核心立場（三層判準）
1. 有研究或數據支持的：只寫發現，出處放設計說明，站上不放外部連結。
2. 老陳自己親身試過的：放在「老陳的筆記」框，標明是個人經驗。
3. 流行說法、無法驗證的：標明「大家這樣說」。

不行銷、不募款。內容採 CC BY 4.0。

## 目前狀態
電子書草稿已加入理論背景、研究與公開紀錄可查的案例（2026-12-20）。老陳自己的親身經驗尚未加入，之後在各章加「老陳的筆記」框。回饋表單、訪客統計、每章 PDF 尚未設定。

## 待辦：老陳的筆記（親身經驗）
每章預計補一段電子業高階主管或保全代理組長的真實經歷，標明是個人經驗。

## 出處（設計說明，站上不放外部連結）
- 火星氣候探測者號：NASA/JPL 1999 年新聞稿、Mishap Investigation Board Phase I 報告（1999-11-10）、NASA 安全案例研究；IEEE Spectrum 的獨立調查
- SMART：Doran, G.T. (1981) Management Review, Nov
- 目標設定理論：Locke & Latham (2002) American Psychologist；Locke et al. (1981)
- 甘迺迪登月演說：1961-05-25 國會聯席會議，NASA 歷史檔案
- PDCA：Moen, R. Foundation and History of the PDSA Cycle；Imai；Shewhart (1939)、Deming (1950, JUSE)
- 石川馨與魚骨圖：JUSE 與品管文獻
- 阿波羅 13 號：NASA SP-350、SP-4214 附錄、NASA 影像說明、IEEE Spectrum 系列
- 事前驗屍：Klein (2007) HBR；Mitchell, Russo & Pennington (1989)
- 計畫謬誤：Kahneman & Tversky (1979)；Buehler, Griffin & Ross (1994) JPSP 67(3)
- 雪梨歌劇院：Guinness World Records；Flyvbjerg（Oxford）；PMI；澳洲國家博物館
- 盡責性與工作表現：Barrick & Mount (1991) Personnel Psychology 44(1):1-26；Barrick, Mount & Judge 後續整合
- 執行力：Bossidy & Charan (2002) Execution: The Discipline of Getting Things Done
- 第七章「準時到使命必達」四層階梯為老陳個人整理的看法，非學術分類；「on time, on quality」為老陳任職公司的品質政策（個人經驗）
- 緊急重要矩陣：Eisenhower 1954-08-19 Evanston 演說（轉述大學校長）；四象限由 Covey 1989《The 7 Habits》整理
- 80/20 法則：Pareto（義大利土地分布；年份文獻寫 1896 或 1906）；Juran 約 1941 引入品質管理，後稱 vital few / useful many
- 執行意圖：Gollwitzer & Sheeran (2006) Advances in Experimental Social Psychology, 38
- 艾森豪演說：1957-11-14 National Defense Executive Reserve Conference
- Model 299：Air & Space Forces Magazine 2013-08；Smithsonian Air & Space
- Keystone ICU：Pronovost et al. (2006) NEJM 355:2725-32；BMJ 2010 追蹤；HHS 成功案例報告


## 結構
- index.html：版面與程式（章節切換、辭典、自動更新）
- content/：chapters.json、各章 html、glossary.json、qa.json
- version.json、sw.js：自動更新與離線快取（改內容後要同步改 index.html 的 APP_VER 與 version.json）
- tools/build_pdfs.py：產生每章 PDF（尚未使用）
- 名人與真實故事（2026-12-20 補）：孫子〈計篇〉〈作戰篇〉〈火攻篇〉與《史記·伍子胥列傳》（闔廬三年「民勞，未可，且待之」、九年入郢；史記成書距事件約四百年，孫武生平與兵法成書年代有學術爭議，只採史記說法）；Franklin《自傳》第二部分（十三項德行、小冊子、「秩序」與斑點斧頭，Project Gutenberg 公版全文；自傳為自述，難免整理）；《三國志·諸葛亮傳》隆中對；Amundsen／Scott 南極競賽（比較資料多來自後人研究，責任歸屬有爭議）；Jefferson 1803-06-20 致 Lewis 指示信（LoC／Founders Online）；特內里費空難 1977（FAA 與 SKYbrary 整理）；Bannister 1954；大谷翔平目標表（Harada Method，細節依媒體報導）；Wright 兄弟 1901 風洞（NASA Glenn）；Semmelweis（Vienna 產科死亡率，PMC 文獻）；大野耐一《豐田生產方式》5 Whys（Lean Enterprise Institute 引用 Ohno 1988 p.17）；Ford Highland Park 1913-14（The Henry Ford／History）；Shackleton 堅忍號（RMG、Burke Museum）；LTCM 1998（Fed／媒體報導）；Eisenhower 1944-06-05 字條（National Archives／Eisenhower Library）；Hubbard《A Message to Garcia》1899（版本為戲劇化，已註明）；JR 東海新幹線誤點資料（JR Central 官方）；US Airways 1549（FAA lessons learned）；智利礦災 2010；Vasa 1628（Vasa Museum 等）；Knight Capital 2012（SEC 2013-222）；WHO 手術安全檢查表（Haynes et al., NEJM 2009;360:491-499）；曾國藩日課（後人整理，細節未逐條查原典）；1953 英國聖母峰遠征隊（RGS、NOVA 等）
