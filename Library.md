## [SWR](https://swr.vercel.app/ko)
- 네트워크 상태 라이브러리
- `stale-while-revalidate`의 약자
- Data Fetching을 위한 리액트 훅
- `Vercel`에서 만든 라이브러리.
- SWR 패턴 
   - HTTP cache전략 중 하나.
   - 우선 빠르게 캐시된 데이터를 보내준 후 다시 fetch 요청을 하고 신선한 데이터가 오면 신선한 데이터를 보여줌
```bash
$ npm i swr
```

```ts
import useSWR from 'swr'
 
function Profile() {
  const { data, error, isLoading } = useSWR('/api/user', fetcher)
 
  if (error) return <div>failed to load</div>
  if (isLoading) return <div>loading...</div>
  return <div>hello {data.name}!</div>
}
```

## [NextAuth.js](https://next-auth.js.org/)
- 사용자 로그인을 위한 `full-stack` 라이브러리
- 양방향 지원.
- 서버라우터, 미들웨어, forn-end까지 구현 가능.
```ts
import { SessionProvider } from "next-auth/react"

export default function App({
  Component, pageProps: { session, ...pageProps }
}) {
  return (
    <SessionProvider session={session}>
      <Component {...pageProps}/>
    </SessionProvider>
  )
}
```

### Server
- Dynamic Route 설정 <br />
   - ` ./app/api/auth/[...nextauth]/route.ts `
   - 서버상에서 로그인에 관련된 다양한 API를 처리해주기 위해서 설정.
   - 자체적으로 서버상에서 필요한 다양한 API를 자동으로 구현해줌.

### Client
- 로그인한 사용자의 정보 확인을 위한 `useSession Hook` 제공.
- login, logout 함수 제공.


## [Spinners](https://www.davidhu.io/react-spinners/)
- UI 라이브러리
- 스토리북으로 되어있음.
```bash
$ npm i react-spinners
```

## [Timeago.js](https://github.com/hustcc/timeago.js)
- 상대적인 시간을 구함
```bash
$ npm i timeago.js
```
```ts
// ./util/date.ts

import { format } from "timeago.js";

export function parseDate(date: string) {
  return format(date);
}
```

## [React Multi Carousel](https://github.com/YIZHUANG/react-multi-carousel)
- 수평으로 스크롤링을 간편하게 구현할 수 있음.
```bash
$ npm i react-multi-carousel
```