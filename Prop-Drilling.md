## ⁉️ What's Prop Drilling
- props를 React Component 트리를 거치며 하위 컴포넌트로 데이터를 전달하는 과정

### 🐞 버그 발생
- 사용자 페이지의 `PostGrid`의 `post`는 **좋아요 버튼 기능이 안됨.**
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/4e3ac9e2-3ac5-478a-a952-78460fc2dbd4" width="60%" height="auto"> 

### 💩 원인
- like를 업데이트하면 api post를 업데이트하는데 홈에있는 api post는 전체적으로 업데이트 되지만, 개별적인 `swr` `cacheKey`를 가지고 있기때문에 동기화가 안됨.
- 홈 → `/api/posts`
- 사용자 페이지 → `/api/users/${username}/${query}`
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/11806e39-8dd1-4c94-8460-009e05c6a4ea)

### ✨ 해결
- `custom hook`에서 제공해주는 `usePosts()`를 사용해서 `cacheKey`를 받아오도록 수정.
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/c38fe2b9-5583-4bdd-b344-5d48048c7a35)
- ⚠️ 위와 같이 수정해도 사용자페이지에서 좋아요 버튼이 동작하지 않는다.
- save post → `/api/users/focso5/saved`
- ActionBar → `/api/posts`
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/7682b978-fc52-41ec-8526-ab37602fce11)
- postGrid에서 `cacheKey`를 하위 컴포넌트들에게 전달하여 해결. 

![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/41d1ff40-62ee-415e-9e5f-8596956e4ecd)
