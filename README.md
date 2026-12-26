# XL-Link

A standalone, browser-based tool for visualizing protein cross-linking mass spectrometry (XL-MS) identification results.

**[Launch XL-Link in your browser](https://abnadas83ssk.github.io/XL-Link/XL-Link.html)**

## Language / 言語

Use the **日本語 / English** button to switch the interface, including mapping messages and plot labels. The initial language follows your browser; only the language preference is stored locally. Imported names, analytical values and CSV/TSV column names do not change.

画面右上の **日本語 / English** ボタンで切り替えられます。初回はブラウザの言語設定に従い、言語設定のみを端末に保存します。入力データ、解析値、CSV/TSVの列名は変わりません。

## Getting started

1. Download [XL-Link.html](XL-Link.html) (use **Download raw file** on GitHub) and open it in a modern web browser.
2. Import one or more protein FASTA files, paste multi-FASTA text, or enter proteins manually.
3. Import XlinkX Crosslinks result tables (tab-delimited TXT/TSV or CSV), choose the cross-linker, and assign independent experiments to distinct groups.
4. Filter identifications by confidence, q-value, XlinkX score, CSM count, localization score and independent experiment support as available.
5. Explore circular, linear, matrix and experiment-comparison views. Reorder proteins by dragging or using the arrow buttons.
6. Optionally import compatible InterProScan/Pfam JSON results. Domain annotations can be reviewed, adjusted manually, and displayed on demand.
7. Export diagrams as SVG/PNG, mapping and evidence tables, or a project JSON to continue later.

## Data handling and scope

- Starts with an empty project. No example experiments, protein sequences or domain datasets are bundled.
- Analysis and file parsing run locally in the browser without a backend or external sequence/domain search. Project files are saved only on request; they contain input data, so share them with care.
- Mapping uses input FASTA sequences and peptide evidence rather than requiring matching accession names. Ambiguous and unresolved mappings should be reviewed using the mapping report.
- XL-Link visualizes reported cross-link identifications; it does not identify peptides from raw LC-MS/MS spectra, recalculate FDR, or establish physical binding interfaces independently.
- Cross-links represent experimental proximity constraints; interpret them alongside structural and biochemical evidence.

## Reference

Visualization inspiration: [Science Advances, doi:10.1126/sciadv.abe7999](https://doi.org/10.1126/sciadv.abe7999), Figure 1C.

Version: 1.8.0
