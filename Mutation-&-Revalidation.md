## [Mutation & Revalidation](https://swr.vercel.app/docs/mutation)
- sanity의 해당 post의 likes에 업데이트 됨.
- 문제는 PostList.tsx에서는 SWR를 사용해서 받아온 데이터가 posts로 할당이 되어있음.
내부적으로 cache key로 사용되기때문에 업데이트가 되더라도 cache된 데이터를 보여줌.

```ts
// ./components/ActionBar.tsx

...

export default function ActionBar({ post }: Props) {
  const { id, text, createdAt, likes, username } = post;
  const { data: session } = useSession();
  const user = session?.user;
  const [liked, setLiked] = useState(user ? likes.includes(user.username) : false);
  const [bookmared, setBookmared] = useState(false);
  const { mutate } = useSWRConfig();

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