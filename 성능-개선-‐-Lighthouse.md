## Lighthouse
### 1. 새 시크릿 창 
- 기존 브라우저 창에서는 캐시된 데이터가 존재할 수 있으니, 정확한 성능확인을 위해 `새 시크릿 창`으로 측정.

![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/a432ef08-2a95-42ee-8d8e-73ed9000625e)

### 2. 로그인 전 성능 확인
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/2d46eb5b-a301-45e1-acb8-99747f689008" width="75%" height="auto"> 

### 3. 로그인 후 성능 확인
- 로그인 후 왼쪽 상단 `+`버튼 클릭해서 다시 성능 확인.
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/62b3dfbd-e205-43ce-8518-f57aed90ae1d" width="75%" height="auto">  

<br />

### 4. 웹 접근성(Accessibility) 
#### ⚠️ Links do not have a discernible name 개선
- 각 버튼에 관련된 `component`의 `<Link>`태그와 `<Button>`태그에 `aria-label={title}` 추가.
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/1988e880-855a-4ebc-b1c2-cead72c86a68" width="65%" height="auto"> 


```ts
// ./components/ui/ToggleButton.tsx

type Props = {
  ...
  title: string;
};

export default function ToggleButton({
  ...
  title,
}: Props) {
  return (
    <button aria-label={title} onClick={() => onToggle(!toggled)}>
      {toggled ? onIcon : offIcon}
    </button>
  );
}
```
```ts
// ./components/ActionBar.tsx

...

export default function ActionBar({ post, children, onComment }: Props) {
  ...

  return (
    <>
      <div className="flex justify-between my-2 px-4">
        <ToggleButton
          title={liked ? "unlike" : "like"}
          toggled={liked}
          onToggle={handleLike}
          onIcon={<HeartFillIcon />}
          offIcon={<HeartIcon />}
        />
        <ToggleButton
          title={liked ? "unbookmark" : "bookmark"}
          toggled={bookmarked}
          onToggle={handleBookmark}
          onIcon={<BookmarkFillIcon />}
          offIcon={<BookmarkIcon />}
        />
      </div>
      ...
    </>
  );
}

```

#### ⚠️ Buttons do not have an accessible name 개선
- `<Button>`태그에 `aria-label={title}` 추가.
```ts
// ./components/UserPosts.tsx

"use client";
...

const tabs = [
  { type: "posts", title: "User posts", icon: <PostIcon /> },
  {
    type: "saved",
    title: "Saved posts",
    icon: <BookmarkIcon className="w-3 h-3" />,
  },
  {
    type: "liked",
    title: "Liked posts",
    icon: <HeartIcon className="w-3 h-3" />,
  },
];
export default function UserPosts({ user: { username } }: Props) {
 ...
  return (
    <section>
      <ul className="flex justify-center uppercase">
        {tabs.map(({ type, icon, title }) => (
          <li
            className={`mx-12 p-4 cursor-pointer border-black ${
              type === query && "font-bold border-t"
            }`}
            key={type}
            onClick={() => setQuery(type)}
          >
            <button className="scale-150 md:scale-100" aria-label={title}>
              {icon}
            </button>
            <span className="hidden md:inline">{type}</span>
          </li>
        ))}
      </ul>
      ...
    </section>
  );
}
```

#### ⚠️ Background and foreground colors do not have a sufficient contrast ratio.
 
- `<button class="font-bold my-2 text-sky-700>` 
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/f4d4cc21-9cda-46b3-a3e1-7d055040ae31" width="60%" height="auto"> 


### 5. 결과 확인
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/f74e20bf-ac3f-4dc0-b54b-6d7487374763)
