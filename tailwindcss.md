## 기본 사용법
- html 파일에서 태그의 class에 지정된 class명 삽입
<img width="600" alt="Untitled" src="https://github.com/FRONTENDSCHOOL8/taing/assets/132893321/26c56138-6f64-4f34-9144-24515041628e">

- 사용가능한 class들은 tailwind 공식 홈페이지에서 검색할 수 있습니다. (Quick search 클릭)
<img width="1374" alt="Untitled2" src="https://github.com/FRONTENDSCHOOL8/taing/assets/132893321/93f13338-5a55-4ffe-9514-c360bf4d0d8a">

## 추가 사용법
<img width="622" alt="Untitled3" src="https://github.com/FRONTENDSCHOOL8/taing/assets/132893321/8fb40d33-45c0-4fb2-b5a7-3eafe6c4d06f">

- width, height, font-size, padding, margin 등 px을 사용하여 스타일링할 수 있는 프로퍼티들은 text-16pxr 과 같이 숫자 뒤에 ‘pxr’을 붙여 쓸 수 있습니다.

## @layer 사용법
- @layer : 테일윈드 커스텀 클래스 지정할 때 사용
<img width="649" alt="Untitled4" src="https://github.com/FRONTENDSCHOOL8/taing/assets/132893321/882e3b6b-d652-4b82-ab71-68f5fb9403b5">

- 테일윈드 지시어가 있는 css파일에 @layer components {} 를 선언한 후 그 안에 커스텀 스타일을 작성하시면 됩니다.
- @apply 를 선언하시면 그 뒤에 테일윈드 클래스로 스타일을 조합할 수 있습니다.
- 중괄호 안에 css 프로퍼티로 스타일을 조합할 수도 있습니다.