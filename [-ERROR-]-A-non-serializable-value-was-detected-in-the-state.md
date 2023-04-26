## [ ERROR ] A non-serializable value was detected in the state

- **문제**
  - 모달을 각 페이지별로 만들어야하는데 제일 아래 컴포넌트에 Props-drilling 하는 코드가 보기 싫어서 Redux State에 콜백함수를 넣음
  - 각각의 모달 선택지(삭제,신고,수정 등등)에 맞은 리듀서를 만들고 액션 타입에 맞추어 디스패치하면 잘동작할꺼라고 생각함
  - 결론적으로 동작은 하나 에러를 띄움
    ![image](https://user-images.githubusercontent.com/17325845/210471636-cf538826-c07a-4fe8-b820-e66f24ce09c4.png)
- **원인**
  - Redux의 state에는 직렬화 할 수 없는 값(non-serializable)을 넣으면 안된다고 경고함
  - Redux-DevTools에서 state값을 비교할 때 직렬화해서 사용하는데 직렬화 할 수 없는 값이 들어가면 시간여행 디버깅 등 기능을 사용 할 수 없고 올바르게 작동한다고 보장 할 수 없음
- **해결**
  - 첫번째, 권장하는대로 Redux State에 함수를 저장하는게 아닌 컴포넌트간에 Props-drilling를 사용하여 전달해서 사용
  - 두번째, Redux-DevTools가 올바르게 동작하는것에 관심이 없다면 Redux의 직렬화를 확인하는 기본 미들웨어에서 각 액션들을 예외처리한다.
  - 세번째, 약간 편법이지만 createAsyncThunk를 사용하여 내부에 함수를 작성하여 작동하게 할 수 있다.
- **결론**
  - Redux-DevTools가 올바르게 동작하는것에 관심이 없고, 다른 미들웨어들을 사용할때 발생하는 추가적인 오류를 감안할 수 있다면 Redux 공식문서에서도 State에 직렬화 할 수 없는 값을 넣어도 상관없다는 글이 쓰여있다.

> 공식사이트 인용글
> [https://redux.js.org/faq/organizing-state#can-i-put-functions-promises-or-other-non-serializable-items-in-my-store-state](https://redux.js.org/faq/organizing-state#can-i-put-functions-promises-or-other-non-serializable-items-in-my-store-state)