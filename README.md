# GridProof — Review OCR table cells against the source image, offline / 格证：逐格核对 OCR 表格

**Check the table, not just the OCR confidence score.** Review compatible OCR JSON against the actual source image, resolve ambiguous text boxes, confirm cells manually, and export reviewed JSON or an optional counts-only progress summary. Runs as one local HTML file; no upload. It does not perform OCR or infer missing values.

**Try a fictional source image:** [View the synthetic table](./example/actual-ocr-source.png) and [download the reviewer](./index.html) using Download raw file. The example folder includes an adapted actual Tesseract JSON and the expected table for comparison. The source-image check remains manual; high-confidence OCR may still be wrong.

| Need | GridProof output |
| --- | --- |
| Review a source table | Flagged tokens, manual assignments and cell confirmation |
| Preserve full review detail | Reviewed JSON with original input, notes and changes (sensitive) |
| Share progress with less detail | Separate aggregate counts only; counts may still be sensitive |


**Privacy:** Only use fictional or authorized de-identified material. The full review export includes complete original OCR JSON, literal text, decisions, notes, edits and selected image metadata/hash (not image bytes or selected filename). Save only in an authorized location and review/redact before sharing. Do not attach private exports to public Issues. The app makes no network requests or uploads; browser history/downloads may persist.

**Quick start:** Open the [index.html file page](./index.html), choose **Download raw file**, and open the saved HTML in a desktop browser. The built-in fictional sample demonstrates grid geometry only. For a source comparison, download the files in [example](./example), use the synthetic raster and the provided adapted OCR JSON, copy the config values into their corresponding inputs, choose local image comparison and analyze. Check every cell against the image; resolve every flagged token, then explicitly confirm the result and export. The expected table is reference truth for the fictional image, not an automatic input. The OCR example is an actual local Tesseract result adapted to the supported JSON shape, not Umi-OCR output. Up to 250 boxes/300 cells and static PNG/JPEG up to 8 MiB with matching dimensions.

**Optional progress summary:** After analysis, click **Save progress counts JSON** to download `gridproof-progress.json`, even during partial review. Apply any unapplied token-decision changes first. The separate fixed `gridproof-progress-v1` schema contains only aggregate token counts (total, originally flagged, pending, automatically placed, manually assigned, excluded) and total/confirmed cell counts. Confirmed cells use the existing per-cell confirmation checks. The flagged count can overlap any decision category; pending + auto + assigned + excluded = total. No raw or edited text, notes, token/cell identifiers, coordinates, file names, image metadata or hashes, timestamps, or source input are included. No changes to the final full-review export or its gates. Counts alone can still be sensitive: inspect before sharing. This is neither anonymization nor a proof of OCR accuracy, source identity, or final review completion.

**中文：** 只做 OCR 表格逐格核对，不运行 OCR，不推断缺失文字。仅接受支持的 JSON 结构，需人工定义边界、检查原图和文字框，逐格确认。高置信度也可能出错。请勿使用个人或客户秘密，完整复核导出含完整原始输入及审查记录，保存和分享前脱敏。可另选“保存进度统计 JSON”，仅含总计数、初始标记数、各处理状态和确认格数；无原文或文件元数据，但计数仍可能敏感，分享前务必检查。进度统计不是匿名化，也不是准确率或最终复核证明。

**Evidence:** Prior test results for the underlying implementation: 82 author checks (43 core, 8 image, 31 simulated UI), 101 independent checks (39 UI, 39 core, 23 input-gate). The initial public version added visible privacy notices without altering embedded JS. The separate counts-only progress export has synthetic Node/DOM tests; the full-review export gates remain unchanged. Tests used Node/DOM substitute, not actual browser image loading, real users or an OCR accuracy benchmark. No Umi-OCR endorsement.
