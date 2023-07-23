
## ⚠️Warning: Prop `style` did not match.
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/dfc7cd4f-ef35-41e6-a525-339c43434af1)
#### 💩원인
- 서버상에서 렌더링한 ui와 클라이언트에서 하이드레이션이 발생한 다음에 보여지는 style이 매칭되지 않아서 발생.

#### ✨해결
- Next.js에서 내부적으로 정적으로 만들수 있는 페이지를 정적으로 만들어두기때문에 dynamic하게 import 할 수 있도록 수정.

```ts
// ./components/ui/GridSpinner.tsx

import dynamic from "next/dynamic";

const GridLoader = dynamic(
  () => import("react-spinners").then((lib) => lib.GridLoader),
  {
    // 서버에서 미리 렌더링하지마!
    ssr: false,
  }
);
type Props = {
  color?: string;
};

export default function GridSpinner({ color = "red" }: Props) {
  return <GridLoader color={color} />;
}
```

```ts
// ./components/PostList.tsx

"use client";
...
import GridSpinner from "./ui/GridSpinner";

export default function PostList() {
  const {
    data: posts,
    isLoading: loading,
    error,
  } = useSWR<SimplePost[]>("/api/posts");
 
  return (
    <section>
      {loading && (
        <div className="text-center mt-32"> 
          <GridSpinner color="red" />
        </div>
      )}
      ...
    </section>
  );
}
```
<br />
<br />

## ⚠️Warning: Priority Image
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/46f73a2d-7a6d-4c64-abc6-8a155a7717e3)
#### 💩원인
- 사용자가 제일 먼저 보는 이미지에 priority옵션이 빠져있음.

#### ✨해결
```ts
// ./components/PostListCard.tsx

...

type Props = {
  post: SimplePost;
  priority?: boolean
};

export default function PostListCard({ post, priority = false }: Props) {
  const { username, userImage, image, text, createdAt, likes } = post;
  return (
    <article className="rounded-lg shadow-md border border-gray-200">
      ...
      <Image
        className="w-full object-cover aspect-square"
        src={image}
        alt={`photo by ${username}`}
        width={500}
        height={500}
        priority={priority}
      />
      ...
    </article>
  );
}
```
```ts
// ./components/PostList.tsx

"use client";
...

export default function PostList() {
  ...

  return (
    <section>
      ...
      {posts && (
        <ul>
          {posts &&
            posts.map((post, index) => (
              <li key={post.id} className="mb-4">
                // 첫번째, 두번째 이미지만 true
               // 나머지는 스크롤될때 보여줌.
                <PostListCard post={post} priority={index < 2} />
              </li>
            ))}
        </ul>
      )}
    </section>
  );
}
