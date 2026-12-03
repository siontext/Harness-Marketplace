---
name: python-style
description: Python 코드 스타일 가이드 — 클래스가 기본(모듈 함수는 프레임워크가 요구하는 곳만), 이름 규칙(생성 메서드 이름 포함), import, 메서드(이름 인자 전용), 타입 표시, 데이터 모델(pydantic·TypedDict·frozen dataclass·값 객체), 예외, 비동기, 로그, 한국어 Google 독스트링(도구 메서드는 LLM용 설명), 구현 주석. Python 코드를 작성하거나 리뷰할 때 참조.
---

# Python Code Style Guide

Python 3.11 기준이다. 포맷과 import 정리는 Ruff가 맡는다 (`python-project`의 설정).

## 클래스가 기본

**기능은 책임을 가진 클래스로 만든다. 모듈에 함수를 두는 것은 프레임워크가 함수를 요구하는 곳뿐이다.** Python은 절차지향(함수)과 객체지향(클래스)을 섞어 쓸 수 있어서, 기준이 없으면 같은 종류의 일을 어떤 곳은 함수로, 어떤 곳은 클래스로 짜게 된다. 이 하네스는 Java·Kotlin 하네스와 같이 클래스로 통일한다.

| 함수로 두는 곳 (예외) | 이유 |
|---|---|
| FastAPI 엔드포인트(`@router.get` 등), `main.py`의 `lifespan` | FastAPI가 함수를 받는다 |
| `tests/`의 테스트·픽스처, 가짜를 만드는 도우미(`fake_llm`, `fake_platform` 등) | pytest 방식이다 |

- 그 밖의 코드는 모두 클래스의 메서드다. 도우미도 그것을 쓰는 클래스의 비공개 메서드(`_` 접두사)로 둔다. `self`를 쓰지 않으면 `@staticmethod`로 둔다.
- 다른 것으로부터 만드는 일은 `from_<원본>` `@classmethod`로 둔다 (`Platform.from_settings()`, `OrderResult.from_order()`). 설정은 예외다. `Settings()`로 만들면 `pydantic-settings`가 환경 변수에서 값을 읽는다. 조립은 `Container` 클래스가 한다 (`agent-architecture`의 "조립").
- 도구는 `<기능>Tools` 클래스의 메서드, LangChain 미들웨어는 `AgentMiddleware`를 물려받은 클래스, `StateGraph` 노드는 어댑터의 메서드다 (`langgraph-conventions`). 다른 그래프에 꽂으라고 내놓는 노드는 presentation의 노드 클래스다 (`agent-architecture`의 "입구가 LangGraph 노드일 때"). 함수에 붙이는 데코레이터(`@tool`, `@wrap_model_call`)로 만들지 않는다.
- 클래스가 의존하는 동작을 함수로 넘기지 않는다 (`now: Callable[[], datetime]` ✕). 포트(`Clock`)로 받는다. 서버가 꺼질 때 부를 닫기 메서드(`Platform.closers`에 넣는 `client.aclose`), 프레임워크에 넘기는 메서드(`tool(self.get_product)`), 할 일을 받아 돌려 주는 도우미에 넘기는 일(`self._time_limit.run(...)`, 다시 시도에 넘기는 `lambda`)만 값으로 넘긴다.
- **클래스가 쓰는 다른 객체는 생성자로 받는다.** 설정 값도 바꿔 끼울 구현도 없는 도우미(`SentenceSplitter`, `ErrorRuleBook`)만 생성자 안에서 만든다.
- 정적 메서드만 모은 클래스(`class Utils:`에 `@staticmethod`만)는 만들지 않는다. 이름만 클래스인 함수 묶음이다. 메서드는 인스턴스를 만들어 부른다.
- 모듈 수준에 둘 수 있는 것: 상수, `logger`, 프레임워크 객체(`app`, `router`), 모듈이 내놓는 인스턴스(`local.py`의 `factory`).

## 이름 규칙

- 메서드·함수·변수·모듈 파일: `snake_case` (예: `get_balance`, `order_tools.py`)
- 클래스: `PascalCase` (예: `OrderService`, `LlmProvider`)
- 상수: `UPPER_SNAKE_CASE` (예: `MAX_RETRY_COUNT`)
- 모듈 밖에서 쓰지 않는 것: 앞에 `_` (예: `_parse_response`)
- 참/거짓 값·메서드: `is_`, `has_`, `can_` 접두사 (예: `is_active`, `has_permission`)
- 메서드 이름은 동사로 시작한다 (예: `create`, `find`, `update`, `delete`).

### 생성·변환 메서드 이름

이름만 읽어도 "무엇으로부터 무엇을 만드는지" 알 수 있어야 한다.

| 뜻 | Java/Kotlin | Python | 예 |
|---|---|---|---|
| 값을 넣어서 만들기 | `Money.of(1000, "KRW")` | 생성자 그대로 | `Money(1000, "KRW")` |
| 다른 것**으로부터** 만들기 | `OrderResponse.from(order)` | `from_<원본>` `@classmethod` | `OrderResponse.from_order(order)` |
| 새로 만들기 / 되살리기 | `create()`, `restore()` | 같음 (`@classmethod`) | `Order.create(...)`, `Order.restore(...)` |
| 다른 것**으로** 바꾸기 | `order.toResponse()` | `to_<대상>` | `order.to_response()` |
| 정해진 상태의 값 만들기 | `Result.passed()` | 그 상태 이름 `@classmethod` | `ReviewResponse.not_reviewed()`, `Result.passed()` |

- Python은 같은 이름의 메서드를 여러 개 만들 수 없다(오버로딩 없음). 그래서 `from` 뒤에 원본 이름을 붙여 구분한다: `from_order`, `from_row`, `from_request`.
- `create()`·`restore()`는 **만드는 상황에 따라 채우는 값이 다를 때만** 만든다 (예: 새 주문은 id 없음·상태 "접수됨", 되살린 주문은 저장된 id·상태). 만드는 방법이 하나면 생성자를 바로 쓴다.
- pydantic 모델은 pydantic 이름을 쓴다: 딕셔너리로부터 `model_validate(...)`, 딕셔너리로 `model_dump()`.
- 명사만 쓴 이름(`OrderResponse.order`)은 "가지고 있는 값"으로 읽힌다. 만드는 메서드에 쓰지 않는다.

## Import

- `*` import 금지. 쓰지 않는 import 제거.
- 순서: 표준 라이브러리 → 외부 패키지 → 내 프로젝트(`app`). 그룹 사이 빈 줄. Ruff(`I` 규칙)가 정리한다.
- 내 프로젝트는 절대 경로로 가져온다 (`from app.infrastructure.tools.product_tools import ProductTools`). 상대 경로(`from ..tools`) 금지.

## 메서드

- 한 메서드 30줄 이내 권장. 넘으면 분리 검토.
- 인자 3개 이내 권장(`self` 제외). 넘으면 늘 함께 다니는 값(Data Clumps)이 있는지 보고, 있으면 데이터 모델로 묶는다. 없으면 그대로 둔다. 숫자를 맞추려고 관계없는 값을 묶지 않는다.
- **같은 타입 인자가 나란한 공개 메서드는 이름 인자 전용(`*`)으로 받는다.** 순서를 바꿔 넘겨도 타입 검사가 잡지 못한다 (`def blocked(cls, *, code: str, message: str)`). 타입이 다른 값 객체로 나눌 수 있으면 값 객체가 먼저다 (`core:oop-principles`의 "값 객체").
- 콜백에 값을 묶어 넘길 때는 `functools.partial` 대신 `lambda`를 쓴다 (`lambda attempt: self._ask_once(prompt, attempt)`). `partial`은 인자가 빠져도 Pyrefly가 잡지 못한다.
- 하나의 메서드는 하나의 책임만 수행.
- **한 메서드 안의 문장은 같은 높이로 적는다 (추상화 수준 통일, SLAP).** 업무 단계(검사한다, 저장한다)와 기술 세부(`asyncio` 사용법, 정규식 반복, 재시도 반복)를 한 메서드에 섞지 않는다. 기술 세부는 이름 붙은 메서드나 도우미 클래스(`TimeLimit`)로 빼고 그 이름으로 부른다.
- **파이썬 전용 장치로 줄 수를 줄이지 않는다.** Java·Kotlin 개발자가 처음 봐도 읽히게 평범한 `for`·`if`로 쓴다. 아래는 쓰지 않는다.

| 쓰지 않는 것 | 대신 |
|---|---|
| `dataclasses.fields(self)` + `getattr(self, name)`로 필드를 돌며 처리 | 필드를 하나씩 적는다 (`if not self.code.strip(): …`) |
| `operator.attrgetter("code")`, `itemgetter(0)` | `lambda item: item.code` |
| `(*(item.code for item in items), EXTRA)`처럼 풀어서 조립 | 리스트를 만들고 `append`한 뒤 돌려준다 |
| 한 줄에 겹친 컴프리헨션, 조건이 둘 이상 붙은 컴프리헨션 | `for` 문으로 푼다 |
| `functools.reduce`, 겹친 `map`·`filter` | `for` 문 |

- 한 겹짜리 컴프리헨션(`[item.code for item in items]`)과 `sorted(items, key=lambda item: item.code)`는 써도 된다.
- **기본값에 리스트·딕셔너리 같은 변하는 값 금지.** `def f(items: list[str] = [])` ✕ → `items: list[str] | None = None` 후 안에서 만든다.

### 클래스 안 배치 순서

위에서 아래로 읽으면 "무엇을 하는 클래스인지 → 어떻게 하는지" 순서가 되게 놓는다 (내려가기 규칙, Stepdown Rule). Java 클래스의 배치와 같다.

| 순서 | 무엇 | 예 |
|---|---|---|
| 1 | 상수, 필드 (Enum 값 포함) | `name: str`, `GWA_WA = ("과", "와")` |
| 2 | 생성자와 만들어질 때 도는 검사, 생성 메서드 | `__init__`, `__post_init__`, `of()`, `from_order()` |
| 3 | 공개 메서드. 그 클래스의 핵심 동작부터 | `cancel()`, `fill()` |
| 4 | 값만 돌려주는 공개 메서드와 프로퍼티 (getter 성격) | `items`, `list_forms()` |
| 5 | 비공개 메서드. 부르는 순서대로 | `_replace()`, `_has_final_consonant()` |

- 핵심 동작이 값만 돌려주는 메서드보다 아래에 있으면 안 된다.
- 비공개 메서드를 공개 메서드 사이에 끼우지 않는다. 공개 메서드를 다 읽으면 그 클래스가 하는 일이 보여야 한다.
- 모듈 수준 상수는 import 다음, 클래스 앞에 둔다.

### 필드 선언과 생성자

**`__init__`을 직접 쓰는 클래스는 필드를 클래스 맨 위에 이름과 타입으로 선언하고, 값은 `__init__`에서 넣는다.** Java·Kotlin처럼 클래스 맨 위만 보면 어떤 필드가 있는지 보인다.

```python
class OrderService(OrderUseCase):
    _orders: OrderRepository
    _clock: Clock

    def __init__(self, orders: OrderRepository, clock: Clock) -> None:
        self._orders = orders
        self._clock = clock
```

- `__init__`에서 만드는 필드는 빠짐없이 선언한다. 예외 클래스와 테스트용 가짜도 같다.
- 이런 클래스는 선언하는 줄에 값을 넣지 않는다 (`_items: list[str] = []` ✕). 그 값을 모든 객체가 같이 쓴다. 상수와 Enum 값은 필드 선언이 아니므로 값을 적는다.
- dataclass와 pydantic 모델("데이터 모델")은 생성자를 만들어 주므로 `__init__`을 쓰지 않는다. 기본값은 선언하는 줄에 적는다. pydantic 모델인 프레임워크 클래스를 물려받을 때도 같다.
- setter(`set_status()`, `@status.setter`)를 만들지 않는다. 상태를 바꿀 때는 뜻이 있는 이름의 메서드로 바꾼다 (`core:oop-principles`의 "캡슐화").

## 타입 표시

- **모든 메서드·함수**의 인자와 반환값에 타입을 적는다. 반환이 없으면 `-> None`.
- 3.11 문법: `list[str]`, `dict[str, int]`, `str | None`. `List`, `Optional` 같은 `typing` 옛 이름 금지.
- `Any` 피하기. 모양이 정해진 딕셔너리는 TypedDict나 pydantic 모델로.
- 다른 그래프에 꽂는 노드 입구는 예외다. 바깥 그래프의 State 모양을 모르므로 `Mapping[str, object]`로 받고 `dict[str, object]`를 돌려준다. 키 이름 상수는 요청·응답 DTO 안에만 둔다 (`agent-architecture`의 "입구가 LangGraph 노드일 때").
- 인터페이스(포트·유스케이스)는 `abc.ABC`와 `@abstractmethod`로 정한다 (`agent-architecture`).
- **부모 클래스의 메서드를 구현하거나 덮어쓰는 메서드에는 `@override`를 붙인다.** 포트·유스케이스의 구현, 프레임워크 클래스(`AgentMiddleware` 등)를 물려받아 덮어쓰는 메서드, 테스트용 가짜가 모두 해당한다. Python 3.11에는 `typing.override`가 없으므로 `from typing_extensions import override`로 가져온다. `__init__` 같은 특수 메서드에는 붙이지 않는다. 다른 데코레이터와 함께 쓸 때는 `@override`를 맨 위에 둔다.
- 타입 검사는 Pyrefly가 맡는다.

## 데이터 모델

용도에 따라 나눠 쓴다.

| 용도 | 쓰는 것 | 이유 |
|---|---|---|
| 바깥과 주고받는 데이터 (API 요청·응답, LLM 구조화 출력) | pydantic `BaseModel` | 들어올 때 형식을 검사한다 |
| 환경 변수 설정 | `pydantic-settings`의 `BaseSettings` (`app/infrastructure/settings.py`의 `Settings` 하나) | 환경 변수와 `.env`를 읽어 형식을 검사한다. Spring의 `@ConfigurationProperties` 역할 |
| LangGraph 상태 | `TypedDict` | LangGraph 공식 방식. 다른 그래프에 꽂는 노드 입구는 `Mapping[str, object]`로 받는다 (위 "타입 표시") |
| 내부 값 묶음 | `@dataclass(frozen=True)` | Java record와 같다. 값 비교·변경 불가 |

- 내부 값 묶음은 반드시 `frozen=True`. 안 붙이면 값을 바꿀 수 있는 일반 클래스가 된다.
- **같은 타입 칸이 둘 이상이면 `kw_only=True`를 붙인다** (`@dataclass(frozen=True, kw_only=True)`). 순서로 만들면 두 값이 바뀌어도 타입 검사가 잡지 못한다.
- 만들 때 검증은 `__post_init__`에서 한다. 어떤 경로로 만들든 잘못된 객체가 생기지 않는다. 객체는 자기 값이 올바른지 스스로 책임진다 (자기 검증).
- 노드 입구에서 State를 읽는 요청 DTO는 예외다 (`agent-architecture`의 "입구가 LangGraph 노드일 때").
- **생성 때 검사는 생성자(`__post_init__`, `__init__`) 안에 `if … raise …`로 한눈에 보이게 쓴다.** 검사를 `_validate_…()`·`_reject_…()` 메서드로 빼서 다른 곳으로 보내지 않는다. 생성자만 읽으면 어떤 규칙이 있는지 다 보여야 한다. 조건이 한 줄로 읽히지 않으면 조건만 물음 메서드(`_has_duplicate_code()`처럼 True/False를 돌려주는 것)로 빼고 `raise`는 생성자에 둔다. Kotlin의 `init` 안에 `if (…) throw …`를 차례로 적는 모양과 같다.
- 다른 객체에게 맡긴 검사는 그 객체가 `raise`한다 (`template.require_variables(expected)`). 그 객체만 아는 값이 예외 문구에 들어가기 때문이다 (`core:oop-principles`의 "묻지 말고 시킨다"). 생성자에는 맡기는 한 줄이 보이면 된다.

```python
@dataclass(frozen=True)
class Money:
    amount: int
    currency: str

    def __post_init__(self) -> None:
        if self.amount < 0:
            raise InvalidMoneyError(self.amount)  # 문구는 예외가 만든다
        if not self.currency.strip():
            raise BlankCurrencyError()
```

### 값 객체

만드는 기준, 검사 자리, 다니는 범위, 이름은 `core:oop-principles`의 "값 객체"를 따른다. Python에서는 이렇게 쓴다.

```python
# app/domain/order/vo/order_number_vo.py
@dataclass(frozen=True)
class OrderNumberVO:
    """주문 번호 글 하나."""

    value: str

    def __post_init__(self) -> None:
        if not self.value.strip():
            raise InvalidOrderNumberError.blank()


# app/application/order/service.py — 서비스가 Command의 글을 값 객체로 바꿔 포트에 넘긴다
order = await self._orders.find(OrderNumberVO(command.order_number))
```

- 값 하나를 감싼 값 객체는 `@dataclass(frozen=True)`에 칸이 `value` 하나다. 칸이 하나라 `kw_only`는 붙이지 않는다. 이름 끝에 `VO`를 붙인다.
- 칸이 여럿인 값 묶음(위 `Money`)도 값 객체다. 이름에 `VO`를 붙이지 않고 `app/domain/<기능>/`에 둔다. 같은 타입 칸이 둘 이상이면 `kw_only=True`를 붙인다.
- 생성 메서드 없이 생성자로 만든다. Kotlin의 `UsernameVO.from(value)`은 생성자를 감춘 관례이고, Python에서는 생성자가 그 자리다. 규칙은 `__post_init__`에 적는다. 규칙이 없으면 `__post_init__`도 없다.
- `VO` 파일은 `app/domain/<기능>/vo/<이름>_vo.py`에 둔다. 테스트도 같은 경로다.
- 글이 필요한 자리(로그의 `%s`, 요청 본문, 예외 생성 메서드)에는 `.value`를 넘긴다. 값 객체를 그대로 넘기면 `OrderNumberVO(value='A-1')`이 찍힌다. `__str__`은 정의하지 않는다. 정의하면 그대로 찍을 때와 목록이나 다른 객체 안에 담겨 찍힐 때(`repr`)의 출력이 달라진다.
- 민감한 값을 감싼 값 객체는 `value: str = field(repr=False)`로 출력에서 뺀다.
- **값 객체와 글을 `==`로 견주면 오류 없이 늘 거짓이다. Pyrefly도 잡지 못한다.** 값 객체끼리 견준다 (`order.number == OrderNumberVO("A-1")`). 테스트의 단언도 값 객체로 견준다. 아직 검사하지 않은 바깥 글과 견줘야 할 때만 `.value`를 꺼낸다.
- `frozen=True`를 빼도 다른 테스트는 통과한다. 만든 뒤 값을 바꿀 수 없는지 확인하는 테스트를 따로 둔다 (`python-testing`의 "변이 테스트").

## 예외 처리

- 의미 있는 예외 클래스를 만든다 (예: `ProductNotFoundError`). 이름은 `Error`로 끝낸다.
- 예외 클래스를 두는 곳은 `agent-architecture`의 "예외 위치"를 따른다 (공통 예외는 `app/common/errors.py`).
- `except:`(아무것도 안 적음) 금지. 구체적인 예외 타입을 잡는다.
- `except Exception`은 아래 세 곳과, 정리만 하고 그대로 다시 올리는 곳(아래)에서만 쓰고, 그 줄 위에 이유를 주석으로 적는다. 그 밖의 곳에서는 쓰지 않는다.
  - LLM 호출을 감싸 `UpstreamError`로 바꾸는 곳 (`langgraph-conventions`). LLM 구현마다 던지는 예외가 다르다.
  - `SseResponse`가 `error` 이벤트로 바꾸는 곳 (`fastapi-conventions`). 스트리밍이 시작된 뒤에는 전역 핸들러가 잡지 못해 여기가 마지막 경계다.
  - 다른 에이전트 그래프에 꽂히는 노드 입구의 노드 메서드 (`agent-architecture`의 "입구가 LangGraph 노드일 때"). 노드 밖은 가져다 쓴 쪽의 코드라 여기가 마지막 경계다. 자기 앱 안의 엔드포인트·노드는 지금처럼 잡지 않고 전역 핸들러에 맡긴다 (스트리밍 중이면 `SseResponse`). 이 예외는 다른 에이전트 그래프에 꽂히는 노드에만 쓴다.
- 정리만 하고 그대로 다시 올리는 곳: 실패했을 때만 연 것을 닫고 `raise`로 같은 예외를 올리는 경우다. 예외를 삼키지 않으므로 써도 된다. 취소(`asyncio.CancelledError`)는 `Exception`이 아니라서 잡히지 않는다. 취소 때도 닫아야 하면 `except (Exception, asyncio.CancelledError):`로 함께 잡는다. 성공했을 때도 닫아야 하면 `finally`를 쓴다.
- 예외를 바꿔 던질 때는 원인을 잇는다: `raise ProductLookupError(...) from e`.
- 예외 메시지에 맥락을 넣는다 (예: `"상품을 찾을 수 없다: product_id=P001"`). 키·개인정보는 넣지 않는다.
- **프로젝트가 만든 예외는 대상 값을 받아 메시지를 스스로 만든다.** 던지는 쪽은 `raise ProductNotFoundError(product_id)`처럼 값만 넘긴다. 문구를 던지는 곳마다 적지 않는다 (`agent-architecture`의 "예외 위치"). `raise SomeError(f"… {값}")`처럼 던지는 자리에서 문구를 조립하면 위반이다.
- **이유가 여러 개인 예외는 이유마다 생성 메서드(`@classmethod`)를 둔다.** 잡는 쪽이 이유를 구분해 다르게 처리하지 않으면 클래스를 이유 수만큼 늘리지 않는다. 문구는 생성 메서드 안에만 적는다.

```python
class SetupError(AppError):
    """설정이 비었거나 틀렸을 때."""

    @classmethod
    def blank_value(cls, key: str) -> "SetupError":
        return cls(f"설정값이 비었다: key={key}")

    @classmethod
    def unknown_source(cls, source: str) -> "SetupError":
        return cls(f"모르는 저장소 종류다: source={source}")


raise SetupError.blank_value("LLM_GATEWAY.URL")   # 던지는 쪽은 값만 넘긴다
```

| 경우 | 모양 |
|---|---|
| 이유가 하나 | 생성자가 값을 받는다 — `raise OrderNotFoundError(order_id)` |
| 이유가 여러 개, 잡는 쪽이 구분하지 않음 | 이유별 생성 메서드 — `raise SetupError.blank_value(key)` |
| 이유가 여러 개, 잡는 쪽이 구분해 다르게 처리 | 이유마다 하위 예외 클래스 |

```python
class ProductNotFoundError(AppError):
    """상품 번호에 해당하는 상품이 없을 때.

    Attributes:
        product_id: 찾지 못한 상품 번호.
    """

    product_id: str

    def __init__(self, product_id: str) -> None:
        super().__init__(f"상품을 찾을 수 없다: product_id={product_id}")
        self.product_id = product_id
```

- 도구의 예외 처리는 `langgraph-conventions`를 따른다 (LLM이 읽을 문장으로 돌려준다).

## 비동기

- FastAPI 엔드포인트와 LangGraph 노드를 `async def`로 쓸 때, 그 안에서 오래 기다리는 동기 함수(`requests.get`, `time.sleep`, 동기 DB 드라이버)를 부르지 않는다.
- 동기 라이브러리밖에 없으면 `anyio.to_thread.run_sync(...)`로 감싼다.
- 비동기 메서드는 `await` 없이 부르지 않는다.

## 로그

- `print` 금지. `logging.getLogger(__name__)`을 쓴다.
- **API 키, 개인정보, 프롬프트 전문은 로그에 남기지 않는다.** 질문·답이 필요하면 길이나 요청 id만 남긴다.
- 로그 메시지는 `%` 인자 방식: `logger.info("도구 호출: %s", tool_name)`. 로그에서는 f-string을 쓰지 않는다 (로그 수준이 꺼져 있어도 문자열이 만들어진다).

## 기타

- 매직 넘버 금지. 상수로 뺀다.
- 문자열 조립은 f-string (로그 제외).
- 파일 경로는 `pathlib.Path`. `os.path` 금지.
- 환경 변수는 `app/infrastructure/`의 설정 모듈에서만 읽는다 (`agent-architecture`). 다른 곳에서 `os.environ` 금지.

## 독스트링과 주석

**독스트링과 주석은 모두 한국어로 쓴다.** 도구 설명도 한국어다 (평가 결과를 보고 바꿀 수 있다).

### 독스트링 대상

| 대상 | 수준 |
|---|---|
| 클래스, 모듈 밖에서 쓰는 메서드, API 엔드포인트 | Google 스타일로 자세히 (`Args:`, `Returns:`, `Raises:`). 다만 본문이 한두 줄이거나 이름과 타입만으로 인자·반환이 자명하면 한 줄만 쓴다. 설명이 코드보다 길어지지 않게 한다 |
| 도구 메서드 (`<기능>Tools`) | LLM이 읽는 설명서 — 아래 규칙 |
| 포트(ABC) 메서드 | 자세히 (구현이 지켜야 할 계약) |
| 비공개 메서드 (`_` 접두사) | 한 줄 |
| 자명한 메서드, 포트 구현 메서드 | 생략 |

- **첫 문장에 책임을 적는다.** 첫 줄만 읽고 무엇을 하는지 알 수 있어야 한다.
- 한 문장은 짧게. 한 줄에 한 개념.

```python
async def find_product(self, product_id: str) -> Product:
    """상품 id로 상품 정보를 조회한다.

    Args:
        product_id: 조회할 상품 id.

    Returns:
        조회한 상품.

    Raises:
        ProductNotFoundError: 상품이 없을 때.
    """
```

### 도구 메서드 독스트링 — LLM용 설명서

LLM은 이 독스트링을 읽고 도구를 쓸지 정한다. 사람용 설명이 아니다.

- 도구는 `<기능>Tools`의 메서드를 `tool(self.<메서드>, parse_docstring=True)`로 감싸 만든다 (`langgraph-conventions`의 "도구 만들기"). 본문은 도구 설명으로, `Args:`는 인자 설명 칸으로 LLM에게 간다.
- 첫 문장: 무엇을 하는 도구인지.
- **언제 쓰는지, 언제 쓰면 안 되는지**를 적는다.
- 돌려주는 내용을 본문에 적는다. `Returns:`는 LLM에게 가지 않으므로 쓰지 않는다.
- `Args:`에 각 인자의 뜻과 형식(예: "8자리 숫자")을 적는다. 인자 이름과 맞지 않으면 도구를 만들 때 오류가 난다.

```python
class ProductTools:
    """상품 유스케이스를 부르는 도구 묶음. 공개 메서드 하나가 도구 하나다."""

    _products: ProductUseCase

    def __init__(self, products: ProductUseCase) -> None:
        self._products = products

    def build(self) -> list[BaseTool]:
        """에이전트에 넘길 도구 목록을 만든다."""
        return [tool(self.get_product, parse_docstring=True)]

    async def get_product(self, product_id: str) -> str:
        """상품 번호로 상품 이름과 가격을 조회한다.

        사용자가 특정 상품의 가격을 물을 때 쓴다.
        상품 번호를 모르면 쓰지 말고 사용자에게 번호를 먼저 묻는다.
        상품 정보 문장을 돌려준다. 상품이 없으면 없다는 안내 문장을 돌려준다.

        Args:
            product_id: 상품 번호. 영문 대문자 P와 숫자 3자리 (예: P001).
        """
        ...
```

### 구현 주석

- 코드가 "무엇을 하는지"는 주석으로 쓰지 않는다. 코드가 설명해야 한다.
- **"왜 이렇게 하는지"만** 남긴다 (업무 규칙, 우회 사유, 제약 조건).
- 번호 주석(`① ②`, `1. 2.`)은 달지 않는다.
- "무엇"을 쓰지 않는다는 규칙의 예외: 순서를 보여 주는 메서드에는 단계마다 주석 한 줄을 둔다 (`core:general-style`의 "주석").

```python
async def _review_step_by_step(self, command: ReviewCommand) -> ReviewResult:
    """검토 순서. 규칙 읽기 → 목록 만들기 → 프롬프트 만들기 → LLM에 묻기."""
    # 규칙을 저장소에서 읽는다.
    rules = await self._repository.find_all()
    # 읽은 것을 정렬하고 검사한 목록으로 만든다.
    rule_book = RuleBook(rules)
    # 그 목록과 질문으로 프롬프트를 만든다.
    prompt = self._prompt_builder.build(rule_book, command.question)
    # LLM에 묻는다. 다시 물을 때 규칙은 다시 읽지 않고 위에서 만든 것을 쓴다.
    return await self._retry.run(lambda attempt: self._ask_once(prompt, attempt))
```

- 마지막 줄은 `return`이지만 LLM에 묻는 일을 하므로 단계다. `return result`처럼 값만 돌려주는 줄에는 달지 않는다.
