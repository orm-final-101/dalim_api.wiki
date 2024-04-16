## 백엔드 컨벤션
import 후 엔터 2줄로 구분합니다
class와 class 사이 엔터 2줄로 구분합니다

따옴표 : 쌍따옴표

변수명 : snake_case

함수명 : camelCase

클래스명 : PascalCase

model에서는 데이터 필드만 지정. 데이터 가공은 views.py에서 합니다.
단, meta 사용은 허용합니다

## 프론트엔드 컨벤션

따옴표 : 쌍따옴표
 
변수명 : snake_case

함수명 : camelCase

클래스명 : kebab-case

단, useState의 경우 [isActive, setIsActive] 식으로 camelCase를 사용합니다

숫자의 경우 0부터 시작합니다

파일명의 경우 snake_case를 사용합니다

클래스명과 파일명은 '형태-의미-순서-상태' 순으로 조합합니다

예시: .button-submit-03-disable
예시: icon_favorite_on.svg / icon_favorite_off.svg

[접두사, 접미사 정리]

ico : 아이콘

bg : 배경이미지

get : 함수명. api 요청 (ex. getData)

set : 함수명. 요청 받아온 데이터를 변수에 할당할 때 (ex. setData)

is : 변수명. 상태를 할당할 때 (ex. is_loading)

trans, parse : 함수명. 데이터를 변환할 때
