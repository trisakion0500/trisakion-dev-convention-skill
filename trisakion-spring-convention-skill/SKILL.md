---
name: trisakion-spring-convention-skill
description: 트리스하기오스가 Spring Boot를 쓰는 모든 프로젝트(특정 프로젝트 한정이 아님)에서 따르는 Java/Spring 전용 개발 컨벤션. 패키지 구조와 컨트롤러→서비스→리포지토리 호출 방향, 생성자 주입, record 기반 요청/응답 타입과 금액/소수 타입 규칙, SQL 작성 규칙(select * 금지, 값 바인딩 필수, 상태 변경 UPDATE의 이전 상태 조건), PostgreSQL/MySQL DB별 차이, 트랜잭션 경계와 @Transactional 주의사항(자기 호출·private 메서드·체크 예외), REST 컨벤션과 요청 키 기반 재처리 방지, 로깅(MDC 요청 ID) 규칙을 코드 작성 시 자동 적용한다. 동시 요청 처리·재시도 안전성·보안·SP 규약 등 언어 무관 공통 원칙은 기존 trisakion-dev-convention-skill을 따르며, 이 스킬은 Java/Spring에만 해당하는 내용만 담는다. Spring Boot 프로젝트에서 코드를 작성·리뷰할 때 사용.
---

# Spring Boot 개발 컨벤션

Spring Boot를 쓰는 프로젝트라면 어디든 동일하게 적용되는 Java/Spring 전용 개발 원칙이다. 특정 프로젝트가 아니라 Spring Boot를 쓰는 모든 프로젝트를 대상으로 한다.

**단일 출처 원칙**: 동시 요청 처리·재시도 안전성·보안·로깅·SP 규약 등 언어에 무관한 공통 규칙은 `trisakion-dev-convention-skill`(이하 "기존 스킬")에 있다. 이 스킬은 그 규칙 문구를 복사하지 않고 "기존 스킬 N장을 따른다"로만 참조한다 — 공통 규칙이 바뀌면 기존 스킬만 고치면 되고, 이 스킬은 Java/Spring에만 해당하는 내용(문법·타입·프레임워크 관례)만 담는다.

**우선순위**: 사용자 지시 > 프로젝트 `CLAUDE.md`와 기존 코드 > 이 스킬 > 기존 공통 스킬. 프로젝트가 이미 다른 관례로 굳어 있으면 그 프로젝트의 기존 코드를 따른다.

**기존 규칙과 부딪히는 내용을 발견하면 임의로 정하지 않는다** — 작업을 멈추고 사용자에게 물어본다.

## 0. 기존 스킬을 Java/Spring에 맞추는 방법

- **코드 스타일**: 단문 if를 중괄호 없이 다음 줄 들여쓰기로 쓰는 규칙(기존 스킬 1장)은 Java에도 그대로 적용한다 — Java 진영의 중괄호 필수 관례(체크스타일 등)보다 이 프로젝트의 기존 스킬 1장을 우선한다.
- **주석**: JSDoc 대신 Javadoc(`/** ... */`)으로 쓴다. `@author`/`@modified` 관례(기존 스킬 1장)는 그대로 유지한다 — 모든 exported 단위가 아니라 Java에서는 모든 public 클래스/메서드 단위로 적용한다.
- **상태/구분값**: DB 컬럼에는 숫자로 저장하고 컬럼 `COMMENT`에 의미를 남기는 규칙(기존 스킬 16장)은 그대로 따른다. Java 쪽에서는 이 숫자 코드값을 가진 `enum`으로 변환해서 쓴다 — enum은 코드값을 필드(`code`)로 갖고, 역변환은 정적 메서드 `fromCode(int)`로 하며, 일치하는 코드가 없으면 예외를 던진다(알 수 없는 코드를 조용히 null이나 기본값으로 넘기지 않는다). **enum의 `ordinal()`은 저장하지 않는다** — enum 선언 순서가 바뀌면 이미 저장된 값의 의미가 깨지기 때문이다. 변환이 실제로 일어나는 위치는 접근 방식마다 다르다 — JPA는 `AttributeConverter`, MyBatis는 `TypeHandler`, JdbcClient 등 직접 매핑 방식은 리포지토리의 `RowMapper` 안에서 변환한다.

  ```java
  public enum ProjectStatus {
      ACTIVE(1), SUSPENDED(0);

      private final int code;

      ProjectStatus(int code) {
          this.code = code;
      }

      public int getCode() {
          return code;
      }

      public static ProjectStatus fromCode(int code) {
          for (ProjectStatus status : values()) {
              if (status.code == code) {
                  return status;
              }
          }
          throw new IllegalArgumentException("알 수 없는 code: " + code);
      }
  }
  ```
- **에러 처리**: 기존 스킬의 ERROR_MAP + BusinessException 패턴(9장)을 Java에서는 `ErrorCode` enum(코드별 메시지/HTTP 상태를 보관) + `BusinessException extends RuntimeException`(ErrorCode를 받아 던짐) + `@RestControllerAdvice` 전역 예외 처리기로 구현한다. 처리기가 `BusinessException`은 그대로, 프레임워크 기본 예외와 미분류 예외는 별도 규칙으로 정규화해 응답하는 원칙(9장)은 동일하게 적용된다.
- **SP 규약**: SP를 쓰는 프로젝트는 기존 스킬의 SP 규약(4장)을 그대로 따르고, 리포지토리는 SP 호출만 담당한다(비즈니스 로직을 리포지토리에 두지 않는다). SP를 쓰지 않는 프로젝트는 아래 3장(SQL) 규칙을 따른다.
- **적용하지 않는 것**: 기존 스킬 중 Node/TypeScript 전용 내용(예: 3장의 "테스트 완료 후 사용한 포트의 node 프로세스를 종료한다")은 Java 프로젝트에 적용하지 않는다.

## 1. 구조

- 계층(controller/service/repository) 기준이 아니라 **기능(도메인)별 패키지**로 구성한다.
- 호출 흐름은 **컨트롤러 → 서비스 → 리포지토리 한 방향**으로만 간다. 역방향 호출은 하지 않는다.
- 컨트롤러가 서비스를 건너뛰고 리포지토리를 직접 호출하는 것은 **판단(비즈니스 로직) 없이 단순 조회만 중계하는 경우에만** 예외로 허용한다 — 그 외의 경우는 반드시 서비스를 거친다.
- 의존성은 생성자 주입 + `private final` 필드로 받는다. 필드에 `@Autowired`를 붙이지 않는다.
- 외부 시스템(다른 서버 API, 메시지 큐 등) 연동은 인터페이스를 두고 그 뒤에서 구현한다 — 호출부는 구체 구현체가 아니라 인터페이스에 의존한다.

## 2. 타입

- 요청/응답 DTO와 조회 결과 타입은 `record`로 선언한다. JPA 엔티티는 이 규칙의 예외다(식별성·변경 추적이 필요해 클래스로 둔다).
- null이 될 수 없는 숫자/불리언 필드는 래퍼 타입(`Long`/`Integer`/`Boolean`) 대신 기본 타입(`long`/`int`/`boolean`)을 쓴다.
- 금액은 `long`(최소 단위 정수)으로 표현한다. 소수점이 꼭 필요한 값(환율, 비율 등)은 `BigDecimal`을 쓰고, `double`/`float`는 쓰지 않는다 — 이진 부동소수점 오차가 금액·비율 계산에 누적되는 것을 막기 위함이다.
- `Optional`은 메서드 반환 타입에만 쓴다 — 필드, 파라미터, 컬렉션 요소 타입으로는 쓰지 않는다.

## 3. SQL

- `SELECT *`를 쓰지 않고 필요한 컬럼만 나열한다.
- 컬럼명과 매핑 대상 필드명이 다르면 별칭(`AS`)으로 맞춘다.
- 값은 반드시 파라미터 바인딩으로 전달한다 — MyBatis를 쓰는 프로젝트는 문자열이 그대로 치환되는 `${}` 대신 바인딩되는 `#{}`를 쓴다.
- 상태를 바꾸는 UPDATE는 WHERE절에 이전 상태 조건을 포함하고, 영향받은 행 수를 확인한다(원리는 기존 스킬 5장의 동시성 처리 원칙과 같다).
- JPA를 쓰는 프로젝트는 N+1 쿼리 여부를 연관관계 매핑 설정만으로 판단하지 않고, 실제 실행되는 SQL 로그로 직접 확인한다.

## 4. DB 차이

- **PostgreSQL**: 식별자에 큰따옴표를 쓰지 않는다(대소문자 구분 문제 방지). 테이블/컬럼 설명은 컬럼 정의에 붙는 절이 아니라 별도의 `COMMENT ON` 구문으로 남긴다. `updated_at`은 DB가 자동으로 갱신해주지 않으므로 애플리케이션 코드에서 직접 갱신한다. 삽입/갱신 결과를 바로 받아야 하면 `RETURNING`을, 있으면 갱신·없으면 삽입해야 하면 `ON CONFLICT`를 활용한다. `TINYINT`가 없으므로 상태/구분값 컬럼은 `SMALLINT` + `CHECK` 제약으로 대응한다.
- **MySQL**: 테이블 정의 전반은 기존 스킬의 테이블 DDL 컨벤션(16장)을 그대로 따른다.

## 5. 트랜잭션

- 외부 API 호출은 트랜잭션 범위 밖에서 수행한다 — DB 트랜잭션을 잡은 채로 외부 호출 응답을 기다리면 커넥션을 오래 점유하게 된다.
- 외부 호출 전에 먼저 "무엇을 호출했는지" 요청 기록을 커밋해둔다. 외부 호출의 응답을 못 받으면 실패로 단정하지 않고 "결과 모름" 상태로 남긴 뒤, 나중에 재조회로 실제 결과를 확인해 정리한다.
- 트랜잭션 안/밖 로직이 한 메서드에 섞여야 하면 `@Transactional` 애너테이션으로 경계를 나누는 대신 `TransactionTemplate`으로 트랜잭션 범위를 코드로 명시한다.
- **`@Transactional` 주의사항**: 같은 클래스 안에서의 내부 호출(self-invocation)과 `private` 메서드에는 프록시 기반 AOP가 적용되지 않아 트랜잭션이 걸리지 않는다. 기본 설정에서는 체크 예외(checked exception)가 발생해도 롤백되지 않고 그대로 커밋된다 — 롤백이 필요하면 `rollbackFor`를 명시하거나 언체크 예외로 던진다.

## 6. REST

- 리소스 경로는 복수형 명사로 짓는다.
- 목록 조회 결과가 없을 때는 빈 배열과 200 OK를 반환한다(404나 null이 아니다).
- 가격, 보너스, 권한처럼 클라이언트가 위변조하면 안 되는 값은 항상 서버가 결정한다 — 클라이언트가 보낸 값을 그대로 신뢰하지 않는다.
- 재시도될 수 있는 생성 요청(POST)은 요청 키를 받아 유니크 제약으로 한 번만 처리하고, 이미 처리된 요청 키면 새로 만들지 않고 처음 처리된 결과를 그대로 반환한다(원리는 기존 스킬 6장의 재시도 안전성 원칙과 같다).

## 7. 로그

- `System.out.println`을 쓰지 않고 로깅 프레임워크(Logger)만 쓴다.
- 요청 진입 시 요청 ID를 MDC에 넣고, 반드시 `finally` 블록에서 제거한다 — 스레드 풀이 재사용되므로 제거하지 않으면 다음 요청에 값이 새어 나간다.
- SQL 바인딩 값까지 보이는 로그(예: JPA `show_sql`/파라미터 로깅)는 로컬 환경에서만 켠다.

## 8. 마치기 전 점검표

- [ ] 컨트롤러 → 서비스 → 리포지토리 방향을 지켰는가, 역방향 호출은 없는가 — 컨트롤러의 리포지토리 직접 호출은 판단 없는 단순 조회일 때만 예외인가.
- [ ] 생성자 주입만 썼는가, 필드 `@Autowired`는 없는가.
- [ ] 요청/응답/조회 결과가 `record`인가(엔티티 제외).
- [ ] 금액은 `long`, 소수는 `BigDecimal`인가, `double`/`float`를 쓰지 않았는가.
- [ ] `SELECT *`, MyBatis `${}`를 쓰지 않았는가.
- [ ] 상태 변경 UPDATE에 이전 상태 조건과 영향 행 수 확인이 있는가.
- [ ] 외부 API 호출이 트랜잭션 밖에 있는가, `@Transactional` self-invocation/private 메서드 함정은 없는가.
- [ ] 재시도 가능한 생성 요청에 요청 키 + unique 처리가 있는가.
- [ ] `System.out.println` 대신 Logger를 썼는가, MDC 요청 ID를 `finally`에서 제거했는가.
