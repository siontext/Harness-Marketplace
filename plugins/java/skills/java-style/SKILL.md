---
name: java-style
description: Java 코드 스타일 가이드라인 — 네이밍, 포맷, import, 예외 처리, 객체 생성과 값 객체(VO), Javadoc·주석 규칙. Java 코드를 작성하거나 리뷰할 때 참조.
---

# Java Code Style Guide

## 네이밍 규칙

- 클래스/인터페이스: `PascalCase` (예: `OrderService`, `PaymentPort`)
- 메서드/변수: `camelCase` (예: `findById`, `totalPrice`)
- 상수: `UPPER_SNAKE_CASE` (예: `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT`)
- 패키지: 소문자만 (예: `com.example.order`)
- Boolean 변수/메서드: `is`, `has`, `can` 접두사 (예: `isActive`, `hasPermission`)

## Import

- 와일드카드(`*`) import 금지. 명시적으로 클래스 지정.
- 사용하지 않는 import 제거.
- import 순서: java → javax → org → com → 프로젝트 패키지. 그룹 사이 빈 줄.

## 메서드

- 한 메서드 30줄 이내 권장. 초과 시 분리 검토.
- 파라미터 3개 이내 권장. 넘으면 늘 함께 다니는 값(Data Clumps)이 있는지 보고, 있으면 객체로 묶는다. 없으면 그대로 둔다. 숫자를 맞추려고 관계없는 값을 묶지 않는다.
- 메서드명은 동사로 시작 (예: `create`, `find`, `update`, `delete`).
- 하나의 메서드는 하나의 책임만 수행.

## 예외 처리

- checked exception 최소화. 비즈니스 예외는 `RuntimeException` 상속.
- 의미 있는 커스텀 예외 사용 (예: `OrderNotFoundException`).
- `catch (Exception e)` 남용 금지. 구체적인 예외 타입 지정.
- 예외 메시지에 맥락 포함 (예: `"Order not found: id=" + orderId`).

## 기타

- 매직 넘버 금지. 상수로 추출.
- `Optional` 반환은 허용, 파라미터로 전달은 금지.
- `var` 사용은 타입이 명확한 경우에만 (예: `var list = new ArrayList<String>()`).

## 객체지향 — Java에서 지키는 법

`core:oop-principles`의 원칙을 Java/Kotlin 문법으로 지키는 방법이다.

### DIP

- `new`로 직접 생성하지 말고 생성자 주입 사용.
- Service가 구체적인 Adapter 구현체가 아닌 Port(인터페이스)에 의존.

### LSP

- `UnsupportedOperationException`을 던지는 메서드가 있으면 LSP 위반 의심.

### 캡슐화

- 모든 필드는 `private`. getter/setter는 필요한 것만 노출.
- 불변 객체 선호: `final` 필드 + 생성자 초기화.
- 컬렉션 반환 시 `Collections.unmodifiableList()` 또는 복사본 반환.

### 다형성

- `instanceof` 체크가 반복되면 다형성으로 대체.

### 객체 생성 — 정적 팩토리 메서드

- 객체는 자기 자신을 생성할 책임을 가진다. 생성자를 `private`으로 닫고 정적 팩토리 메서드로 생성한다.
- 팩토리 메서드는 **생성 의도를 이름으로 표현**한다 (예: `create()`, `restore()`, `of()`).
- 유효성 검증을 팩토리 메서드 안에서 수행하여, 객체가 존재하는 순간 유효함을 보장한다. 값 객체는 검증을 `init`·생성자에 적는다 (아래 "값 객체 (VO)").
- DB 복원용 `restore()` 팩토리 메서드를 반드시 함께 정의한다 (Infrastructure → Domain 변환에 필요).
- Command, Result 같은 DTO도 동일하게 `private constructor` + `companion object of()` 패턴을 적용한다.

### 값 객체 (VO)

만드는 기준, 검사 자리, 다니는 범위, 이름은 `core:oop-principles`의 "값 객체"를 따른다. Java/Kotlin에서는 이렇게 쓴다.

```kotlin
// domain/user/vo/UsernameVO.kt — 타입만 나누는 값 객체 (값 자체의 규칙이 없다. 입력 모양은 요청 DTO가 검사한다)
data class UsernameVO private constructor(val value: String) {
    companion object {
        fun from(value: String): UsernameVO = UsernameVO(value)
    }
}

// domain/post/vo/PostTitleVO.kt — 자기 규칙을 갖는 값 객체
data class PostTitleVO private constructor(val value: String) {
    init {
        if (value.isBlank()) throw PostTitleBlankException()
        if (value.length > MAX_LENGTH) throw PostTitleTooLongException(value.length)
    }

    companion object {
        private const val MAX_LENGTH = 100

        fun from(value: String): PostTitleVO = PostTitleVO(value)
    }
}

// application — Service가 Command의 String을 값 객체로 바꿔 Port에 넘긴다
val user = userPort.getByUsername(UsernameVO.from(command.username))
```

- 생성자를 닫고 `from(value)`로 만든다. 원시 값으로부터 만드는 것이라 이름이 `from`이다.
- 규칙은 `init { }` 안에 `if (…) throw …`로 차례로 적는다. `from()` 안에 적으면 `data class`의 `copy()`가 검사를 건너뛴다.
- Java는 `final` 클래스에 `private` 생성자와 정적 `from()`을 두고 검사는 생성자에 적는다. `record`를 쓰면 생성자를 닫을 수 없으므로 검사를 compact constructor에 적는다.
- 칸이 여럿인 값 묶음(`Money`)도 값 객체다. 이름에 `VO`를 붙이지 않고 도메인 패키지에 둔다.
- `VO`의 패키지는 `domain/<도메인>/vo/`다.
- 바깥으로 나가는 자리(로그, JPA Entity, 외부 API 요청)에는 `value`를 꺼내 넘긴다. 민감한 값을 감싼 값 객체는 `toString()`을 덮어써 값을 가린다.
- DTO가 담는 값과 값 객체로 바꾸는 자리는 `layered-architecture`의 "핵심 규칙 요약" 6번을 따른다.

## 주석 및 Javadoc

### Javadoc 필수 대상

- **Port 인터페이스** (Inbound/Outbound): 모든 메서드에 @param, @return, @throws 명시.
- **UseCase 인터페이스**: 모든 메서드에 @param, @return, @throws 명시.
- **Domain 클래스**: 클래스 레벨 설명 필수. 팩토리 메서드에는 비즈니스 규칙과 제약 조건 명시.
- **VO (Value Object)**: 클래스 레벨 설명 필수. 생성 제약이 있으면 팩토리 메서드에도 명시.
- **Command / Result DTO**: 클래스 레벨 설명 + @param으로 모든 필드 설명.
- **Entity (JPA)**: 클래스 레벨 설명 필수. toDomain/fromDomain 메서드에 @param, @return 명시.
- **Adapter/Repository 구현체**: 클래스 레벨에 어떤 Port를 구현하는지 간단히 명시.
- **Controller 메서드**: 요청/응답 명세. @param, @return 명시.

```java
/**
 * 주문을 저장하고 ID가 할당된 주문을 반환한다.
 *
 * @param order ID가 없는 신규 주문
 * @return ID가 할당된 저장된 주문
 * @throws IllegalArgumentException order가 null이거나 유효하지 않은 경우
 */
Order save(Order order);
```

### Javadoc 작성 스타일

- **첫 문장에 책임을 적는다.** 처음 보는 사람이 첫 줄만 읽고 "이게 뭘 하는 애인지" 알 수 있어야 한다.
  - 형식: `~을 ~로부터 ~하는 포트/VO` 처럼 대상·동작이 첫 문장에 드러나게.
- **HTML 포맷 태그 금지.** `<p>`, `<b>`, `<ul>`, `<li>` 등으로 꾸미지 않는다. 평문으로 쓰고 문단은 빈 줄로 나눈다.
- **`{@code}`, `{@link}` 남발 금지.** 꼭 필요한 식별자 강조가 아니면 그냥 평문으로 쓴다. 주렁주렁 달지 않는다.
- **한 문장은 짧게.** 여러 줄에 걸쳐 이어지는 run-on 한 문장 금지. 한 줄에 한 개념.
- **구현 세부는 본문에서 덜어낸다.** 매퍼 namespace, 내부 검증기 클래스명 등은 책임 설명에 불필요하면 생략한다.
- **메서드가 여러 개면 첫 문장으로 역할 차이가 구분되게.** (예: 첫 호출 vs 실패 후 재호출)

```java
// 좋음 — 첫 문장에 책임, 평문, 짧음
/**
 * 사용자 질문을 Agent A 에 보내 실행할 SELECT SQL 을 받아오는 포트.
 *
 * Application 계층이 외부 의존에 직접 닿지 않도록 격리한다.
 */

// 나쁨 — HTML 태그 주렁주렁, run-on, 책임이 안 보임
/**
 * Text-to-SQL Agent A 호출 포트.
 * <p>구현체는 Infrastructure 의 Adapter 이며 멀티턴 컨텍스트는 send 흐름은 최근 N건을,
 * retry 흐름은 직전 이력을 시간 오름차순으로 전달하고 {@code cn} 만 추출해...</p>
 */
```

### Javadoc 불필요 대상

- 구현 클래스의 Override 메서드 (인터페이스에 이미 있음)
- getter/setter, 자명한 메서드
- Request DTO — @Schema(Swagger)로 대체

### 구현 주석 규칙

- 코드가 "뭘 하는지"는 주석 불필요 — 코드 자체가 설명해야 함.
- **"왜 이렇게 하는지"**만 주석으로 남긴다 (비즈니스 규칙, 우회 사유, 제약 조건).
- 번호 주석(`① ②`, `1. 2.`)은 달지 않는다.
- "뭘 하는지"를 쓰지 않는다는 규칙의 예외: 순서를 보여 주는 메서드에는 단계마다 주석 한 줄을 둔다 (`core:general-style`의 "주석").

```java
// 좋음 — "왜"를 설명
// PG사 정산 주기가 월 1회라 취소는 30일 이내만 가능
if (order.getCreatedAt().isBefore(now().minusDays(30))) {
    throw new CancellationExpiredException();
}

// 나쁨 — 코드를 반복 (순서를 보여 주는 메서드의 단계 주석이 아닌 곳)
// 30일 이전인지 확인한다
if (order.getCreatedAt().isBefore(now().minusDays(30))) {
```
