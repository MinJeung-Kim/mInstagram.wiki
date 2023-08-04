## CSR → SSR 페이지 업데이트 

### 💩원인
- 버튼은 `CSR`이 되어서 실시간으로 cash가 업데이트되지만, `followers`와 `following`의 숫자는 변경되지 않는다.
- `page reflash`를 해주어야 변경되는 문제 발생.

![chrome_0gsnnBLOE6](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/b48a2368-4d40-48a6-a59c-690d8e2924e9)

### ✨해결
### [useRouter()](https://nextjs.org/docs/app/api-reference/functions/use-router#userouter)
- `router.refresh()`: Refresh the current route. Making a new request to the server, re-fetching data requests, and re-rendering Server Components. The client will merge the updated React Server Component payload without losing unaffected client-side React (e.g. `useState`) or browser state (e.g. scroll position).
- [useTransition](https://react.dev/reference/react/useTransition)

```ts
// ./components/FollowButton.tsx

"use client";
import { useState, useTransition } from "react";
import { useRouter } from "next/navigation";
import { PulseLoader } from "react-spinners";
import { ProfileUser } from "@/model/user";
import useMe from "@/hooks/me";
import Button from "./ui/Button";

type Props = { user: ProfileUser };

export default function FollowButton({ user }: Props) {
  const { username } = user;
  const { user: loggedInUser, toggleFollow } = useMe();

  const router = useRouter();
  const [isPending, startTransition] = useTransition();
  // 네트워크 요청을 감지하는 State
  const [isFetching, setIsFetching] = useState(false);
  // 현제 업데이트가 발생하고 있는지 
  const isUpdating = isPending || isFetching;

  ...

  const handleFollow = async () => {
    setIsFetching(true);
    await toggleFollow(user.id, !following);
    setIsFetching(false);
    startTransition(() => {
      router.refresh();
    });
  };

  return (
    ...
    <Button
      disabled={isUpdating}
      text={text}
      onClick={handleFollow}
      red={text === "Unfollow"}
    />
  );
}
```
![chrome_qItsRdYHtu](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/3ba6e831-cc4e-448f-952f-ee8d43b90e76)


