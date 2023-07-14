## 테스트 데이터 작성 
- 작성된 데이터는 `Content Lake 클라우드`에 보관.
- 데이터를 관리하기 위해 Sanity Studio 어플리케이션 설치.
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/901bf592-f01f-4b9f-a04d-ecd4f211c4d4" width="800" height="auto">

## [Preview 만들기](https://www.sanity.io/docs/previews-list-views)
- 원하는 스키마 안에서 preview키를 입력하고 어떤걸 select 할지 명시.
```ts
export default {
  name: 'movie',
  type: 'document',
  fields: [
    {
      title: 'Title',
      name: 'title',
      type: 'string'
    },
    {
      title: 'Release Date',
      name: 'releaseDate',
      type: 'date'
    }
  ],
  preview: {
    select: {
      title: 'title',
      subtitle: 'releaseDate'
    }
  }
}
```
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/70706e14-9792-4944-8190-d1d0d8bf73ae)

