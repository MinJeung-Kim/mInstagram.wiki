## SEO 최적화
### layout
- default : 기본 title
- template : 하위 childer에서 지정한 title 

```ts
// ./app/layout.tsx

...

export const metadata: Metadata = {
  title: { 
    default: "mInstagram", 
    template: "mInstagram | %s",
  },
  description: "mInstagram Photos",
};

...
```

### page
- 기본적인 페이지.

```ts
// ./app/search/page.tsx

import UserSearch from "@/components/UserSearch";
import { Metadata } from "next";

export const metadata: Metadata = {
  title: "User Search",
  description: "Search users to follow",
};

export default function SearchPage() {
  return <UserSearch />;
}
```

### dynamic page 
- username에 따라 metadata 변경

```ts
// ./app/user/[username]/page.tsx

import { getUserForProfile } from "@/service/user";
import { Metadata } from "next";

...

export async function generateMetadata({ params: { username }, }: Props): Promise<Metadata> 
{
  const user = await getUserForProfile(username);
  return {
    title: `${user?.name}(@${user?.username}) • mInstagram Photos`,
    description: `${user?.name}'s all mInstagram posts`,
  };
}
```
