## 사용 예
### 💩원인
- 한 컴포넌트(ActionBar) 전체적인 로직을 담고있으므로 지나친 정보를 가지는 문제 발생.

```ts
// ./components/ActionBar.tsx

...
import { SimplePost } from "@/model/post";
import { useSession } from "next-auth/react";
import { useSWRConfig } from "swr";

type Props = {
  post: SimplePost;
};

export default function ActionBar({ post }: Props) {
  const { id, text, createdAt, likes, username } = post;
  const { data: session } = useSession();
  const user = session?.user;
  const liked = user ? likes.includes(user.username) : false;
  const [bookmared, setBookmared] = useState(false);
  const { mutate } = useSWRConfig();

  const handleListe = (like: boolean) => {
    fetch("api/likes", {
      method: "PUT",
      body: JSON.stringify({ id, like }),
    }).then(() => mutate("api/posts"));
  };

  return ...
}
```

### ✨해결 - usePosts()

```ts
// ./hooks/posts.ts

import { SimplePost } from "@/model/post";
import useSWR, { useSWRConfig } from "swr";

// posts를 가지고 오기 위해서 어떤 url 어떤 캐시키를 사용하는지,
// 좋아요가 변경되면 내부에서 어떤일을 해주어야 하는지 캡슐화 해주는 hook
export default function usePosts() {
  // posts를 가지고 오는 로직.
  const { data: posts, isLoading, error } = useSWR<SimplePost[]>("/api/posts");
  const { mutate } = useSWRConfig();

  // 어떤 post에 어떤 사용자의 username을 like할건지 ?
  const setLike = (post: SimplePost, username: string, like: boolean) => {
    // 
    fetch("/api/likes", {
      method: "PUT",
      body: JSON.stringify({ id: post.id, like }),
    }).then(() => mutate("/api/posts"));
  };

  return { posts, isLoading, error, setLike };
}

```

### hook 재사용
```ts
// ./components/PostList.tsx

"use client";
...
import usePosts from "@/hooks/posts";

export default function PostList() {
  // const { data: posts, isLoading: loading } = useSWR<SimplePost[]>("/api/posts");
  const { posts, isLoading: loading } = usePosts();

  return ...
}
```
