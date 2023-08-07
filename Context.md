## [Context](https://react.dev/learn/passing-data-deeply-with-context)
- 단순히 prop를 하위의 자식 컴포넌트에 전달하기 위해서 불필요한 컴포넌트들이 prop를 가지고 와야되는 [prop-drilling](https://github.com/MinJeung-Kim/mInstagram/wiki/Prop-Drilling)을 `context`로 변경.

#### 1. Posts를 읽어오기 위한 cache key를 받는 context
```ts
// ./context/CacheKeysContext.tsx

import { createContext, useContext } from "react";

type CacheKeysValue = {
  postsKey: string;
};

export const CacheKeysContext = createContext<CacheKeysValue>({
  postsKey: "/api/posts",
});

// 외부에서 사용하기 편하도록 useCacheKeys 생성.
export const useCacheKeys = () => useContext(CacheKeysContext);
```

#### 2. 필요한 자식 컴포넌트를 감싸준다.

```ts
// ./components/UserPost.tsx

"use client"; 
import { CacheKeysContext } from "@/context/CacheKeysContext";

...

export default function UserPost({ user: { username } }: Props) {
  const [query, setQuery] = useState(tabs[0].type);

  return (
    <section>
     ...
      <CacheKeysContext.Provider
        value={{ postsKey: `/api/users/${username}/${query}` }}
      >
        <PostGrid />
      </CacheKeysContext.Provider>
    </section>
  );
}
```

#### 3. 불필요한 prop 전달 삭제
```ts
// ./components/PostGrid.tsx

// type Props = {
//  username: string;
//  query: string;
// };

// export default function PostGrid({ username, query }: Props) {
export default function PostGrid() {
 // const cacheKey = `/api/users/${username}/${query}`
 // const { posts, isLoading } = usePosts(cacheKey); 
  const { posts, isLoading } = usePosts();

  return (
    <div className="w-full text-center">
      {isLoading && <GridSpinner />}
      <ul className="grid grid-cols-3 gap-4 py-4 px-8">
        {posts &&
          posts.map((post, index) => (
            <li key={post.id}>
             // <PostGridCard post={post} priority={index < 6} cacheKey={cacheKey}/>
              <PostGridCard post={post} priority={index < 6} />
            </li>
          ))}
      </ul>
    </div>
  );
}

```

#### 4.context의 key로 대체
```ts
// ./hooks/posts.ts

// export default function usePosts(cacheKey: string = "/api/posts") {
export default function usePosts() {
  const cacheKeys = useCacheKeys(); 
  const {
    data: posts,
    isLoading,
    error,
    mutate,
 // } = useSWR<SimplePost[]>(cacheKey);
  } = useSWR<SimplePost[]>(cacheKeys.postsKey);

  ...

  return { posts, isLoading, error, setLike, postComment };
}
```