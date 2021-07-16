## Basic

* 들여쓰기는 2칸으로 한다.
* SQL 구문, 내장 함수, 예약어 등은 대문자로 작성한다.
  * SELECT, FROM, WHERE, AS, COUNT, SUM 등
* 테이블, 컬럼, 변수 이름은 snake_case로 작성한다.
  * 외부 제공 테이블의 경우는 예외가 있을 수 있음

Format
* SELECT, FROM, JOIN 등은 한 줄에 단독으로 존재한다.
* 한 줄에는 하나의 컬럼, 하나의 조건만 들어가게 작성한다.
  * AND, OR, 쉼표(,)는 줄의 마지막에 쓴다.

```SQL
-- Do
SELECT
  a.subject_id,
  a.hadm_id
FROM
  mimiciii.admissions a
JOIN
  mimiciii.patients p
ON
  a.subject_id = p.subject_id
WHERE
  gender = 'F' AND
  dob > '2100-01-01'
```
