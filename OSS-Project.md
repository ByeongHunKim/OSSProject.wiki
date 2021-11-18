Welcome to the OSSProject wiki!

# `#5 커밋 수정 내용`
- 회원가입 성공 시 홈으로 자동이동 
   - `useHistory Hook` 을 통해 회원가입을 했을 때도 로그인에 성공 했을 때 처럼 홈 화면으로 바로 이동하게 구현
* 로그인에 성공하였을 때, `nabvar`에서 로그인 및 회원가입 링크가 사라지게 구현
   - `sessionStorage`에서 `localStorage`로 변경하여 토큰을 저장하게 하였음
   - `helpers` folder를 만들어서 `AuthContext`를 사용함
   - 로그인을 하였을 때 자동적으로 사라지지만, page를 refresh하면 다시 렌더링되는 이슈 발생. 
     - App.js에서 `useEffect`를 통해 해결