---
name: octop-browser-zh
description: AI 娴忚鍣ㄨ嚜鍔ㄥ寲宸ュ叿锛屽熀浜?CDP 鍗忚銆傞渶瑕佹帶鍒舵祻瑙堝櫒銆侀〉闈㈠鑸€佺偣鍑诲厓绱犮€佸～鍐欒〃鍗曘€佹彁鍙栧唴瀹规垨鎴浘鏃朵娇鐢ㄣ€?
allowed-tools: Bash
---

# octop-browser 娴忚鍣ㄨ嚜鍔ㄥ寲

閫氳繃 Bash 宸ュ叿璋冪敤 `octop-browser` CLI 鏉ラ┍鍔ㄤ竴涓湡瀹炵殑 Chrome 娴忚鍣?
锛堝熀浜?Chrome DevTools Protocol锛夈€傚悓涓€涓?profile 鐨勫娆″懡浠や細 attach 鍒?
鍚屼竴涓?Chrome 杩涚▼锛屽洜姝や竴杩炰覆鍛戒护鍏变韩涓€涓寔涔呬細璇濄€?

## 鏍稿績瑙勫垯

1. **`click` 涔嬪墠蹇呴』鍏堣窇 `dom-tree`** 鈥?椤甸潰璺宠浆鍚?ref 浼氬け鏁堛€?
2. **榛樿鐢?`--level interactive`**锛堢害 200-500 token锛夛紝杩斿洖鎵€鏈夊彲浜や簰鍏冪礌銆?
3. **鍙兂纭椤甸潰鐘舵€佹椂鐢?`--level minimal`**锛堢害 50 token锛夈€?
4. **闇€瑕佽鍏ㄦ枃鍐呭鏃舵墠鐢?`--level full`**锛堢害 1000-3000 token锛夈€?
5. **瑕?JSON 缁撴瀯鍖栨暟鎹敤 `--level structured`**銆?
6. **绂佹纭紪鐮佸潗鏍?* 鈥?濮嬬粓鐢?`dom-tree` 杩斿洖鐨?`--ref`銆?
7. **鐢ㄥ懡鍚?profile 鎸佷箙鍖栫櫥褰曟€?*锛歚--profile work`銆乣--profile github`銆?
8. **閬囧埌 CDP 閿欒**锛氳窇 `dom-tree --level minimal` 纭椤甸潰鐘舵€侊紝鍐嶉噸璇曘€?
9. **缁撴潫鏃惰窇 `close-session --profile <鍚嶇О>`**锛氫粎鏂紑 CDP锛孋hrome 杩涚▼淇濈暀浠ヤ究涓嬫 attach銆?

## 鏍囧噯宸ヤ綔娴?

```bash
# 1. 瀵艰埅
octop-browser navigate "https://example.com" --profile default

# 2. 鑾峰彇鍙氦浜掑厓绱犲拰 ref
octop-browser dom-tree --profile default
# 杈撳嚭锛?
#   [ref=inp_1] input[text] placeholder="鎼滅储"
#   [ref=btn_2] button "鎼滅储"

# 3. 鐢?ref 鎿嶄綔 鈥斺€?绂佹鐚滄祴鍧愭爣
octop-browser click --ref inp_1 --profile default
octop-browser type "hello" --profile default
octop-browser click --ref btn_2 --profile default

# 4.锛堝彲閫夛級淇濆瓨鎴浘浣滀负璇佹嵁
octop-browser screenshot --path /tmp/result.png --profile default
```

浠讳綍鍛戒护鍔?`--json` 鍗冲彲杩斿洖瀹屾暣鐨?`ToolResult` 缁撴瀯锛坰uccess / content /
metrics / metadata / error锛夛紝閫傚悎鑴氭湰瑙ｆ瀽锛涗笉鍔犲垯杈撳嚭浜虹被鍙嬪ソ鐨勬枃鏈€?

## 鍛戒护閫熸煡琛?

| 鍛戒护 | 蹇呭～ | 甯哥敤閫夐」 |
|---|---|---|
| `navigate <url>` | url | `--profile`銆乣--json` |
| `dom-tree` | 鈥?| `--level {minimal,interactive,full,structured}` |
| `screenshot` | 鈥?| `--full-page`銆乣--element-ref REF`銆乣--path PATH` |
| `click` | 涓夐€変竴锛歚--ref REF` / `--selector CSS` / `--xy X Y` | |
| `type <text>` | text | `--ref REF`锛堝厛鐐瑰嚮鍐嶈緭鍏ワ級 |
| `scroll` | 鈥?| `--direction {up,down,left,right}`銆乣--amount N` |
| `hover <ref>` | ref | |
| `eval-js <expression>` | expression | |
| `go-back` / `go-forward` / `reload` | 鈥?| |
| `list-tabs` | 鈥?| |
| `new-tab` | 鈥?| `--url URL` |
| `switch-tab <tab_id>` | tab_id | |
| `close-tab` | 鈥?| `--tab-id ID` |
| `close-session` | 鈥?| 锛堜粎 `--profile`锛?|

鎵€鏈夊姩浣滃懡浠ら兘鏀寔 `--profile`銆乣--json`锛屼互鍙?`--auto` / `--headed` /
`--headless` 涓夐€変竴銆傛敞鎰忥細launch-mode 浠呭湪璇?profile 鐨?**棣栨** 璋冪敤鏃?
鐢熸晥锛屼箣鍚庝細澶嶇敤宸茬粡鍦ㄨ窇鐨?Chrome 杩涚▼銆?

## 鎴浘

`screenshot` 鐩存帴钀界洏骞舵墦鍗?*鏂囦欢璺緞**锛堜笉鏄?base64锛夈€傚姞 `--json` 鏃?
`metadata` 浼氬甫 `url` / `title` / `width` / `height` / `size_kb` / `full_page`銆?

- 榛樿璺緞锛歚BROWSER_USE_SCREENSHOTS_DIR/octop-<鏃堕棿鎴?.png`
  锛堥粯璁?`~/.octop-browser/screenshots/`锛?
- `--full-page` 鈥斺€?涓€娆℃姄鏁撮〉鍙粴鍔ㄥ尯鍩?
- `--element-ref btn_2` 鈥斺€?鎴煇涓厓绱狅紙涓?`--full-page` 浜掓枼锛屽厓绱犱紭鍏堬級
- `--path /tmp/latest.png` 鈥斺€?鍥哄畾璺緞锛岄噸澶嶈皟鐢ㄨ鐩?

## 閰嶇疆锛堢幆澧冨彉閲忥級

鎵€鏈夐厤缃兘閫氳繃鐜鍙橀噺椹卞姩锛屽紑鍙?CI/鐢熶骇鏃犻渶鏀逛唬鐮併€?

| 鍙橀噺 | 榛樿 | 鐢ㄩ€?|
|---|---|---|
| `BROWSER_USE_MODE` | `auto` | `auto` / `headed` / `headless`锛坅uto 鎸?`DISPLAY` 鑷姩鍒ゅ畾锛?|
| `BROWSER_USE_PROFILES_DIR` | `~/.octop-browser/profiles` | Chrome user-data-dir 鏍圭洰褰?|
| `BROWSER_USE_SCREENSHOTS_DIR` | `~/.octop-browser/screenshots` | 鎴浘榛樿杈撳嚭鐩綍 |
| `BROWSER_USE_CHROME_BIN` | 鑷姩鎺㈡祴 | Chrome 璺緞锛堜篃浼氳嚜鍔ㄥ彂鐜?Playwright 鑷甫鐨?Chromium锛?|
| `BROWSER_USE_CDP_HOST` | `localhost` | 杩滅/Docker 涓殑 Chrome 涓绘満 |
| `BROWSER_USE_CDP_WS_URL` | 鈥?| 璺宠繃鍚姩鍣紝鐩存帴杩炴寚瀹?WebSocket URL |

## 鐧诲綍鎬佸鐢?

Profile 鏁版嵁瀛樺偍鍦?`~/.octop-browser/profiles/<鍚嶇О>/`锛屽鐢ㄧ浉鍚?profile 鍚?
鍗冲彲鑷姩澶嶇敤 Chrome cookies锛屾棤闇€閲嶆柊璁よ瘉銆?

```bash
# 棣栨杩愯锛氭墜鍔ㄥ畬鎴愮櫥褰曪紙闇€瑕佹闈?--headed 妯″紡锛?
octop-browser navigate "https://github.com/login" --profile github --headed
# ... 鍦ㄦ祻瑙堝櫒涓畬鎴愮櫥褰?...

# 鍚庣画鎵€鏈夎皟鐢細鑷姩澶嶇敤鐧诲綍鎬?
octop-browser navigate "https://github.com" --profile github
```

## 瀹夎

```bash
pip install octop-browser

# 闇€瑕佸畨瑁?Chrome 鎴?Chromium锛?
# Ubuntu: sudo apt install chromium-browser
# macOS:  brew install --cask google-chrome
# 娌℃湁绯荤粺娴忚鍣ㄦ椂锛歰ctop-browser install-browser
#   锛堜細鑷姩 pip install playwright 骞朵笅杞?Chromium锛涢瑁呭ソ鐨勯暅鍍忓彲璁?
#    OCTOP_SKIP_PLAYWRIGHT_PIP=1 璺宠繃 pip 姝ラ锛?
```

## Python API锛堝彲閫夛級

濡傛灉浣犳洿鎰挎剰鎶?octop-browser 宓岃繘 Python 鑴氭湰鑰屼笉鏄蛋 shell锛?
`from octop_browser import browser_tool` 鎻愪緵绛変环鐨勫叆鍙ｏ紝杩斿洖 `ToolResult`銆?
浣嗗 skill / agent 鍦烘櫙锛屾帹鑽愮敤 CLI 鈥斺€?璋冪敤鏂规棤闇€绠＄悊鐘舵€侊紝shell 涓婁笅鏂囦篃鏇?
鐩存帴銆?

## 浠ｇ爜浠撳簱

https://github.com/TencentCloud/octop-browser


