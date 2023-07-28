## Custom Hook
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

### usePosts()


