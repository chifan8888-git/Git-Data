# AI 應用規劃師（中級）題庫更新與 `index.html` 重新製作標準流程

本文件記錄「AI 應用規劃師（中級）能力鑑定輔考平台」從**原始試題 PDF 解析、圖片提取、題庫與詳解對齊、自動化零錯誤稽核，到重新打包單一整合版 `index.html`** 的完整標準作業流程（SOP）。後續若有新增歷屆試題（如 115 年第 2 次、116 年等）或更新學習教材，皆可依此流程重新製作。

---

## 一、專案目錄與核心檔案結構

```text
AI 應用規劃師(中級)/
├── index.html                  # 單一整合版網頁（內嵌 CSS、QUESTIONS_DATABASE、LEARNING_DATABASE、JS 邏輯）
├── css/
│   └── styles.css              # 獨立樣式表
├── js/
│   ├── questions_db.js         # 獨立題庫資料檔（定義全域常數 QUESTIONS_DATABASE）
│   ├── learning_db.js          # 獨立學習知識庫資料檔（定義全域常數 LEARNING_DATABASE）
│   └── app.js                  # 前端互動邏輯（雷達圖、模擬測驗、錯題本、本地端儲存）
├── images/                     # 試題附圖（公式、統計圖表、程式碼截圖）
├── extracted_text/             # 由官方歷屆試題與模擬題庫 PDF 提取出的純文字檔
│   ├── 114_1_AI_Tech.txt       # 114 年第 2 次 - 第一科：人工智慧技術應用與規劃
│   ├── 114_2_BigData.txt       # 114 年第 2 次 - 第二科：大數據處理分析與應用
│   ├── 114_3_ML.txt            # 114 年第 2 次 - 第三科：機器學習技術與應用
│   ├── 115_1_AI_Tech.txt       # 115 年第 1 次 - 第一科：人工智慧技術應用與規劃
│   ├── 115_1_BigData.txt       # 115 年第 1 次 - 第二科：大數據處理分析與應用
│   ├── 115_1_ML.txt            # 115 年第 1 次 - 第三科：機器學習技術與應用
│   └── L21_Mock_Questions.txt  # 《L21 人工智慧技術應用與規劃》500 題高分精選模擬題庫
└── 題庫更新與HTML重新製作流程.md  # 本流程說明文件
```

---

## 二、前端 `app.js` 對題庫資料結構的強制規範

在新增或修改題目時，必須遵守以下 4 項前端渲染限制，否則會造成畫面破版或錯題本分類錯誤：

1. **科目陣列與 `id` 前綴命名規則**：
   * `QUESTIONS_DATABASE` 包含四個陣列：`subject1`、`subject2`、`subject3`、`mock_questions`。
   * 錯題本（Mistake Notebook）在 `js/app.js` 中是透過 `q.id.startsWith('subject2_')`、`q.id.startsWith('subject3_')` 等判斷科目徽章，因此各科 `id` **必須**嚴格使用對應前綴：
     * 第一科：`subject1_1`, `subject1_2`, ...（例如 114-2 為 `1~50`，115-1 為 `51~100`，後續新考卷依序自 `101` 起編）
     * 第二科：`subject2_1`, `subject2_2`, ...
     * 第三科：`subject3_1`, `subject3_2`, ...
     * 模擬題庫：`mock_1` ~ `mock_500`
2. **題幹（`question`）必須為純文字，嚴禁內嵌 HTML 標籤**：
   * 前端使用 `qTextEl.innerText = q.question;` 渲染題幹。若在 `question` 欄位寫入 `<div><img src="..."></div>`，畫面上會直接顯示原始碼字串。
3. **試題附圖必須透過 `image` 欄位指定相對路徑**：
   * 若題目含有公式圖、表格或程式碼截圖，應於題目物件加上 `"image": "images/檔名.png"`，前端會自動在 `#active-question-image-container` 區塊顯示圖片。
4. **單一題目 JSON 標準格式**：
   ```json
   {
     "id": "subject3_1",
     "num": 1,
     "question": "某零售企業建立一個銷售預測模型，希望評估該模型在不同月份的新資料上，是否仍能維持穩定的預測表現。資料科學團隊計畫利用統計方法檢驗模型對未觀察資料的適應能力與泛化效果。下列哪一種方法最適合用於此目的？",
     "options": {
       "A": "F 檢定（F-test）",
       "B": "交叉驗證（Cross-Validation）",
       "C": "配對樣本t 檢定（Paired-sample t-test）",
       "D": "卡方檢定（Chi-square Test）"
     },
     "answer": "B",
     "explanation": "正確答案是 B. 交叉驗證（Cross-Validation）\n\n解析：\n🔹 B. 交叉驗證（Cross-Validation） : 交叉驗證能將資料多次切分為訓練集與驗證集，系統性評估模型對未見過新資料的適應能力與泛化表現。\n\n其他選項說明：\n🔹 A. F 檢定（F-test） : F 檢定主要用於檢定兩組母體變異數是否相等，無法直接評估模型在新資料上的泛化穩定度。\n🔹 C. 配對樣本t 檢定（Paired-sample t-test） : 僅用於比較兩組配對觀測值的平均數差異。\n🔹 D. 卡方檢定（Chi-square Test） : 適用於類別變數的獨立性或適合度檢定。\n\n【來源：114 年第二次中級能力鑑定歷屆試題】",
     "image": "images/選填_若有附圖才加此欄位.png"
   }
   ```

---

## 三、標準製作流程（五步驟）

### 步驟 1：從新試題 PDF 提取內嵌圖片與合成題組圖

當取得新的官方試題 PDF 時，部分考題（尤其是第二科、第三科第 38~50 題程式與圖表題）會包含內嵌圖片，甚至四個選項本身就是四張程式碼圖片。

可使用以下 Python 腳本提取 PDF 內嵌圖片，並將同一題的多張子圖（如題幹表格 + 程式碼選項 A~D）垂直拼接為單一圖片存入 `images/`：

```python
# extract_and_stack_images.py
import os, re, zlib
from PIL import Image

def extract_pdf_images(pdf_path, out_dir, prefix):
    """從 PDF 提取所有 FlateDecode / DCTDecode 內嵌影像"""
    os.makedirs(out_dir, exist_ok=True)
    with open(pdf_path, 'rb') as f:
        data = f.read()
    
    idx = 0
    for m in re.finditer(rb'<<(.*?)>>\s*stream\r?\n', data, re.DOTALL):
        hdr = m.group(1)
        if b'/Subtype /Image' not in hdr and b'/Subtype/Image' not in hdr:
            continue
        w_m = re.search(rb'/Width\s+(\d+)', hdr)
        h_m = re.search(rb'/Height\s+(\d+)', hdr)
        if not w_m or not h_m:
            continue
        w, h = int(w_m.group(1)), int(h_m.group(1))
        start = m.end()
        end = data.find(b'endstream', start)
        stream = data[start:end].strip(b'\r\n')
        
        idx += 1
        if b'/DCTDecode' in hdr:
            with open(os.path.join(out_dir, f"{prefix}_img{idx}.jpeg"), 'wb') as out:
                out.write(stream)
        elif b'/FlateDecode' in hdr:
            raw = zlib.decompress(stream)
            mode = 'RGB' if len(raw) == w * h * 3 else ('RGBA' if len(raw) == w * h * 4 else 'L')
            im = Image.frombytes(mode, (w, h), raw)
            im.save(os.path.join(out_dir, f"{prefix}_img{idx}.png"))

def stack_images_vertically(src_paths, dst_path, pad=12, bg=(255, 255, 255)):
    """將同一題的多張附圖（如資料表 + 選項程式碼圖）垂直拼接為單張清晰圖片"""
    imgs = [Image.open(p).convert('RGB') for p in src_paths]
    max_w = max(im.width for im in imgs)
    total_h = sum(im.height for im in imgs) + pad * (len(imgs) - 1) + 20
    canvas = Image.new('RGB', (max_w + 20, total_h), bg)
    y = 10
    for im in imgs:
        canvas.paste(im, (10, y))
        y += im.height + pad
    canvas.save(dst_path)
```

---

### 步驟 2：解析試題文字檔（含跨頁清理與題幹內括號防護）

從 PDF 轉出的文字檔（位於 `extracted_text/`）常有以下陷阱，解析腳本必須處理：
1. **跨頁標記與頁首頁尾干擾**：需先剔除 `=== PAGE X ===`、考卷標題、頁碼與「公告試題僅供參考」等行。
2. **題幹內含 `(A)`、`(B)` 字樣**：例如「程式碼中 `(A)` 與 `(B)` 的函數應填入何者？」，若使用一般非貪婪正規表達式會誤把題幹從中間切斷。**必須限定選項 `(A)` 前方為行首、全形問號 `？` 或冒號 `：`**。
3. **跨頁斷詞不可誤判為後續情境題組**：選項 D 尾端若因換頁產生空行（如 `即時語料更\n\n新`），需透過情境題關鍵字（如 `請根據`、`請依據`、`請回答` 等）判斷，避免將選項 D 尾字切落。

標準解析函數範例如下：

```python
# parse_exam_helper.py
import re

def parse_question_block(block):
    """安全切分題幹、選項 A~D 與後續題組前導情境文字"""
    m = re.search(
        r'^(.*?(?:^|\n|[？?：:]))\s*\(A\)\s*(.*?)\(B\)\s*(.*?)\(C\)\s*(.*?)\(D\)\s*(.*)$',
        block, re.DOTALL
    )
    if not m:
        return block.strip(), {'A': '', 'B': '', 'C': '', 'D': ''}, ''
    
    q_text, opt_a, opt_b, opt_c, opt_d_raw = [m.group(i).strip() for i in range(1, 6)]
    
    scenario_keywords = [
        '請根據', '請依據', '請參考', '請回答', '請依照',
        'VGG16 是由', '在郵遞區號', '使用鐵達尼號', '一間遊戲市場',
        '使用銷售資料集', '某全球共享乘車', '下圖為使用ResNet',
        'Iris 是 UCI', '使用CIFAR-10', '某人工智慧團隊正在開發一套自動光學'
    ]
    trailing_context = ''
    lines = opt_d_raw.splitlines()
    opt_d = opt_d_raw
    if len(lines) > 1:
        for idx in range(1, len(lines)):
            l_str = lines[idx].strip()
            if l_str == '二、程式題':
                opt_d = '\n'.join(lines[:idx]).strip()
                trailing_context = '\n'.join(lines[idx+1:]).strip()
                break
            if any(k in l_str for k in scenario_keywords):
                opt_d = '\n'.join(lines[:idx]).strip()
                trailing_context = '\n'.join(lines[idx:]).strip()
                break

    def clean_ws(s):
        lines = [line.strip() for line in s.splitlines() if line.strip()]
        res = ''
        for line in lines:
            if not res:
                res = line
            elif re.search(r'[a-zA-Z0-9_,\(\)]$', res) and re.match(r'^[a-zA-Z0-9_\(\)]', line):
                res += ' ' + line
            else:
                res += line
        return re.sub(r'[；;]\s*$', '', res).strip()

    return clean_ws(q_text), {
        'A': clean_ws(opt_a),
        'B': clean_ws(opt_b),
        'C': clean_ws(opt_c),
        'D': clean_ws(opt_d),
    }, clean_ws(trailing_context)
```

---

### 步驟 3：統一產生標準格式詳解（`format_explanation`）

為確保每一道題目的 `explanation` 與該題的 `answer` 及 `options[A~D]` 100% 同步，所有題目皆應透過以下函數生成 `explanation` 字串：

```python
def format_explanation(ans, opts, per_opt_desc, source_tag):
    """
    ans: 'A' | 'B' | 'C' | 'D'
    opts: {'A': '...', 'B': '...', 'C': '...', 'D': '...'}
    per_opt_desc: {'A': '選項A解析', 'B': '選項B解析', 'C': '選項C解析', 'D': '選項D解析'}
    source_tag: 例如 '115 年第一次中級能力鑑定歷屆試題'
    """
    lines = [
        f"正確答案是 {ans}. {opts[ans]}",
        "",
        "解析：",
        f"🔹 {ans}. {opts[ans]} : {per_opt_desc[ans]}",
        "",
        "其他選項說明："
    ]
    for k in ['A', 'B', 'C', 'D']:
        if k != ans:
            lines.append(f"🔹 {k}. {opts[k]} : {per_opt_desc[k]}")
    lines.append("")
    lines.append(f"【來源：{source_tag}】")
    return "\n".join(lines)
```

---

### 步驟 4：重新打包單一整合版 `index.html`

> **⚠️ 重要注意事項**：
> 請勿使用舊版 `scratch/bundle_html.py` 的硬編碼 HTML 模板覆寫 `index.html`，因為現有 `index.html` 已包含「全部題數按鈕 (`data-count="all"`)」、「試題附圖容器 (`#active-question-image-container`)」與 `canvas-confetti` 特效。
> **正確做法**：直接讀取現有 `index.html`，將更新後的 `js/questions_db.js`（以及若有更新的 `js/learning_db.js`）替換進 `index.html` 對應的 `<script>` 區段。

以下為安全更新 `index.html` 的標準腳本：

```python
# update_index_html.py
import json

def sync_databases_to_index_html(questions_db_js_path="js/questions_db.js", index_html_path="index.html"):
    with open(questions_db_js_path, "r", encoding="utf-8") as f:
        new_q_js = f.read().strip()

    with open(index_html_path, "r", encoding="utf-8") as f:
        html = f.read()

    idx_q = html.find("const QUESTIONS_DATABASE =")
    idx_l = html.find("const LEARNING_DATABASE =")
    assert idx_q != -1 and idx_l != -1, "找不到 QUESTIONS_DATABASE 或 LEARNING_DATABASE 標記！"

    banner = (
        "/* ==========================================================================\n"
        "   LEARNING DATABASE (INLINED)\n"
        "   ========================================================================== */\n"
        "/**\n"
        " * iPAS AI 應用規劃師（中級）能力鑑定——系統化學習知識庫\n"
        " * 100% 繁體中文，嚴格對應『L21 人工智慧技術應用與規劃_電子版.pdf』九大單元結構\n"
        " * 融合 114 年第二次真題考點與 2025-2026 前沿 AI 代理、GraphRAG、MLOps 實務要點\n"
        " */\n"
    )

    new_html = html[:idx_q] + new_q_js + "\n\n" + banner + html[idx_l:]
    with open(index_html_path, "w", encoding="utf-8") as f:
        f.write(new_html)
    print(f"成功更新 {index_html_path}（總長度：{len(new_html)} 字元）")

if __name__ == "__main__":
    sync_databases_to_index_html()
```

---

### 步驟 5：執行全題庫自動化零錯誤稽核

每次修改 `js/questions_db.js` 與 `index.html` 後，**必須**執行以下稽核腳本，確認輸出 `Total audit errors: 0` 後才可提交：

```python
# audit_questions_db.py
import os, re, json

def audit_database(js_path="js/questions_db.js"):
    with open(js_path, "r", encoding="utf-8") as f:
        raw_js = f.read()
    m = re.search(r"const\s+QUESTIONS_DATABASE\s*=\s*(\{.*\})\s*;?\s*$", raw_js, re.DOTALL)
    db = json.loads(m.group(1))

    errors = []
    for cat in ['subject1', 'subject2', 'subject3', 'mock_questions']:
        for q in db.get(cat, []):
            qid = q.get('id', 'UNKNOWN')
            # 1. 檢查題幹是否空白或殘留 HTML 標籤
            if not q.get('question', '').strip():
                errors.append(f"{qid}: 題幹空白")
            if '<img' in q.get('question', '') or '<div' in q.get('question', ''):
                errors.append(f"{qid}: 題幹殘留未渲染之 HTML 標籤")
            
            # 2. 檢查答案與選項 A~D
            ans = q.get('answer', '')
            if ans not in ('A', 'B', 'C', 'D'):
                errors.append(f"{qid}: 無效的答案 '{ans}'")
            opts = q.get('options', {})
            for k in ('A', 'B', 'C', 'D'):
                if not opts.get(k, '').strip():
                    errors.append(f"{qid}: 選項 {k} 空白")
            
            # 3. 檢查解析首行與各選項文字是否 100% 匹配
            expl = q.get('explanation', '')
            first_line = expl.splitlines()[0] if expl else ''
            expected_first = f"正確答案是 {ans}. {opts.get(ans, '')}"
            if first_line != expected_first:
                errors.append(f"{qid}: 解析首行不符 '{first_line}' != '{expected_first}'")
            
            # 注意使用 \s+:\s+ 避免切割到選項內的冒號（如 1:1 或 Content-Type:）
            bullets = re.findall(r'🔹\s*([A-D])\.\s*(.*?)\s+:\s+(.*)', expl)
            if len(bullets) != 4:
                errors.append(f"{qid}: 解析選項說明數量錯誤 ({len(bullets)} != 4)")
            else:
                for b_let, b_opt, b_desc in bullets:
                    if b_opt != opts[b_let]:
                        errors.append(f"{qid}: 解析選項 {b_let} 文字與題目選項不符")
                    if len(b_desc.strip()) < 5 or '未知題目' in b_desc or '選項非正解' in b_desc:
                        errors.append(f"{qid}: 解析選項 {b_let} 內容無效或過短")
            
            # 4. 檢查圖片檔案是否存在
            if 'image' in q:
                img_p = q['image']
                if 'missing_image' in img_p or not os.path.exists(img_p):
                    errors.append(f"{qid}: 圖片檔案遺失 '{img_p}'")

    print(f"題數統計: 第一科={len(db['subject1'])}, 第二科={len(db['subject2'])}, 第三科={len(db['subject3'])}, 模擬題={len(db['mock_questions'])}")
    print(f"Total audit errors: {len(errors)}")
    for e in errors:
        print("  [ERROR]", e)

if __name__ == "__main__":
    audit_database()
```

---

### 步驟 6：上傳更新至 GitHub

確認稽核零錯誤後，於專案目錄執行以下 Git 指令完成同步：

```powershell
git add index.html js/questions_db.js images/ 題庫更新與HTML重新製作流程.md
git commit -m "feat/fix: 更新AI應用規劃師(中級)題庫與單一整合版index.html"
git push origin main
```
