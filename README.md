# Mizar Evolution research

[Processor and language specification](https://github.com/aabaa/mizar-evo) · [Independent formalization](https://github.com/aabaa/mizar-evo-formal) · [Mathematical library](https://github.com/aabaa/mizar-evo-mml)

## Research

- [研究計画（日本語）](research-agenda.md)
- [一階述語論理とソフト型の組み合わせは、どの処理を速くするか](experiments/fol-soft-types/README.md) · B2 / C2 literature review and proposed experiments (Japanese)

## Presentations

| Date | Material | Slides | Text |
| --- | --- | --- | --- |
| November 2026 | [TPP 2026 · Mizar Evo: Design Principles](presentations/2026-11-tpp2026/) | [English PDF](presentations/2026-11-tpp2026/tpp2026.pdf) · [日本語 PDF](presentations/2026-11-tpp2026/tpp2026_ja.pdf) | [Script](presentations/2026-11-tpp2026/script.md) · [講演原稿](presentations/2026-11-tpp2026/script.ja.md) |
| September 2026 | [Białystok · working materials](presentations/2026-09-bialystok/) | [Deck](presentations/2026-09-bialystok/bialystok_detail.pdf) · [With notes](presentations/2026-09-bialystok/bialystok_detail_notes.pdf) | [Draft](presentations/2026-09-bialystok/draft.md) · [日本語草稿](presentations/2026-09-bialystok/draft.ja.md) |

Each directory contains the source files, bibliography, figures and build instructions. Keep the two directories together when rebuilding the decks. The TPP generator imports the Białystok generator.

## Provenance and reuse

The initial collection preserves the 56 files from [the processor archive at b992209f](https://github.com/aabaa/mizar-evo/tree/b992209fd91ae77c6043b42ac4b810bb0acae6aa/doc/publications/presentations). Earlier revisions remain in the [source history](https://github.com/aabaa/mizar-evo/commits/b992209fd91ae77c6043b42ac4b810bb0acae6aa/doc/publications). Paths such as `doc/spec/` and `doc/design/` in those materials refer to the processor repository. For current language behavior, consult the [language specification](https://github.com/aabaa/mizar-evo/blob/main/doc/spec/en/00.index.md).

The [repository license](LICENSE) applies to original work here. The [original contributor notice](presentations/LICENSE) accompanies the imported materials. Third-party excerpts, including MML text, retain their own terms and attribution.

## Adding research

- Put public manuscripts in `papers/<year>-<short-name>/` and talks in `presentations/<year>-<month>-<event>/`. Include the citation, publication status, DOI when available and reproduction instructions.
- Keep article-specific inputs alongside the work. Use `experiments/` for shared studies and `benchmarks/` for research datasets. Record revisions of the processor, libraries and tools, the commands run and any limits on the results.
- This repository is public. Keep unpublished submissions, confidential reviews and materials without redistribution permission outside it.

## 日本語

発表資料と研究成果を収録しています。各発表のリンクからスライド、原稿、再生成手順を参照できます。発表当時の設計や実装状況と現行版には差があります。[日本語版の言語仕様書](https://github.com/aabaa/mizar-evo/blob/main/doc/spec/ja/00.index.md)もご参照ください。
