## [Force Dynamic](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)
- 서버가 빌드될 때 딱 한번(static)만 미리 만들어진다면, 추후 새로 추가된 데이터가 나오지 않는 문제 발생. 
- build 시, 정적(SSG)파일 확인
   ```
   $ npm run build
   ```
   ![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/737ec21a-8af7-431e-887e-985e35f73b21)


- 
**`force-dynamic`: Force dynamic rendering and dynamic data fetching of a layout or page by disabling all caching of `fetch` requests and always revalidating. This option is equivalent to:**

- `getServerSideProps()` in the pages directory.
- Setting the option of every `fetch()` request in a layout or page to `{ cache: 'no-store', next: { revalidate: 0 } }`.
- Setting the segment config to `export const fetchCache = 'force-no-store'`
 