## Date
2022-01-26

## Status
Accepted

## Context
- DE 그룹에서는 SQLAlchemy를 사용해 Query를 작성하거나, CTE를 생성하는 파이썬 코드를 많이 작성
- 이때 하나의 함수 안에 SQLAlchemy를 사용해 Query를 추출하면서, 동시에 데이터를 처리한 후 Return 하는 경우가 있음
```python
# example1
def get_result() -> list:
  result_list = db.session.query(table.person_id).all()
  return result_list
```
- 또한 하나의 함수 안에서 SQLAlchemy를 사용해 CTE 를 생성
```python
# example2
def get_cte_table() -> CTE:
  person_id_table = db.session.query(table.person_id).cte("person_id_table")
  return person_id_table
```

- 2개의 예시처럼 코드를 작성한 후, pytest를 사용해 "**SQLAlchemy로 작성된 코드가 정확히 원하는 SQL로 뽑히는지**" 알고 싶다면 코드를 수정해야 함

## Decision
- 하나의 함수를 분리해 Query를 추출하는 함수를 따로 작성
- Query를 리턴하는 함수를 불러와 사용
```python
# example1
def get_result() -> list:
  result_list = get_person_id_query().all()
  return result_list

def get_person_id_query() -> Query:
  return db.session.query(table.person_id)
```
```python
# example2
def get_cte_table() -> CTE:
  person_id_table = get_person_id_table_query().cte("person_id_table")
  return person_id_table

def get_person_id_table_query() -> Query:
  return db.session.query(table.person_id)
```

## Consequences
- pytest를 통해 SQLAlchemy로 작성된 파이썬 코드가 원하는 Query로 추출되는지 확인 시 **코드를 수정할 필요가 없음**
- 긴 Query 문으로 인해 함수 안의 코드가 길어지는 것을 방지

- 기존의 코드들을 수정하게 된다면 이와 같은 형식으로 수정한 후, 테스트 파일도 수정