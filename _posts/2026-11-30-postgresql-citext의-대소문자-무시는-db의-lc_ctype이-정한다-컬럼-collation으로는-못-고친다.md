---
title: "PostgreSQL citext의 대소문자 무시는 DB의 LC_CTYPE이 정한다: 컬럼 collation으로는 못 고친다"
date: 2026-11-30 18:00:00 +0900
categories: ["Database", "PostgreSQL"]
tags: ["postgresql", "citext", "collation", "locale", "마이그레이션"]
permalink: /posts/postgresql-citext의-대소문자-무시는-db의-lc_ctype이-정한다-컬럼-collation으로는-못-고친다/
---

## 왜 citext를 봤나

MariaDB에서 PostgreSQL로 옮기는 작업을 검토했다. MariaDB의 `utf8mb4_general_ci` 컬럼은 대소문자를 무시하고 비교한다. `WHERE name = 'alice'`가 `Alice` 행을 찾고, UNIQUE 제약도 `Alice`와 `alice`를 같은 값으로 본다. PostgreSQL의 `text`는 대소문자를 구분하므로 같은 동작을 얻으려면 다른 수단이 필요하다. 후보 중 하나가 확장 모듈 `citext`다.

`citext`는 비교할 때 양쪽을 소문자로 바꿔서 비교한다. 그러면 "소문자로 바꾸는 규칙"은 무엇이 정할까? 그리고 정렬은? DB 생성 인자를 정하기 전에 직접 확인했다.

---

## 실험 환경

- 이미지 `postgres:15.20`(Debian), `citext` 1.6
- DB 세 개를 `template0`에서 `ENCODING 'UTF8'`로 만들었다.

{% raw %}
```sql
CREATE DATABASE db_c      TEMPLATE template0 ENCODING 'UTF8' LC_COLLATE 'C'          LC_CTYPE 'C';
CREATE DATABASE db_c_utf8 TEMPLATE template0 ENCODING 'UTF8' LC_COLLATE 'C'          LC_CTYPE 'en_US.utf8';
CREATE DATABASE db_utf8   TEMPLATE template0 ENCODING 'UTF8' LC_COLLATE 'en_US.utf8' LC_CTYPE 'en_US.utf8';

-- 세 DB에 각각 접속해서 실행
CREATE EXTENSION citext;
```
{% endraw %}

`LC_COLLATE`는 문자열 정렬 순서를, `LC_CTYPE`은 문자 분류(대소문자 변환 포함)를 정한다.

---

## 결과 1: ASCII가 아닌 글자는 LC_CTYPE이 C면 같아지지 않는다

{% raw %}
```sql
SELECT 'Alice'::citext = 'alice'::citext;
SELECT 'ÄBC'::citext   = 'äbc'::citext;
SELECT 'ΑΒΓ'::citext   = 'αβγ'::citext;
```
{% endraw %}

| 비교 | `db_c` (`C`/`C`) | `db_c_utf8` (`C`/`en_US.utf8`) | `db_utf8` (`en_US.utf8`/`en_US.utf8`) |
|---|---|---|---|
| `Alice` = `alice` | t | t | t |
| `ÄBC` = `äbc` | **f** | t | t |
| `ΑΒΓ` = `αβγ` | **f** | t | t |

`LC_CTYPE 'C'`에서는 ASCII만 소문자로 바뀐다. 영문 아이디만 쓰면 차이를 못 느끼지만, 악센트 문자나 그리스 문자가 들어오면 같은 값으로 보지 않는다.

UNIQUE 제약에서도 그대로 드러났다.

{% raw %}
```sql
CREATE TABLE u(name citext UNIQUE);
INSERT INTO u VALUES ('Äpfel');
INSERT INTO u VALUES ('äpfel');
```
{% endraw %}

| DB | 두 번째 INSERT | 남은 행 |
|---|---|---|
| `db_c` | 성공 | **2** |
| `db_c_utf8` | `duplicate key value violates unique constraint` | 1 |
| `db_utf8` | `duplicate key value violates unique constraint` | 1 |

`LC_CTYPE 'C'`인 DB에서는 "대소문자만 다른 중복"이 UNIQUE를 통과한다.

---

## 결과 2: 정렬은 LC_COLLATE를 따른다

{% raw %}
```sql
SELECT string_agg(v, ',' ORDER BY v)       FROM (VALUES ('b'),('B'),('a'),('A'),('ä')) t(v);
SELECT string_agg(v::text, ',' ORDER BY v) FROM (VALUES ('b'::citext),('B'),('a'),('A'),('ä')) t(v);
```
{% endraw %}

| DB | `text` 정렬 | `citext` 정렬 |
|---|---|---|
| `db_c`, `db_c_utf8` (`LC_COLLATE 'C'`) | `A,B,a,b,ä` | `a,A,b,B,ä` |
| `db_utf8` (`LC_COLLATE 'en_US.utf8'`) | `a,A,ä,b,B` | `a,A,ä,b,B` |

`LC_COLLATE 'C'`는 바이트 순서라 `ä`가 맨 뒤로 간다. `citext`는 소문자로 바꾼 값으로 비교하므로 `A`와 `a`가 붙는다. 단, `citext`에서 `a`와 `A`는 같은 값(동률)이라 둘 사이의 앞뒤 순서는 보장되지 않는다. 정렬 결과까지 MariaDB와 같게 하려면 이 부분을 따로 봐야 한다.

---

## 결과 3: 컬럼 collation은 `=`에는 영향이 없고 `LIKE`에는 영향이 있다

예상과 달랐던 부분이다. 일반 함수 `lower()`는 지정한 collation을 따른다.

{% raw %}
```sql
SELECT lower('ÄBC');                -- äbc   (db_c_utf8 기본)
SELECT lower('ÄBC' COLLATE "C");    -- Äbc   (C collation은 Ä를 바꾸지 않음)
```
{% endraw %}

그래서 `citext` 컬럼에 `COLLATE "C"`를 붙이면 대소문자 무시가 깨질 것이라고 예상했다. 결과는 연산마다 달랐다. `db_c_utf8`에서 같은 값(`École`, `ABC`)을 컬럼 collation만 다른 두 테이블에 넣고 비교했다.

{% raw %}
```sql
CREATE TABLE d (id int, v citext);               -- 컬럼 collation 없음
CREATE TABLE cc(id int, v citext COLLATE "C");   -- 컬럼 collation "C"
```
{% endraw %}

| 연산 | `citext` | `citext COLLATE "C"` |
|---|---|---|
| `v = 'école'` | 1건 | 1건 |
| `v LIKE 'école%'` | 1건 | **0건** |
| `v LIKE 'abc%'` | 1건 | 1건 |
| `lower(v)` | `école` | **`École`** |

UNIQUE도 `=`와 같았다. `citext COLLATE "C" UNIQUE` 컬럼에 `Äpfel` 다음 `äpfel`을 넣으면 중복 오류가 났다.

`=` 비교와 UNIQUE는 컬럼 collation을 무시했다. `LIKE`와 `lower()`는 컬럼 collation을 따라서 ASCII 밖 글자에서 대소문자 무시가 깨졌다. `=`만 시험하면 문제가 없어 보이고, 검색 화면의 `LIKE`에서 처음 드러난다. `citext` 컬럼에는 `COLLATE "C"`를 붙이지 않는다.

원인은 구현에 있다. PostgreSQL 15의 `contrib/citext` 소스에서 `=`와 비교 함수(`citext_eq`, `citextcmp`)는 소문자 변환에 컬럼 collation이 아니라 DB 기본 collation(`DEFAULT_COLLATION_OID`)을 쓴다. 소스 주석에도 입력 collation을 일부러 쓰지 않는다고 적혀 있다. 반면 `citext`의 `LIKE` 연산자는 `texticlike` 함수로 정의되어 입력 collation을 따르고, `lower()`도 입력 collation을 따른다.

반대 방향도 시험했다. `LC_CTYPE 'C'`인 `db_c`에서 컬럼에 ICU collation(`"en-x-icu"`)을 붙였다.

{% raw %}
```sql
-- db_c
CREATE TABLE uc(name citext COLLATE "en-x-icu" UNIQUE);
INSERT INTO uc VALUES ('Äpfel');
INSERT INTO uc VALUES ('äpfel');   -- 성공, 행 2개
```
{% endraw %}

PostgreSQL 15.20에서 `citext`의 `=` 비교는 컬럼 collation이 아니라 **DB 기본 `LC_CTYPE`으로 소문자를 만든다.** `LC_CTYPE 'C'`인 DB를 컬럼 단위로 고칠 수는 없다. PostgreSQL 문서의 `citext` 절에도 대소문자 변환 동작이 DB의 `LC_CTYPE`에 달려 있다고 적혀 있다.

---

## 그래서 DB 생성 인자는

{% raw %}
```sql
CREATE DATABASE app TEMPLATE template0 ENCODING 'UTF8'
    LC_COLLATE 'C' LC_CTYPE 'en_US.utf8';
```
{% endraw %}

- `LC_CTYPE 'en_US.utf8'`: `citext`가 ASCII 밖 글자도 대소문자 무시로 비교한다.
- `LC_COLLATE 'C'`: 정렬이 바이트 순서로 고정된다. OS의 glibc locale 데이터가 바뀌어도 `text` 인덱스 순서는 흔들리지 않는다. 대신 사람이 기대하는 사전 순서는 아니다.
- `citext` 인덱스는 이 보장을 그대로 받지 못한다. `citext`는 비교 전에 DB의 `LC_CTYPE`(여기서는 glibc의 `en_US.utf8`)으로 소문자를 만들기 때문에, glibc 버전이 바뀌면 소문자 변환 결과가 달라질 수 있다.

DB의 `LC_CTYPE`은 만든 뒤에 바꿀 수 없다. 15.20에서 시도하면 둘 다 거절된다.

{% raw %}
```text
ALTER DATABASE db_c_utf8 SET lc_ctype = 'C';
ERROR:  parameter "lc_ctype" cannot be changed
ALTER DATABASE db_c_utf8 LC_CTYPE 'C';
ERROR:  option "lc_ctype" not recognized
```
{% endraw %}

이미 `C`로 만든 DB라면 새로 만들고 데이터를 옮겨야 한다. 이관 전에 정하는 편이 비용이 적다.

`en_US.utf8` locale이 서버 OS에 있어야 한다는 점도 확인한다. 이 실험의 공식 Debian 이미지에는 있었다. 같은 공식 이미지라도 `postgres:15-alpine` 같은 Alpine 변형은 glibc가 아니라 musl 기반이다. Docker Hub 안내에 따르면 Alpine 변형은 PostgreSQL 15부터 ICU locale을 지원하고, 그 이전 버전은 locale을 지원하지 않는다. Debian 이미지의 `en_US.utf8` 동작을 그대로 기대하면 안 된다. Alpine 이미지는 이번에 시험하지 않았다.

---

## 다른 선택지: 비결정적 collation

PostgreSQL 문서는 `citext` 대신 비결정적(nondeterministic) collation을 검토하라고 안내한다. ICU로 대소문자를 무시하는 collation을 만들어 `text` 컬럼에 붙이는 방식이다. 15.20에서 직접 확인했다.

{% raw %}
```sql
CREATE COLLATION ci (provider = icu, locale = 'und-u-ks-level2', deterministic = false);
CREATE TABLE n(v text COLLATE ci UNIQUE);
INSERT INTO n VALUES ('Äpfel');
INSERT INTO n VALUES ('äpfel');            -- duplicate key value violates unique constraint
SELECT count(*) FROM n WHERE v = 'ÄPFEL';  -- 1
SELECT count(*) FROM n WHERE v LIKE 'äp%'; -- ERROR:  nondeterministic collations are not supported for LIKE
```
{% endraw %}

기본 DB(`LC_CTYPE 'en_US.utf8'`)에서 `=`와 UNIQUE가 대소문자를 무시했다. 대신 PostgreSQL 17까지는 비결정적 collation에서 `LIKE` 같은 패턴 매칭을 쓸 수 없다. `LIKE` 지원은 PostgreSQL 18 릴리스 노트에 들어 있다. 검색에 `LIKE`를 많이 쓰고 18 미만 버전을 쓴다면 바로 대안이 되지 않는다.

---

## 정리

| 항목 | 정하는 것 |
|---|---|
| `citext` `=`·UNIQUE | DB 기본 `LC_CTYPE`. 컬럼 collation은 영향 없음 |
| `citext` `LIKE`·`lower()` | 컬럼 collation을 따름. `COLLATE "C"`면 ASCII 밖 글자에서 깨짐 |
| 정렬 순서 | DB의 `LC_COLLATE`(이 실험은 컬럼 collation이 없는 경우) |
| `LC_CTYPE 'C'`의 함정 | ASCII만 변환. `Äpfel`과 `äpfel`이 UNIQUE를 통과. 만든 뒤 변경 불가 |
| 권장 | `LC_COLLATE 'C' LC_CTYPE 'en_US.utf8'`, DB 생성 때 결정. `citext` 컬럼에 `COLLATE "C"` 쓰지 않기 |
| 대안 | ICU 비결정적 collation. 단 PostgreSQL 18 미만은 `LIKE` 불가 |

확인하지 못한 것도 적는다.

- PostgreSQL 15.20(Debian 이미지) 한 버전만 돌렸다.
- PostgreSQL 17부터 생긴 builtin locale provider, DB 기본 provider를 ICU로 만든 경우는 시험하지 않았다.
- 한글은 대소문자가 없어 이 실험의 대상이 아니다. 터키어 `İ`처럼 locale마다 소문자 규칙이 다른 글자도 보지 않았다.
- 컬럼 collation이 `citext`의 `ORDER BY`, `ILIKE`, 정규식에 주는 영향은 실행해 보지 않았다.
- glibc 버전이 바뀔 때 `citext` 인덱스가 실제로 어긋나는 상황은 재현하지 않았다.
- MariaDB `utf8mb4_general_ci`는 악센트까지 무시한다. MariaDB 11.8.6에서 `'a' = 'ä' COLLATE utf8mb4_general_ci`가 1이었다. 그래서 `citext`와 완전히 같지 않다. 이 차이는 따로 다뤄야 한다.
