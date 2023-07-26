## [Understanding SWR](https://swr.vercel.app/ko/docs/advanced/understanding)
- `Stale-While-Revalidate`의 약자

### State Machine(상태 관리)
- `useSWR`을 호출하면 `data`, `error`, `isLoading`, `isValidating`등 필요한 state를 리턴해 준다.

### Fetch and Revalidate
- useSWR를 호출하면 <br />
① data fetching <br />
② data = undefined <br />
③ isLoading, isValidating = true <br />
④ 데이터를 받아오면(Reponse) <br />
⑤ data = value <br />
⑥ isLoading, isValidating = false <br />
⑦ Revalidate 상황이 발생 한다면 <br />
⑧ staled value를 가지고 있기때문에 => isLoading, isValidating = false <br />
⑨ 네트워크 통신을 통해서 새로운 값을 받아온다면 <br />
⑩ isLoading, isValidating = true <br />
⑪ data = new value <br />

![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/abf875cf-c34d-4b17-a4f2-7024ee7dd183)


