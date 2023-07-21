## [Query Language (GROQ)](https://www.sanity.io/docs/groq)
- `Graph-Relational Object Queries`의 약자.
- Sanity에서 사용하는 오픈소스 `쿼리 언어`.
- 강력하고 `직관적`이라서 배우기 쉽다.
- `정확한 정보 묘사`하기 좋고 조인쿼리가 가능.
- 사용자가 원하는 field를 작성 가능.

#### [문법](https://www.sanity.io/docs/how-queries-work)
```ts
// *[ 조건식 ]
*[_type == 'movie' && releaseYear >= 1979] 

// *[ 조건식 ]{원하는 fields}
*[_type == 'movie' && releaseYear >= 1979]{ _id, title, releaseYear } 

// *[ 조건식 | Sorting(기준) ]{원하는 fields}
*[_type == 'movie' && releaseYear >= 1979] | order(releaseYear) {
  _id, title, releaseYear 
} 

// *[ 조건식 | Sorting(기준) ]{원하는 fields}[시작 인덱스 번호...마지막 인덱스 번호]
*[_type == 'movie' && releaseYear >= 1979] | order(releaseYear) {
  _id, title, releaseYear
}[0...100]
```
