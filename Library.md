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