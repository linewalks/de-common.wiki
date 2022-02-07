## 2022-02-07
## Status
Accepted

## Context
- 변수명 선언 시, 변수의 타입이 변수명에 잘 나타나도록 선언되어야 함
- 참고 ([be-common - List, Dict 등의 자료구조 타입의 변수명 작성 Convention](https://github.com/linewalks/be-common/wiki/%5BADR%5D%5BAccepted%5D-List,-Dict-%EB%93%B1%EC%9D%98-%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0-%ED%83%80%EC%9E%85%EC%9D%98-%EB%B3%80%EC%88%98%EB%AA%85-%EC%9E%91%EC%84%B1-Convention))

## Decision
- List, Dict, Array인 경우, 타입을 변수명에 붙여 확실히 변수타입을 인지할 수 있도록 하기  
ex. `concept_id_list`, `person_info_dict`, `cohort_id_arr`
- Boolean의 경우 boolean 타입이 드러나도록 is, has 를 사용하여 이름 붙이기  
ex. `is_number`
- Int와 float등 numeric인 경우, numeric 타입이 드러나도록 num, count, ratio, value 등을 사용하여 이름 붙이기   
ex. `p_value`, `visit_count`

## Consequences
- List, Dict, Array인 경우, `_list`, `_dict`, `_arr` 등의 suffix를 활용하여 변수명 선언
- Boolean의 경우 `is_`, `has_` 등의 suffix를 활용하여 변수명 선언
- Numeric 타입의 경우, `_count`, `_value` 등의 suffix를 활용하여 타입이 numeric임을 암시할 수 있도록 변수명 선언