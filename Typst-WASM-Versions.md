# Typst WASM 버전별 다운로드

배포 묶음: **0.2.0** · [GitHub Release](https://github.com/buYoung/intellij-typst/releases/tag/typst-wasm-v0.2.0)

이 목록은 게시된 manifest를 기준으로 생성한다. 엔진 버전과 배포 묶음 버전은 별개다.

| Typst 엔진 | 다운로드 | ZIP 크기(bytes) | SHA-256 |
| --- | --- | ---: | --- |
| 0.13.0 | [ZIP](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/typst-wasm-0.13.0.zip) | 25,251,257 | `810b550692264e17fe391e59d5bcb8ed0149d5ee2c5075748f014566e24b85a9` |
| 0.13.1 | [ZIP](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/typst-wasm-0.13.1.zip) | 25,254,281 | `775ca8925c00ee0d08378eb1608577d51afd4027a9bb6a7d46f81c4473c0cd4e` |
| 0.14.0 | [ZIP](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/typst-wasm-0.14.0.zip) | 28,921,388 | `24ffb299d14298f4995b93b21ebfcb2251d3f483cb5ead0ecf07b19d55b7c302` |
| 0.14.1 | [ZIP](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/typst-wasm-0.14.1.zip) | 28,963,829 | `7f3861646fbe62683ff999892c348c57f7187678a13a703039a50282e7344990` |
| 0.14.2 | [ZIP](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/typst-wasm-0.14.2.zip) | 28,961,135 | `2fd000b23fb83ce8142550e68badfbe01abad2624e76c0f3f3e175387b44c6ae` |
| 0.15.0 | [ZIP](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/typst-wasm-0.15.0.zip) | 31,021,780 | `a573c39e40cc81daf54f24ee29d192fa5d728eb50855d4ba40fa18349867501b` |
| 0.15.1 | [ZIP](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/typst-wasm-0.15.1.zip) | 31,023,463 | `c3659670915e67de2015a8851a3265958ee64bdfd7f37808831813b52da03d82` |

[manifest.json](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/manifest.json) · [SHA256SUMS](https://github.com/buYoung/intellij-typst/releases/download/typst-wasm-v0.2.0/SHA256SUMS)

타깃: `wasm32-unknown-unknown`, wasm-bindgen: `0.2.128`. 브라우저·raw WASM 인스턴스 생성, 버전 일치, 기존 문서의 PDF·SVG·진단 검증을 통과한 산출물이다. 각 ZIP에는 JVM용 typst_wasm_raw.wasm도 포함되며 두 WASM의 크기와 SHA-256은 manifest에서 확인한다. 기능·제약은 [사용법](Typst-WASM)을 따른다.
