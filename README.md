# GridProof | 格证 OCR 表格复核

A local single-page reviewer for OCR text boxes in a manually defined table. It does not run OCR. Import a compatible successful OCR JSON, define row/column edges, inspect the source image and boxes, resolve ambiguous assignments, verify each cell, and export reviewed JSON.

**Privacy:** Only use fictional or authorized de-identified material. The export includes complete original OCR JSON, literal text, decisions, notes, edits and selected image metadata/hash (not image bytes or selected filename). Save only in an authorized location and review/redact before sharing. Do not attach private exports to public Issues. The app makes no network requests or uploads; browser history/downloads may persist.

**Quick start:** Open the [index.html file page](./index.html), choose **Download raw file**, and open the saved HTML in a desktop browser. The built-in fictional sample demonstrates grid geometry only. For a source comparison, download the files in [example](./example), use the synthetic raster and the provided adapted OCR JSON, copy the config values into their corresponding inputs, choose local image comparison and analyze. Check every cell against the image; resolve every flagged token, then explicitly confirm the result and export. The expected table is reference truth for the fictional image, not an automatic input. The OCR example is an actual local Tesseract result adapted to the supported JSON shape, not Umi-OCR output. Up to 250 boxes/300 cells and static PNG/JPEG up to 8 MiB with matching dimensions.

**中文：** 只做 OCR 表格逐格核对，不运行 OCR，不推断缺失文字。仅接受支持的 JSON 结构，需人工定义边界、检查原图和文字框，逐格确认。高置信度也可能出错。请勿使用个人或客户秘密，导出含完整原始输入及审查记录，保存和分享前脱敏。

**Evidence:** Prior test results for the underlying implementation: 82 author checks (43 core, 8 image, 31 simulated UI), 101 independent checks (39 UI, 39 core, 23 input-gate). The public version adds only visible privacy notices; embedded JS is unchanged. Tests used Node/DOM substitute, not actual browser image loading, real users or an OCR accuracy benchmark. No Umi-OCR endorsement.
