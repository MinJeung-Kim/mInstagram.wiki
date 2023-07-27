## [Mutation & Revalidation](https://swr.vercel.app/docs/mutation)

### Mutate를 사용해야되는 경우
- ActionBar.tsx의 상태가 변경되었는데 PostList.tsx에 반영되지 않을 경우

#### 💩원인
- PostList.tsx에서는 SWR를 사용해서 받아온 데이터가 posts로 할당이 되어있음.
- PostList.tsx에서 네트워크 통신후 받아온 데이터는 내부적으로 cache key로 사용되기때문에 업데이트가 되더라도 cache된 데이터를 보여줌.

```ts
// ./components/ActionBar.tsx

...

export default function ActionBar({ post }: Props) {
  const { id, text, createdAt, likes, username } = post;
  const { data: session } = useSession();
  const user = session?.user;
  const [liked, setLiked] = useState(user ? likes.includes(user.username) : false); 

  const handleListe = (like: boolean) => {
    fetch("api/likes", {
      method: "PUT",
      body: JSON.stringify({ id, like }),
    }).then(() => setLiked(like));
  };

  return (
   ...
  );
}
```

```ts
// ./components/PostList.tsx

"use client";
...

export default function PostList() {
  const { data: posts, isLoading: loading } =
    useSWR<SimplePost[]>("/api/posts");

  return (
    ...
  );
}
```

#### ✨해결
- Mutate를 사용해서 Revlidation 요청을 함.

```ts
// ./components/ActionBar.tsx

...

export default function ActionBar({ post }: Props) {
  const { id, text, createdAt, likes, username } = post;
  const { data: session } = useSession();
  const user = session?.user;
  const liked = user ? likes.includes(user.username) : false; 
  const { mutate } = useSWRConfig();

  const handleListe = (like: boolean) => {
    fetch("api/likes", {
      method: "PUT",
      body: JSON.stringify({ id, like }),
    }).then(() => mutate("api/posts"));
  };

  return (
   ...
  );
}
```