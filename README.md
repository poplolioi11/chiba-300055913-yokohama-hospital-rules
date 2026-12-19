# 《横浜病院規則》（1872，千葉大學附屬圖書館亥鼻分館，國書 300055913） / Yokohama byōin kisoku — Rules of Yokohama Hospital, Japan

《横浜病院規則》由橫濱病院於明治五年十月（1872）刊行。這張院規列出三等病室的住院人數與收費，說明預繳、延期、貧民救助、門診和探病時段，並列醫師與會計人員。研究者可據此比較明治初期病房分等、醫療負擔和地方捐助的關係。

單張全幅分四區，含逐欄本、連讀本、旁訓表、人員索引與原圖連結。提供 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。未經人工全文校訂。

Yokohama byōin kisoku is a single sheet of rules issued by Yokohama Hospital in the tenth month of Meiji 5 (1872). It sets out three classes of accommodation, charges and advance payments, relief for poor patients, outpatient arrangements and visiting hours. A roster lists physicians and accounting staff. The sheet documents how an early Meiji hospital linked ward allocation and fees to local charitable support.

All four sections are included in TXT, JSON, TSV, TEI XML and PDF, with a reading edition, a separate index of phonetic glosses and links to the scan. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25418697) · [系列 DOI](https://doi.org/10.5281/zenodo.25418625) · [國書資料庫](https://kokusho.nijl.ac.jp/biblio/300055913) · [原圖](https://kokusho.nijl.ac.jp/api/iiif/300055913/v4/CBUL/CBUL-50079/CBUL-50079-00001.tif/full/7216,/0/default.jpg) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055913/manifest) · [千葉大學著錄](https://iiif.ll.chiba-u.jp/mmd/manifest/150/2520.json)

## 閱讀與引用 · Reading the sheet

[閱讀 PDF](reading.pdf)　[連讀文字](reading.txt)　[逐欄本](columns.txt)　[振假名](glosses.tsv)　[人員與住址索引](people.tsv)

原件為橫幅，直行自右向左。T1-05 至 T1-07 上列等級，下記每日費額及病室人數。連讀本合併 T1-02 至 03、T1-08 至 09、T3-02 至 03 及 T3-05 至 06。T4 依職銜分組，姓名各列一欄。委任醫師、會計相關人名及病院掛分列。閱讀版欄碼指每段起欄。

〖 〗表示暫讀，□ 表示殘缺或未辨，〔 〕為小字，空格約示低格與分項。保留原件的歷史用語，未加現代標點。 紙痕和外框不入正文。對照 [初錄版](https://github.com/poplolioi11/chiba-300055913-yokohama-hospital-rules/tree/v0.1.0) 及 [校訂紀錄](changes.json)。

Read the vertical columns from right to left. The reading text joins continuations. Each PDF label identifies the first column in a passage. The last section groups names by role, with small address text in 〔 〕. Tentative readings appear in 〖 〗 and an unresolved gap of unknown size is marked □. See glosses.tsv for tentative kana as well as readings.

- [book.json](book.json) · [columns.tsv](columns.tsv) · [book.tei.xml](book.tei.xml) — 46 transcription units in source order. The XML preserves line text and marks uncertainty. See the JSON for glosses.
- [glosses.tsv](glosses.tsv) — 旁訓 60 組。For each column, start is inclusive and end exclusive. Count Unicode code points after removing 〖 and 〗, retaining spaces and □. Each gloss is a proposed reading and attachment.
- [uncertainty.tsv](uncertainty.tsv) — 正文 11 組標記。Offsets here include the brackets. See [annotations.tsv](annotations.tsv) for additional qualifications and [frames.tsv](frames.tsv) for the image fingerprint.
- [changes.json](changes.json) — 正文位置從零計，略去暫讀括號。編號含 -ruby 的條目對照整欄旁訓。The log includes retained readings. Offsets exclude uncertainty brackets. A ruby entry records a column of glosses in sequence.

## 查字與人名 · Names and readings

T1-02 的「㒳」與 T1-05 貨幣單位「両」分錄。T3-05 的「明友」首字存疑，另讀「朋」。T4-03「會計」下一字未能辨定，影響所列十五人的職務判讀。人員索引收錄全張 22 個姓名位置、其中 5 處附地址，未作人物身分考證。正文及旁訓的 〖 〗 都是暫讀。

One character after 會計 at T4-03 remains unread. The function of the following fifteen names is therefore uncertain. The index covers 22 name entries, five with addresses, without identifying individuals beyond the source.

## Methods

<p>兩份讀稿分開完成並留存後，依全幅與局部放大影像逐欄核對正文、旁訓與表列關係及人名。原欄本保留字形與分欄。閱讀本接合續欄，旁訓另表，不插入正文。</p><p>Two isolated AI readings were preserved before comparison. Each column, including its glosses and layout, was checked against the full image and enlarged details. The reading text joins continuations. Kana readings are indexed separately.</p>

## Notes

<p>「横浜病院規則」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 國書資料庫列 62849～23，千葉大學古醫書目錄列 00022110。原書的「內局」「外局」保留原稱。費用照錄原幣制。</p><p>Source DOI 10.20730/300055913. The NIJL catalogue lists 62849–23 and Chiba lists 00022110. The transcription retains the original monetary units. No library image is distributed.</p>

AI 判讀可能有誤。未經人工全文雙校、專家審定或準確率量測。館方圖像、專用程式與私有工作紀錄未附。AI readings may share errors. No accuracy estimate, expert review or full image-to-text rerun is supplied.

## 引用與訂正 · Citation and corrections

Chu, Chen-Yu (曲宸宇). (2026). *《横浜病院規則》（1872，千葉大學附屬圖書館亥鼻分館，國書 300055913） / Yokohama byōin kisoku — Rules of Yokohama Hospital, Japan*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25418697

Please cite the version DOI and column ID with any correction. [GitHub Issues](https://github.com/poplolioi11/chiba-300055913-yokohama-hospital-rules/issues) · [授權與範圍](LICENSE.md)
