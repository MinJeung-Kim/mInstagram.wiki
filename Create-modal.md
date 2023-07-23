## [Portals](https://react.dev/reference/react-dom/createPortal)
- 리액트에서 제공해주는 Portals.
- 리액트는 가상의 Dom tree로 구성되어 있기때문에 제일 말단에 있는 dom 요소를 클릭 했을 경우 최상위 dom에서 보여주고 싶을때 사용.
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/1e383d99-8f83-4c61-a7ab-6c9baca38ac1" width="350" height="auto"> 

#### 사용방법
```ts
// ./app/layout.tsx

...

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" className={openSans.className}>
      <body className="w-full bg-neutral-50 overflow-auto">
        ...
        <div id="portal" />
      </body>
    </html>
  );
}

```
```ts
// ./components/ui/ModalPotal.tsx

import reactDom from "react-dom";

type Props = {
  children: React.ReactNode;
};

export default function ModalPotal({ children }: Props) {
  // 브라우저 환경일 때만 실행.
  // 서버사이드 렌더링일 경우에는 실행 X.
  if (typeof window === "undefined") {
    return null;
  }

  // portal div에 연결해주는 역할.
  const node = document.getElementById("portal") as Element;
  return reactDom.createPortal(children, node);
}
```