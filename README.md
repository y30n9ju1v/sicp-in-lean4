# 컴퓨터 프로그램의 구조와 해석 (Lean 4 판)

Harold Abelson, Gerald Jay Sussman, Julie Sussman의 *Structure and Interpretation of Computer Programs* (SICP, 2nd ed.)를 **Lean 4** 기반의 한국어 AsciiDoc 도서로 번역·번안한 저장소입니다.

## 빌드 방법

```bash
# HTML 빌드 및 문법 검증
asciidoctor --failure-level=WARN -o /tmp/sicp-lean4.html index.adoc
```

PDF는 상위 [open-publishing-workspace](https://github.com/y30n9ju1v/open-publishing-workspace)의 통합 `asciidoc-typst` 파이프라인에서 생성합니다.

## 라이선스

원서와 동일하게 **CC BY-SA 4.0** 라이선스를 따릅니다.
