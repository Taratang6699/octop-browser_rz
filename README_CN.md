<p align="center">
  <img src="assets/images/banner.jpeg" alt="融智浏览器 Banner" width="600" />
</p>

<p align="center">
  <strong>闈㈠悜 Agent 鐨勮交閲忔祻瑙堝櫒鑷姩鍖?鈥斺€?鐩磋繛 CDP锛屽幓鎺?Playwright锛屽畾浣嶆洿鍑嗐€佹洿绋炽€?/strong>
</p>

<p align="center">
  <a href="https://www.python.org/downloads/"><img alt="Python 3.11+" src="https://img.shields.io/badge/python-3.11%2B-blue?logo=python&logoColor=white" /></a>
  <a href="https://github.com/TencentCloud/octop-browser/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green" /></a>
  <a href="https://pypi.org/project/octop-browser/"><img src="https://img.shields.io/pypi/v/octop-browser" alt="PyPI" /></a>
  <a href="https://github.com/astral-sh/ruff"><img alt="Code Style: Ruff" src="https://img.shields.io/badge/code%20style-ruff-000000?logo=ruff&logoColor=white" /></a>
  <a href="https://github.com/TencentCloud/octop-browser"><img alt="GitHub stars" src="https://img.shields.io/github/stars/融智/octop-browser?style=social" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> 路 <b>涓枃</b>
</p>

<p align="center">
  <a href="#-姒傝堪">姒傝堪</a> 路
  <a href="#-浜偣">浜偣</a> 路
  <a href="#-鏍稿績鎶€鏈?>鏍稿績鎶€鏈?/a> 路
  <a href="#-鍔熻兘鐗规€?>鍔熻兘鐗规€?/a> 路
  <a href="#-蹇€熷紑濮?>蹇€熷紑濮?/a> 路
  <a href="#-鐩綍">鐩綍</a>
</p>

---

## 馃搶 姒傝堪

**融智浏览器** 鏄竴涓交閲忕殑 browser-use 鍦烘櫙宸ュ叿锛岀洰鏍囨槸璁?Agent 浣跨敤娴忚鍣?*鏇村噯纭€佹洿鍙潬**銆備笌鍏稿瀷鏂规鍦?Playwright 涔嬩笂鍐嶅寘涓€灞備笉鍚岋紝瀹冪洿鎺ュ惎鍔ㄤ竴涓湡瀹炵殑 Chromium锛屽苟閫氳繃 **Chrome DevTools Protocol锛圕DP锛夌洿杩?*鈥斺€斿幓鎺変腑闂村眰涔嬪悗锛屽厓绱犲畾浣嶅熀浜庡疄鏃?DOM 鐨勭ǔ瀹?ref锛屾彁鍗囧噯纭害銆?

鍦ㄥ疄鐜颁笂锛屽畠鍚姩涓€涓甫 `--remote-debugging-port` 鐨?Chromium 杩涚▼锛屽苟鑷涓?CDP 閫氫俊銆傜敱浜庡厓绱?ref 鐩存帴鏉ヨ嚜瀹炴椂椤甸潰锛孉gent 鎿嶄綔鐨勬槸*鐪熷疄*鑺傜偣锛屼笖杩欎簺 ref 鍦ㄥ洖娴佷笌閲嶆覆鏌撳悗渚濈劧鏈夋晥鈥斺€斿洜姝ゅ姩浣滃噯纭害鏇撮珮銆乼oken 鍗犵敤鏇翠綆锛涢厤鍚堟寔涔呭寲 profile锛岀櫥褰曟€佷篃涓嶄細鍦ㄤ换鍔′腑閫斿け鏁堛€?

> 融智浏览器 鐨勮璁＄洰鏍囷細缁?Agent 涓€涓彲浠ユ斁蹇冩搷浣滅殑娴忚鍣ㄢ€斺€旂偣鍑诲噯纭€乼oken 鍗犵敤浣庛€佺櫥褰曟€佸彲淇濇寔鈥斺€斾互涓€缁勫皬鑰岃鏁寸殑宸ュ叿锛屽鍔犱竴涓绛夌殑 CLI銆?

*璇存槑锛? `install-browser` 鍛戒护涓轰簡涓嬭浇 Chromium 浜岃繘鍒讹紝**鍙兘**涓€娆℃€у紩瀵?Playwright 鏉ュ彇娴忚鍣紱浣?Playwright **涓嶆槸**杩愯鏃朵緷璧栤€斺€擜gent 濮嬬粓閫氳繃 CDP 椹卞姩娴忚鍣ㄣ€?

## 鉁?浜偣

| | 鐗规€?| 璇存槑 |
|---|------|------|
| 鈿?| **鐩磋繛 CDP** | 鐩存帴閫氳繃 CDP 杩炴帴 Chrome锛屾病鏈?Playwright / 涓棿灞?|
| 馃幆 | **鍩轰簬 ref 鐨勫畾浣?* | 绋冲畾鐨勫厓绱?ref 鍦ㄥ竷灞€鍥炴祦鍚庝緷鐒舵湁鏁堬紝鐐瑰嚮绮惧噯鍛戒腑 |
| 馃 | **杞婚噺 DOM** | 鐪?token 鐨勫绾?DOM锛屼繚鎸佹彁绀鸿瘝绮剧畝 |
| 馃攼 | **鐧诲綍鎬佹寔涔呭寲** | 鍩轰簬 profile 鐨勭櫥褰曞湪浼氳瘽闂翠繚鎸侊紝鏃犻渶鍙嶅鐧诲綍 |
| 馃洜锔?| **Agent 宸ュ叿** | 涓€缁勬棤鐘舵€佺殑 `browser_tool`锛岀害 20 涓姩浣?|
| 馃捇 | **CLI** | 姣忎釜鍔ㄤ綔閮芥槸涓€鏉′竴绛夊懡浠?|
| 馃幀 | **褰曞埗涓庡洖鏀?* | 褰曞埗涓€娈垫搷浣滄祦绋嬶紝鍐嶆寜"鎶€鑳藉紩瀵肩殑鏅鸿兘浣撴墽琛?鍥炴斁 |
| 馃 | **MCP 鏈嶅姟** | 鎶婃祻瑙堝櫒鏆撮湶缁欎换鎰忔敮鎸?MCP 鐨?Agent |

## 馃 鏍稿績鎶€鏈?

| 灞傜骇 | 鎶€鏈?|
|------|------|
| **璇█** | Python 3.11+ |
| **浼犺緭** | 鍩轰簬 `websockets` 鐨?CDP锛堣嚜鐮斿紓姝ュ鎴风锛?|
| **鍚姩** | `subprocess` 鍚姩甯?`--remote-debugging-port` 鐨?Chromium |
| **DOM** | 澶氱骇鏋勫缓鍣?+ 绋冲畾 `ref` 浣撶郴 |
| **宸ュ叿** | 鏃犵姸鎬佺殑 `browser_tool` 鍔ㄤ綔闆?|
| **褰曞埗** | 娉ㄥ叆寮?JS 褰曞埗 + 璇箟褰掑苟 + 鎶€鑳界敓鎴?|
| **鎺ュ彛** | CLI + MCP 鏈嶅姟 |
| **鏋勫缓 / 璐ㄩ噺** | hatchling 路 ruff 路 mypy 路 pytest |

## 馃 鍔熻兘鐗规€?

### 娴忚鍣ㄥ伐鍏?

`browser_tool(action=...)` 鎻愪緵浠ヤ笅鍔ㄤ綔锛?

| 鍔ㄤ綔 | 璇存槑 | 鍔ㄤ綔 | 璇存槑 |
|------|------|------|------|
| `navigate` | 褰撳墠鏍囩椤佃烦杞?| `select` | 閫夋嫨涓€涓?`<select>` 閫夐」 |
| `dom_tree` | 杈撳嚭澶氱骇 DOM | `scroll` | 婊氬姩瑙嗗彛 |
| `screenshot` | 鎴浘 | `hover` | 鎮仠鍏冪礌 |
| `click` | 鎸?ref 鐐瑰嚮 | `eval_js` | 鎵ц JavaScript |
| `type` | 鎸?ref 杈撳叆鏂囨湰 | `go_back` / `go_forward` | 鍘嗗彶瀵艰埅 |
| `fill` | 鎸?ref 濉〃 | `reload` | 鍒锋柊椤甸潰 |
| `press` | 鎸変笅鎸夐敭 | `new_tab` / `close_tab` | 鏍囩椤垫帶鍒?|
| `wait` | 绛夊緟鏉′欢婊¤冻 | `switch_tab` / `list_tabs` | 鏍囩椤电鐞?|
| | | `close_session` | 鍏抽棴 CDP 杩炴帴锛堜紶 `kill=True` 鍙悓鏃剁粨鏉?Chrome锛?|

### CDP 浼氳瘽
- `BrowserSession.create(profile=...)` 鎵撳紑涓€涓寔涔呭寲鐨?Chromium 浼氳瘽銆?
- 鏃犵姸鎬佽緟鍔╋細`browser_tool(action="navigate", url=..., profile="work")`銆?
- 璁剧疆 `BROWSER_USE_IDLE_TIMEOUT_MINUTES` 鍚庯紝鏈湴 Chrome profile 鍦ㄦ病鏈夌湡瀹?
  CDP 鎿嶄綔杈惧埌鎸囧畾鍒嗛挓鏁版椂鑷姩閫€鍑猴紱榛樿 `0` 琛ㄧず绂佺敤銆?
- `await session.close(kill=True)` 鎴?
  `browser_tool(action="close_session", profile="work", kill=True)` 鍙珛鍗崇粨鏉?
  鏈湴 Chrome 杩涚▼锛涚鐩?profile 鍜岀櫥褰曠姸鎬佷細淇濈暀銆?

### CLI
姣忎釜宸ュ叿鍚屾椂鏄竴鏉?CLI 鍛戒护锛?

```bash
octop-browser install-browser     # 涓嬭浇 Chromium 浜岃繘鍒讹紙涓€娆℃€э級
octop-browser navigate "https://example.com" --profile work
octop-browser dom-tree --profile work
octop-browser click --ref inp_1 --profile work
octop-browser type "octop" --ref inp_1 --profile work
octop-browser screenshot --profile work
octop-browser close-session --kill --profile work   # 鍚屾椂缁撴潫 Chrome 杩涚▼
# 浼氳瘽锛歰pen / close-session / new-tab / switch-tab / close-tab / list-tabs
```

### 褰曞埗涓庡洖鏀?
融智浏览器 鍙互**褰曞埗**鐪熷疄娴忚杩囩▼骞?*鍥炴斁**锛?

1. `octop-browser record daemon-start` 鈥斺€?鍚姩甯搁┗褰曞埗瀹堟姢杩涚▼銆?
2. `octop-browser record start` 鈥斺€?寮€濮嬪綍鍒跺綋鍓嶆爣绛鹃〉銆?
3. 姝ｅ父娴忚銆備竴灏忔娉ㄥ叆鑴氭湰浼氭崟鑾风偣鍑汇€佽緭鍏ャ€佽烦杞笌鎻愪氦锛屽苟瀵规晱鎰熷瓧娈靛仛鑴辨晱銆?
4. `octop-browser record stop` 鈥斺€?鍋滄褰曞埗銆?
5. `octop-browser record generate-steps <id>` 鈥斺€?鏌ョ湅璇箟鍖栨楠わ紱`record generate-skill <id>` 鐢熸垚涓€浠借崏绋跨増 **Skill**锛坄draft.skill.md`锛夈€?
6. `octop-browser replay run <id>` 鈥斺€?浠?*鎶€鑳藉紩瀵肩殑鏅鸿兘浣撴墽琛?*鏂瑰紡鍥炴斁锛堟ā鍨嬪鐜版剰鍥撅紝鑰岄潪鑴嗗急鐨勫潗鏍?ref锛夈€?

鍙敤 `record list` / `record show <id>` / `record status` / `record doctor` 绠＄悊褰曞埗鍐呭銆?

### MCP 鏈嶅姟
`octop-browser` 鑷甫涓€涓?MCP 鏈嶅姟锛屼换鎰忔敮鎸?MCP 鐨?Agent 閮借兘閫氳繃鍚屼竴濂楀伐鍏烽┍鍔ㄦ祻瑙堝櫒銆?

```bash
python -m octop_browser.mcp_server   # 鎴栵細make mcp
```

瀹冮€氳繃 stdio 鎻愪緵 MCP 鍗忚锛岃繖涔熸槸澶氭暟 Agent 瀹㈡埛绔粯璁や娇鐢ㄧ殑浼犺緭鏂瑰紡銆?

鍦?MCP 渚э紝姣忎釜鍔ㄤ綔閮芥槸涓€涓互鍏跺懡鍚嶇殑鐙珛宸ュ叿 鈥斺€?`browser_navigate`銆乣browser_click`銆?
`browser_dom_tree`銆乣browser_close_session`銆乣browser_record_start`銆乣install_browser` 鈥︹€?
鑰屼笉鏄竴涓粺涓€鍒嗗彂鐨勫伐鍏枫€傚弬鏁颁笌 Python API 涓€鑷达紝鍥犳 `browser_close_session` 鍚屾牱
鎺ュ彈 `kill` 鏉ョ粨鏉?Chrome 杩涚▼銆?

### Agent 鎶€鑳?
`skills/` 鐩綍鎻愪緵浜嗗紑绠卞彲鐢ㄧ殑 Skill 鏂囦欢锛屼緵鏀寔鎶€鑳藉姞杞界殑 Agent 鐩存帴浣跨敤鈥斺€?
`skills/octop-browser/SKILL.md`锛堣嫳鏂囷級涓?`skills/octop-browser-zh/SKILL.md`锛堜腑鏂囷級銆?
瀹冧滑鍥哄寲浜嗗畨鍏ㄧ敤娉曪細姣忔 `click` 涔嬪墠鍏堣窇 `dom-tree`銆佷紶 `ref` 鑰屼笉鏄潗鏍囥€?
鐢ㄥ懡鍚?profile 澶嶇敤鐧诲綍鎬併€俙record generate-skill` 鐢熸垚鐨勮崏绋?Skill 涔熸槸鍚屼竴鏍煎紡銆?

## 馃殌 蹇€熷紑濮?

### 鐜瑕佹眰
- **Python 3.11+** 鈥斺€?宸插湪 3.11 / 3.12 楠岃瘉銆傚熀浜庡畠鏋勫缓鐨勪笂灞傚簲鐢紙濡?融智锛?
  鍙兘瑕佹眰鏇撮珮鐗堟湰锛屼互鍏惰嚜韬枃妗ｄ负鍑嗐€?
- 涓€涓?Chromium / Chrome 浜岃繘鍒讹紙鐢?`install-browser` 鑷姩涓嬭浇锛?

### 1. 瀹夎

```bash
pip install octop-browser
octop-browser install-browser    # 涓€娆℃€т笅杞?Chromium 浜岃繘鍒?
```

### 2. 浣滀负搴撲娇鐢?

```python
from octop_browser import BrowserSession

async with await BrowserSession.create(profile="default") as session:
    await session.navigate("https://example.com")
    dom = await session.dom_tree()
    await session.click(ref="btn_1")
```

鎴栦互鏃犵姸鎬佹柟寮忥細

```python
from octop_browser import browser_tool

await browser_tool(action="navigate", url="https://example.com", profile="work")
```

### 3. 浣滀负 CLI 浣跨敤

```bash
octop-browser --help
octop-browser --version
octop-browser navigate "https://example.com" --profile work
octop-browser dom-tree --profile work
octop-browser dom-tree --help
```

椤跺眰甯姪浼氬垪鍑烘墍鏈夊懡浠ゅ拰甯哥敤绀轰緥銆傛瘡涓懡浠や篃鏈夌嫭绔嬪府鍔╅〉锛屽寘鍚綍鍒剁瓑
宓屽鍛戒护锛屼緥濡?`octop-browser record start --help`銆?

### 4. 褰曞埗涓€娈垫祦绋?

```bash
octop-browser record daemon-start
octop-browser record start
# ... 鍦ㄩ〉闈笂鎿嶄綔 ...
octop-browser record stop
octop-browser record generate-skill <recording_id>   # 鐢熸垚涓€浠借崏绋跨増 Skill
octop-browser replay run <recording_id>              # 鍥炴斁
```

## 馃搼 鐩綍

- [姒傝堪](#-姒傝堪)
- [浜偣](#-浜偣)
- [鏍稿績鎶€鏈痌(#-鏍稿績鎶€鏈?
- [鍔熻兘鐗规€(#-鍔熻兘鐗规€?
- [蹇€熷紑濮媇(#-蹇€熷紑濮?
- **鍙傝€?*
  - [CLI 鍙傝€僝(#-cli-鍙傝€?
  - [Python API](#-python-api)
  - [閰嶇疆](#-閰嶇疆)
  - [寮€鍙慮(#-寮€鍙?
- **椤圭洰淇℃伅**
  - [璐＄尞](#-璐＄尞)
  - [鐩稿叧椤圭洰](#-鐩稿叧椤圭洰)
  - [璁稿彲璇乚(#-璁稿彲璇?

## 馃摉 CLI 鍙傝€?

浣跨敤 `octop-browser --help` 鏌ョ湅瀹屾暣鍛戒护鍒楄〃锛屼娇鐢?
`octop-browser <command> --help` 鏌ョ湅鍏蜂綋鍙傛暟銆俙--version` 浼氭墦鍗板凡瀹夎鍖呯殑鐗堟湰銆?

| 鍛戒护 | 璇存槑 |
|------|------|
| `install-browser` | 涓嬭浇 Chromium 浜岃繘鍒讹紙涓€娆℃€у紩瀵硷級 |
| `navigate` | 璁╁綋鍓嶆爣绛鹃〉璺宠浆鍒版寚瀹?URL |
| `open` | 鍚姩浼氳瘽锛屽苟鎶婁竴涓垨澶氫釜 URL 鍒嗗埆寮€鎴愭爣绛鹃〉 |
| `dom-tree` | 鎵撳嵃澶氱骇 DOM |
| `screenshot` | 鎴浘 |
| `click` / `type` / `fill` / `press` | 鎸?ref 浜や簰 |
| `wait` / `select` / `scroll` / `hover` | 椤甸潰鎺у埗 |
| `eval-js` | 鎵ц JavaScript |
| `go-back` / `go-forward` / `reload` | 鍘嗗彶 / 鍒锋柊 |
| `new-tab` / `switch-tab` / `close-tab` / `list-tabs` | 鏍囩椤电鐞?|
| `close-session` | 鏂紑璇?profile 鐨?CDP 浼氳瘽銆侰hrome 缁х画杩愯锛屽悗缁懡浠ゅ彲閲嶆柊鎺ュ叆锛涘姞 `--kill` 鍒欑粨鏉熻繘绋嬪苟閲婃斁绔彛 |
| `record ...` | `doctor`銆乣daemon-start`銆乣daemon-stop`銆乣status`銆乣start`銆乣stop`銆乣list`銆乣show`銆乣generate-steps`銆乣generate-skill` |
| `replay run <id>` | 鍥炴斁涓€娈靛綍鍒舵祦绋?|

### 褰曞埗涓庡洖鏀鹃€夐」

| 閫夐」 | 鍙栧€?| 浣滅敤 |
|------|------|------|
| `record start --privacy` | `none` 路 `mask-sensitive` *锛堥粯璁わ級* 路 `mask-all` | 鍦ㄥ啓鍏ョ鐩樺墠瀵硅緭鍏ュ€煎仛鑴辨晱銆俙mask-sensitive` 浠呰劚鏁忕湅璧锋潵鏁忔劅鐨勫瓧娈碉紙`password`銆乣token`銆乣secret`銆乣otp`銆乣jwt` 绛夊叧閿瘝锛屽尮閰嶅瓧娈电殑 type / name / id / placeholder / label锛夛紱`mask-all` 鑴辨晱鎵€鏈夎緭鍏ュ€?|
| `replay run --input key=value` | 鍙噸澶嶄紶鍏?| 鍦ㄥ洖鏀炬椂涓?`{{鍗犱綅绗}` 姝ラ鎻愪緵鍙栧€?|

琚劚鏁忕殑鍊间細浠ュ崰浣嶇 `{{sensitive_value}}` 淇濆瓨锛屽洜姝ゅ寘鍚櫥褰曠殑褰曞埗渚濈劧鍙互瀹夊叏鍥炴斁鈥斺€?
鎶婂瘑閽ユ斁鍦ㄧ幆澧冨彉閲忛噷锛屽洖鏀炬椂鍐嶄紶鍏ワ細

```bash
octop-browser replay run <recording_id> --input sensitive_value="$MY_PASSWORD"
```

### DOM 绾у埆

`dom-tree`锛堜互鍙?`dom_tree` 鍔ㄤ綔锛夐€氳繃 `--level` 鍦ㄧ粏鑺備笌 token 涔嬮棿鍙栬垗锛?

| 绾у埆 | 寮€閿€ | 鍐呭 |
|------|------|------|
| `minimal` | ~50 tokens | 浠呮爣棰?/ URL |
| `interactive` *锛堥粯璁わ級* | ~200鈥?00 | 鍙偣鍑?/ 鍙緭鍏ュ厓绱狅紝甯?`ref` |
| `full` | ~1k鈥?k | 瀹屾暣鍙椤甸潰 |
| `structured` | 涓嶅浐瀹?| JSON锛屼究浜庣▼搴忓寲澶勭悊 |

```bash
octop-browser dom-tree --level minimal      # 浣庢垚鏈‘璁ら〉闈㈢姸鎬?
octop-browser dom-tree --level structured   # 渚涜剼鏈秷璐圭殑 JSON
```

## 馃悕 Python API

### 瀵煎嚭绗﹀彿

浠ヤ笅閮藉彲浠ヤ粠鍖呮牴瀵煎叆锛歚from octop_browser import ...`

| 绗﹀彿 | 绫诲瀷 | 浣滅敤 |
|------|------|------|
| `BrowserSession` | 绫?| 鎸佷箙鍖?CDP 浼氳瘽 鈥斺€?`await BrowserSession.create(profile="work")` |
| `browser_tool` | 寮傛鍑芥暟 | 鏃犵姸鎬佸崟娆″姩浣?鈥斺€?`await browser_tool(action="click", ref="btn_1")` |
| `ToolResult` | 妯″瀷 | 鎵€鏈変細璇濇柟娉曚笌 `browser_tool()` 鐨勮繑鍥炲€?|
| `ActionMetrics` | 妯″瀷 | 鍗曟鍔ㄤ綔鐨勮€楁椂 / token 璁℃暟 |
| `TabInfo` | 妯″瀷 | 鍗曚釜鏍囩椤碉細`tab_id` 路 `url` 路 `title` 路 `active` |
| `融智Settings` | 妯″瀷 | 瀹屾暣閰嶇疆瀵硅薄 鈥斺€?閫氳繃 `BrowserSession.create(settings=...)` 浼犲叆 |
| `settings` | 瀹炰緥 | 杩涚▼绾ч粯璁ら厤缃紝瀵煎叆鏃朵粠鐜鍙橀噺鏋勫缓 |
| `BrowserMode` | 绫诲瀷 | `Literal["auto", "headed", "headless"]` |
| `chromium_executable` | 鍑芥暟 | 杩斿洖鍙楃 Chromium 浜岃繘鍒惰矾寰勶紝涓嶅瓨鍦ㄦ椂涓?`None` |
| `ensure_chromium` | 鍑芥暟 | 闃诲寮忓畨瑁?鈥斺€?浜岃繘鍒跺氨缁悗杩斿洖 `True` |
| `install_chromium_stream` | 寮傛鐢熸垚鍣?| 鍚屾牱鐨勫畨瑁呮祦绋嬶紝浣嗕互浜嬩欢娴佽緭鍑猴紝渚夸簬鍋氳繘搴︾晫闈?|
| `InstallEvent` | TypedDict | 鍗曟潯瀹夎浜嬩欢锛歚log` 鏃ュ織琛岋紝鎴栫粓鎬?`done` / `success` / `error` |

### 杩斿洖缁撴灉

鎵€鏈変細璇濇柟娉曚笌 `browser_tool()` 璋冪敤閮借繑鍥?`ToolResult`锛?

| 瀛楁 | 绫诲瀷 | 璇存槑 |
|------|------|------|
| `success` | `bool` | `False` 琛ㄧず鍔ㄤ綔澶辫触 鈥斺€?闇€鏌ョ湅 `error` |
| `content` | `str` \| `dict` | 涓昏杞借嵎锛欴OM 鏂囨湰銆佹埅鍥捐矾寰勩€丣S 杩斿洖鍊肩瓑 |
| `error` | `str` \| `None` | 澶辫触鍘熷洜锛涙垚鍔熸椂涓?`None` |
| `metrics` | `ActionMetrics` | `action` 路 `duration_ms` 路 `dom_nodes_scanned` 路 `estimated_tokens` 路 `screenshot_size_kb` |
| `metadata` | `dict` \| `None` | 鍙€夋梺璺俊鎭?鈥斺€?渚嬪 `screenshot` 浼氬湪姝ゅ洖浼犻〉闈?url / 鏍囬 |

```python
res = await session.dom_tree(level="interactive")
if res.success:
    print(res.content, res.metrics.estimated_tokens)
```

`session.metrics_summary()` 鍙眹鎬绘暣涓細璇濈殑绱鎸囨爣銆?

### 閽╁瓙锛圚ooks锛?

`BrowserSession` 娣峰叆浜?`HooksMixin`锛屽彲浠ユ敞鍐屽洖璋冩潵瑙傛祴姣忎釜鍔ㄤ綔锛?

```python
@session.on("after_action")
async def log_metrics(metrics):  # metrics: ActionMetrics
    print(metrics.action, metrics.duration_ms)
```

| 浜嬩欢 | 杞借嵎 | 瑙﹀彂鏃舵満 |
|------|------|----------|
| `before_action` | `dict` 鈥斺€?`{"action": str, "params": dict}` | 姣忎釜鍔ㄤ綔娲惧彂涔嬪墠 |
| `after_action` | `ActionMetrics` | 鍔ㄤ綔鎵ц鎴愬姛涔嬪悗 |
| `action_error` | `ToolResult` | 鍔ㄤ綔杩斿洖 `success=False` 涔嬪悗 |
| `page_navigated` | 鈥斺€?| 棰勭暀锛歚on()` 鎺ュ彈璇ヤ簨浠讹紝浣嗙洰鍓嶅皻鏈Е鍙?|

鍥炶皟鍙互鏄悓姝ユ垨寮傛鍑芥暟锛涢挬瀛愬唴閮ㄦ姏鍑虹殑寮傚父浼氳璁板綍鏃ュ織锛屼笉浼氭墦鏂姩浣滄湰韬€?

## 鈿欙笍 閰嶇疆

鎵€鏈夐厤缃」閮藉湪瀵煎叆鏃朵粠鐜鍙橀噺璇诲彇銆備綘涔熷彲浠ユ樉寮忔瀯閫?`融智Settings`
骞朵紶缁?`BrowserSession.create()`锛?

```python
from octop_browser import BrowserSession, 融智Settings

settings = 融智Settings(cdp_port_start=9300, cdp_timeout=60.0)
session = await BrowserSession.create(profile="work", settings=settings)
```

| 鍙橀噺 | 榛樿鍊?| 浣滅敤 |
|------|--------|------|
| `BROWSER_USE_MODE` | `auto` | 鍚姩妯″紡锛歚auto` / `headed` / `headless`锛坅uto 鍦?macOS/Windows 鎴栬缃簡 `DISPLAY` 鏃朵娇鐢ㄦ湁澶存ā寮忥級 |
| `BROWSER_USE_CDP_WS_URL` | *锛堟湭璁剧疆锛? | 鐩存帴杩炴帴宸叉湁鐨?Chrome DevTools WebSocket URL 鈥斺€?鐢ㄤ簬杩滅▼ / Docker 涓殑 Chrome锛岃烦杩囨湰鍦板惎鍔ㄥ櫒 |
| `BROWSER_USE_CHROME_BIN` | 鑷姩鎺㈡祴 | Chrome / Chromium 鍙墽琛屾枃浠剁殑缁濆璺緞 |
| `BROWSER_USE_PROFILES_DIR` | `~/.octop-browser/profiles` | Chrome user-data-dir 鐨勬牴鐩綍 |
| `BROWSER_USE_SCREENSHOTS_DIR` | `~/.octop-browser/screenshots` | `screenshot` 鍔ㄤ綔鍐欏叆 PNG 鐨勭洰褰?|
| `BROWSER_USE_CDP_HOST` | `localhost` | 鎻愪緵 CDP 绔偣鐨勪富鏈?|
| `BROWSER_USE_CDP_PORT_START` | `9222` | 鍒嗛厤缁?profile 鐨勮捣濮?CDP 璋冭瘯绔彛 |
| `BROWSER_USE_CDP_TIMEOUT` | `30.0` | 绛夊緟 CDP 鍛戒护鍝嶅簲鐨勭鏁?|
| `BROWSER_USE_VIEWPORT_WIDTH` | `1440` | 瑙嗗彛瀹藉害锛圕SS 鍍忕礌锛?|
| `BROWSER_USE_VIEWPORT_HEIGHT` | `900` | 瑙嗗彛楂樺害锛圕SS 鍍忕礌锛?|
| `BROWSER_USE_IDLE_TIMEOUT_MINUTES` | `0`锛堝叧闂級 | 鏈湴鎵樼鐨?Chrome 鍦ㄦ棤鐪熷疄 CDP 娲诲姩 N 鍒嗛挓鍚庤嚜鍔ㄥ叧闂?|
| `BROWSER_USE_LAUNCH_RETRIES` | `20` | 鍚姩鍚庤疆璇?Chrome 鐨勬鏁?|
| `BROWSER_USE_LAUNCH_DELAY` | `0.25` | 姣忔鍚姩杞鐨勯棿闅旂鏁?|
| `BROWSER_USE_CDP_MAX_MESSAGE_SIZE` | `33554432`锛?2 MiB锛?| CDP WebSocket 鍗曞抚涓婇檺锛沗0` 琛ㄧず涓嶉檺鍒讹紙瓒呭ぇ椤甸潰鎴浘鏃跺彲璋冮珮锛?|
| `BROWSER_USE_NO_SANDBOX` | 鑷姩鎺㈡祴 | 寮哄埗寮€鍚紙`1`锛夋垨绂佺敤锛坄0`锛塦--no-sandbox`銆傛湭璁剧疆鏃讹紝浠呭湪鍐呮牳绂佹闈炵壒鏉冪敤鎴峰懡鍚嶇┖闂达紙瀹瑰櫒涓父瑙侊級鏃惰嚜鍔ㄦ坊鍔?|
| `BROWSER_USE_DISABLE_GPU` | 鑷姩锛堟棤澶存椂寮€鍚級 | 寮哄埗寮€鍚紙`1`锛? 绂佺敤锛坄0`锛塦--disable-gpu`銆傞粯璁ゆ棤澶存ā寮忓紑鍚紝鏈夊ご妯″紡鍏抽棴 |
| `BROWSER_USE_DISABLE_DEV_SHM_USAGE` | 鑷姩锛圠inux 寮€鍚級 | 寮哄埗寮€鍚紙`1`锛? 绂佺敤锛坄0`锛塦--disable-dev-shm-usage`銆傞粯璁ゅ湪 Linux 寮€鍚€斺€擠ocker 榛樿鐨?64 MiB `/dev/shm` 瀵?Chrome 鏉ヨ澶皬 |

## 馃洜锔?寮€鍙?

**鐜瑕佹眰锛?* Python 3.11+銆乕uv](https://docs.astral.sh/uv/)

```bash
make install          # uv sync --extra dev锛堟棤 uv 鏃跺洖閫€鍒?pip install -e ".[dev]"锛?
make all              # 鏍煎紡鍖?+ 闈欐€佹鏌?+ 绫诲瀷妫€鏌?+ 娴嬭瘯
```

## 馃 璐＄尞

1. Fork 鏈粨搴?
2. 鍒涘缓鐗规€у垎鏀紙`git checkout -b feature/amazing-feature`锛?
3. 鎻愪氦鍓嶈繍琛?`make all`
4. 鍚?`develop` 鍙戣捣 Pull Request

鍒嗘敮銆丳R 涓庡彂鐗堟祦绋嬭 [CONTRIBUTING.md](CONTRIBUTING.md)锛坄release/*` 鈫?`main` 鍚堝苟鍚庤嚜鍔ㄥ彂甯冨埌 PyPI锛夈€?

鍙戠幇瀹夊叏婕忔礊锛熻鎸?[SECURITY.md](SECURITY.md) 涓殑绉佸瘑鎶湶娴佺▼鍙嶉锛屼笉瑕佺洿鎺ュ紑鍏紑 issue銆?
鍚勭増鏈殑鍙樻洿璇存槑瑙?[CHANGELOG.md](CHANGELOG.md)銆?

## 馃敆 鐩稿叧椤圭洰

| 椤圭洰 | 璇存槑 |
|------|------|
| [harness-agent](https://github.com/融智/harness-agent) | 椹卞姩娴忚鍣ㄥ伐鍏风殑 Agent 杩愯鏃?|
| [harness-memory](https://github.com/融智/harness-memory) | 闈㈠悜娴忚鍣?Agent 鐨勮蹇嗙郴缁?|
| [harness-gateway](https://github.com/融智/harness-gateway) | 澶氬钩鍙?IM 閫氶亾妗ユ帴 |
| [融智](https://github.com/融智/融智) | 缁勫悎 Harness 鎶€鏈爤鐨勮嚜鎵樼鍔╂墜 |

## 馃搫 璁稿彲璇?

鏈」鐩熀浜?[MIT 璁稿彲璇乚(LICENSE) 寮€婧愩€?


