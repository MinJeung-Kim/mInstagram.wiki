## [Optimistic UI Update](https://swr.vercel.app/docs/mutation)
- 글로벌한 mutate의 사용 : `const { mutate } = useSWRConfig();` 
- swr을 사용할때 mutate를 받아올 수 있다 :  `const { data, mutate } = useSWR('/api/user', fetcher);` 

### optimisticData
- 즉각적인 ui 업데이트를 위한 데이터를 제공해주면 ui상의 업데이트가 먼저 이루어지고 나중에 서버에서 받아온 데이터로 다시 update됨.
