# 『컴퓨터 프로그램의 구조와 해석 (Lean 4 판)』 한국어 번역·번안 가이드

이 문서는 Harold Abelson, Gerald Jay Sussman, Julie Sussman의 *Structure and Interpretation of Computer Programs* (2nd ed., CC BY-SA 4.0)를 **Lean 4** 기반의 자연스러운 한국어 AsciiDoc(`.adoc`) 도서로 번역·번안하기 위한 지침입니다.

---

## 1. 문체와 어조

- **기본 문체**: 명확하고 우아한 기술서 **하십시오체(`~합니다`, `~습니다`, `~살펴보겠습니다`)**를 사용합니다.
- **Scheme → Lean 4 번안 원칙**:
  - 원서의 모든 Scheme 예제를 관용적이고 문법적으로 정확한 **Lean 4** 코드(`[source,lean]` 또는 `[source,text]`/`[source,lean4]` 대신 Rouge 호환을 위해 `[source,lean]` 사용)로 전면 개작합니다.
  - Scheme 특유의 문법 설명(전위 표기법, `define`, `cond`, `lambda`, `cons`/`car`/`cdr`, `quote`, `set!`, `delay`/`force` 등)은 Lean 4의 대응 개념에 맞게 **본문 설명까지 함께 수정**합니다.
  - 단순히 문법만 치환하지 않고, Lean 4의 강점(정적 타입 시스템, 대수적 데이터 타입 `inductive`/`structure`, 패턴 매칭, 타입 클래스 `class`/`instance`, 모나드 `StateM`/`IO`/`Except`, 지연 평가 `Thunk`, 그리고 필요 시 `theorem`을 통한 성질 명세)을 자연스럽게 녹여 냅니다.
  - 원서의 모든 핵심 아이디어(치환 모델, 재귀적/반복적 프로세스, 고차 함수, 데이터 추상화 장벽, 폐쇄 성질, 기호 처리, 데이터 주도 프로그래밍, 메시지 패싱, 상태와 환경 모델, 가변 데이터, 동시성, 스트림, 메타순환 평가기, 지연/비결정적/논리 프로그래밍 평가기, 레지스터 머신과 컴파일러)는 충실하게 보존합니다.

---

## 2. Scheme → Lean 4 대응표

| Scheme 개념 | Lean 4 대응 | 비고 |
| --- | --- | --- |
| 인터프리터 REPL 평가 | `#eval ...` / `#check ...` | 실행 결과는 주석 `-- 486` 등으로 표기 |
| `(define x 5)` | `def x : Nat := 5` (또는 `Float`) | 타입 표기를 명확히 제시 |
| `(define (f x) ...)` | `def f (x : Float) : Float := ...` | 재귀 함수는 구조적 재귀 또는 `partial def` |
| `(lambda (x) ...)` | `fun x => ...` | |
| `(if p a b)` / `(cond ...)` | `if p then a else b` / `match ... with` | |
| `(let ((x e)) body)` | `let x := e; body` (또는 줄바꿈 `let`) | |
| `(cons a b)`, `car`, `cdr` | `(a, b)` (`Prod`), `.1`/`.2`, 또는 `structure Pair` | 2.1절 추상 쌍, 2.2절 `List` / `inductive Tree` |
| `(list 1 2 3)`, `'()` | `[1, 2, 3]`, `[]`, `x :: xs` | |
| 기호(Symbol) `'a`, `quote` | `String` 또는 `inductive Expr` / `inductive Sym` | 2.3절 기호 미분·허프만 트리는 `inductive` 활용 |
| 타입 태그·데이터 주도 디스패치 | `inductive` / `class` 타입 클래스 / `HashMap` 테이블 | 2.4~2.5절에서 두 접근(동적 테이블 vs 타입 클래스) 비교 |
| `(set! x v)` / 국소 상태 | `IO.Ref`, `StateM`, `ST` 모나드 | 3.1~3.3절에서 순수 함수형과 `StateM`/`IO.Ref` 상태 모델 대비 |
| 가변 쌍 `set-car!` / `set-cdr!` | `IO.Ref` 기반 가변 셀(`structure MCell`) | 3.3절 큐, 테이블, 디지털 회로 시뮬레이터, 제약 전파 |
| 동시성 `parallel-execute`, `make-serializer` | `IO.asTask`, `Task.get`, `IO.Mutex` | 3.4절 |
| 스트림 `cons-stream`, `delay`, `force` | `inductive LStream (α : Type)` + `Thunk` | 3.5절 무한 스트림 |
| 메타순환 평가기 (4장) | `inductive SExpr` + `StateM Env (Except String Val)` | 4.1~4.4절에서 대상 미니 언어(Mini-Scheme/Mini-ML)의 AST와 평가기 구현 |
| 레지스터 머신·컴파일러 (5장) | `inductive Inst`, `structure Machine`, `IO.Ref` 레지스터 | 5.1~5.5절 시뮬레이터, GC, 명시적 제어 평가기, 컴파일러 |

---

## 3. AsciiDoc 작성 규칙

1. **파일 수준**:
   - 각 장 도입부(`XX-0-intro.adoc`)는 장 제목(`== ...`) 바로 아래 포함되므로 별도의 `==` 헤더 없이 도입 문단과 인용구만 작성합니다.
   - 각 절 파일(`XX-Y-*.adoc`)은 `[[sec-X-Y]]` 앵커와 `=== 절 제목`으로 시작하며, 하위 소절은 `====`, 그 아래는 `=====`를 사용합니다.
   - 연습문제는 `[.exercise]` 또는 `==== 연습문제 X.Y` / `===== 연습문제 X.Y` 블록으로 일관되게 정리합니다.
2. **한국어 비제약 강조**: 조사 앞에서는 반드시 `**굵게**은`, `__기울임__을`, ```` ``코드`` ````를 사용합니다.
3. **수식**: 원본의 수식 GIF(`ch2-Z-G-*.gif` 등)는 절대 깨진 `image::`로 남기지 말고 모두 `latexmath:[...]` 또는 `[stem]` 블록으로 변환합니다. 인라인 수식 내부의 `]`는 반드시 `\]`로 이스케이프합니다.
4. **다이어그램**: 원본의 `.gif` 도표(박스-포인터 다이어그램, 트리, 환경 다이어그램, 데이터 경로 등)는 깔끔한 Unicode/ASCII `[literal]` 블록으로 재구성해 깨진 이미지 참조가 없도록 합니다.
5. **이스케이프**: 일반 텍스트의 `<<`, `>>`는 `pass:[<<]`로 처리하고, 블록 앞뒤 빈 줄을 유지합니다.
6. **소스 블록 언어**: Lean 4 코드는 `[source,lean]`으로 표기합니다.
