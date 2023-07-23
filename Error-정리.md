
## Warning: Prop `style` did not match.
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/dfc7cd4f-ef35-41e6-a525-339c43434af1)
#### 💩원인
- 서버상에서 렌더링한 ui와 클라이언트에서 하이드레이션이 발생한 다음에 보여지는 style이 매칭되지 않아서 발생.

#### ✨해결

```ts
// ./components/ui/GridSpinner.tsx

import dynamic from "next/dynamic";

const GridLoader = dynamic(
  () => import("react-spinners").then((lib) => lib.GridLoader),
  {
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