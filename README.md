# WordMerge

Bring a folder of Word documents into one searchable text file. Each report starts with its original filename. Pictures appear as numbered markers in the text, so you know when to check a diagram or a screenshot in the source document.

[Open WordMerge](https://dxnner.github.io/WordMerge/) · [Get the offline ZIP](https://github.com/Dxnner/WordMerge/releases/latest)

WordMerge has a Simplified Chinese interface. The guide below includes the button labels you will see. The same single HTML file runs online and offline. No installation, server, Microsoft Word, or account is required to use a downloaded copy.

## A lab report workflow

Say you want to compare what students wrote about measurement error. Add the reports, check the file count and order, and export the TXT. Open the text in an editor and search for `误差分析` with **Ctrl+F**. The filename above each report points you back to the original. Return to Word for figures, equations, and page layout.

The following two example reports are fictional.

```text
第02组.docx
实验三　分压电路
误差分析：可能是人为误差。


第08组.docx
实验三　分压电路
误差分析：电压表接入后与下臂电阻并联，测得的电压会偏低。
```

A paragraph with two pictures may appear as `电路接线【图片1】和示波器波形【图片2】`. Markers count occurrences, including repeated uses of the same picture. The app leaves grading and interpretation to the reader.

## Start in a minute

1. **Open the tool.** Use a current desktop Chrome or Edge. For offline use, download the attached WordMerge ZIP from Releases, extract it, and open the HTML file. From a source checkout, open `index.html` directly.
2. **Try the built-in example.** Click **载入示例**. Two sample documents show how text, pictures, and a small table are combined. Adding real files replaces the example.
3. **Add documents.** Click **添加文件** to select individual documents, drag in files, or use **添加文件夹** to include subfolders. The folder dialog may show only folders. Confirm the desired folder even if the files inside are hidden.
4. **Set the order.** Filename sorting puts 2 before 10. Switch to **添加顺序** for import order, or use the arrows or drag rows. Click a filename to jump to its text. Duplicate names are retained. Check for repeated submissions before exporting.
5. **Check the result.** Use **全文连续** for continuous picture numbering or **每份从 1 开始** to restart at 1 in each report. The statistics reflect the current export. Check the number of successful files against the expected total.
6. **Save the result.** Click **导出 TXT** or **复制全文**. A browser without a save picker uses its downloads folder. The TXT contains all preview pages, with UTF-8 BOM and Windows line endings. The clipboard may require permission.

## Input and output

| Input | What to expect |
| --- | --- |
| DOCX | Body text, common lists, basic tables, picture markers and common footnotes |
| Word 97–2003 DOC | Body text, basic tables, common numbering and picture markers. Some legacy drawings and embedded objects can count as pictures |
| RTF | Basic compatibility |
| DOX | Recognized by content only if it is a supported file with a renamed extension |

Each file starts with its name including extension. Two blank lines separate files. Table cells generally use tabs. Word temporary files starting with `~$` are skipped. The tool does not convert images to text, read handwritten answers, detect plagiarism, or assign grades. Headers, footers, and comments are omitted. Floating images use anchor order. Complex tables, numbering, tracked changes and formulas may differ from Word.

## When a file will not open

- **错误记录** saves a list of skipped or unfinished items and their reasons. Other documents continue processing. The exported TXT contains only successful items.
- **重试未完成** retries unfinished items. For an encrypted or unusual document, open it locally in Word or WPS, save an unencrypted DOCX copy, remove the failed entry and add the copy.
- Large batches may need splitting. Limits include 192 MiB per legacy file, 48 MiB of uncompressed main DOCX XML, and an estimated 75 million UTF-16 code units per batch. Available memory can lower these limits.
- If drag and drop is blocked, try **添加文件**. To start over, click **清空**. Refreshing the page also clears the list.

## Privacy and sharing

The application reads user-selected files locally in the browser. Its code has no document upload endpoint, external scripts, analytics or cloud API. Visiting the hosted page still contacts the web host. For a fully offline session, download and inspect the ZIP first, disconnect, and open the extracted HTML.

The TXT can contain names, identifiers and report text. The error log may contain paths. Treat both as private. When reporting a bug, describe the version, browser and error message and use a fictional example. Keep student work, screenshots of rosters, logs and exports out of public issues and repositories.

## Source and checks

The complete application is in `index.html`, including CSS, JavaScript, and the two small built-in sample documents. There is no build step.

To check a copy locally, open the example and verify that it shows two documents and three picture markers. Reverse the order and check the numbering. Try per-document numbering, then export and compare the text with the preview. The example TXT included in the release corresponds to the default order and continuous numbering.

Version 1.0.2 improves support for DOC files saved by WPS with an unpadded final data block and restores common legacy heading and list numbers.
