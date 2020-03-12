## 개요
> 프로젝트 시작에 앞서 사용할 UI 의 기본 구조 정의


## Constraint Layout
- 되도록이면 평면적 구조 유지한다.
    - 레이아웃 안에 레이아웃으로 감싸는 구조를 기피한다.
- top, bottom, left, right 를 모두 지정해준다. (match_parent 를 사용하지 않는것이 권장사항.)
- 묶어 사용해야 할 경우, `Group` 사용한다.

## View id
- id 를 지정할 때, 해당 view 의 이름을 prefix 로 지정한다. 
    - (ex. `text`, `view`, `edit` ... )
- 해당 view 의 역할에 대해 간단하게 확인할 수 있게 작성한다.
- id 형식은 `snake_case` 를 사용한다.

## EditText
- Metarial design 에서 제공하는 [Outlined text field](https://material.io/components/text-fields/#outlined-text-field) 사용