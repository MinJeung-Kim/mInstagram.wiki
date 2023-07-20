## [SWR](https://swr.vercel.app/ko)
- 네트워크 상태 라이브러리
- `stale-while-revalidate`의 약자
- Data Fetching을 위한 리액트 훅
- `Vercel`에서 만든 라이브러리.
- SWR 패턴 
   - HTTP cache전략 중 하나.
   - 우선 빠르게 캐시된 데이터를 보내준 후 다시 fetch 요청을 하고 신선한 데이터가 오면 신선한 데이터를 보여줌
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
- 사용자 로그인을 위한 full-stack 라이브러리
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

## [Spinners](https://www.davidhu.io/react-spinners/)
- UI 라이브러리
- 스토리북으로 되어있음.

## [Timeago.js](https://github.com/hustcc/timeago.js)
- 상대적인 시간

## [React Multi Carousel](https://github.com/YIZHUANG/react-multi-carousel)
- 수평으로 스크롤링을 간편하게 구현할 수 있음.