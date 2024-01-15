# tailwind를 사용하다 막히면 언제든지 조장을 호출하도록 합시다.

## 기본 사용법

- `html`파일에서 태그의 class에 지정된 class명을 삽입합니다.
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/94e4a305-f804-42b2-b151-9faf892ffa79/37989454-24fd-4c30-8f9a-59f78a0ea5de/Untitled.png)
    
- 사용가능한 class들은 tailwind 공식 홈페이지에서 검색할 수 있습니다. (Quick search 클릭)
    - css 프로퍼티로 검색할 수 있습니다. ex) width, font-size, background 등등..
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/94e4a305-f804-42b2-b151-9faf892ffa79/9fcf574d-5f0a-43cf-844a-42a4c60f471d/Untitled.png)
    

## 추가 사용법

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/94e4a305-f804-42b2-b151-9faf892ffa79/d43a1164-33e8-41e4-8630-b9ef82a9ec70/Untitled.png)

- width, height, font-size, padding, margin 등 px을 사용하여 스타일링할 수 있는 프로퍼티들은 `text-16pxr` 과 같이 숫자 뒤에 ‘pxr’을 붙여 쓸 수 있습니다.

## `@layer`사용법

> `@layer`는 테일윈드 커스텀 클래스를 지정할 때 사용합니다.
> 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/94e4a305-f804-42b2-b151-9faf892ffa79/5ec6aec3-f895-408c-8081-3fe5a7caed71/Untitled.png)

- 테일윈드 지시어가 있는 css파일에 `@layer components {}` 를 선언한 후 그 안에 커스텀 스타일을 작성하시면 됩니다.
- `@apply` 를 선언하시면 그 뒤에 테일윈드 클래스로 스타일을 조합할 수 있습니다.
- 중괄호 안에 css 프로퍼티로 스타일을 조합할 수도 있습니다.