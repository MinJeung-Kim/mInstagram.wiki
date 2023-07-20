## [Sanity-Studio Setup](https://www.sanity.io/docs/getting-started-with-sanity)
- 클라우드상의 데이터를 읽고, 수정하고 관리할 수 있는 UI.
- 웹 어플리케이션이기 때문에 커스텀이 가능.

#### Getting started

```
$ npm create sanity@latest 
...

? Login type Google

Opening browser at https://api.sanity.io/v1/auth/login/google?type=token&label=Book3+%2F+Windows&origin=http%3A%2F%2Flocalhost%3A4321%2Fcallback

Login successful
Good stuff, you're now authenticated. You'll need a project to keep your
datasets and collaborators safe and snug.
✔ Fetching existing projects
// ? 프로젝트 명:
? Project name: instagram 
// ? 기본 데이터 세트 구성 사용
? Use the default dataset configuration? Yes
✔ Creating dataset
// ? 이 Next.js 폴더에 Sanity 프로젝트에 대한 구성 파일을 추가하시겠습니까?
? Would you like to add configuration files for a Sanity project in this Next.js folder? No
// ? 프로젝트 경로
? Project output path: .\sanity-studio
// ? 프로젝트 템플릿 선택 동영상 프로젝트(스키마 + 샘플 데이터)
? Select project template Movie project (schema + sample data)
// ? TypeScript를 사용하시겠습니까?
? Do you want to use TypeScript? Yes
// ? 호스팅된 백엔드의 데이터세트에 공상과학 영화 샘플링 추가
? Add a sampling of sci-fi movies to your dataset on the hosted backend? Yes
✔ Bootstrapping files from template
✔ Resolving latest module versions
✔ Creating default project files
// ? 종속성 설치에 사용할 패키지 관리자
? Package manager to use for installing dependencies? npm 

Success! Now, use these commands to continue:

First: cd C:\Project\instagram\sanity-studio - to enter project’s directory
Then: npm run dev - to run Sanity Studio

Other helpful commands
sanity docs - to open the documentation in a browser
sanity manage - to open the project settings in a browser
sanity help - to explore the CLI manual
// ? 훌륭한 개발자 커뮤니티가 있습니다. 가입 초대장을 보내시겠습니까?
? We have an excellent developer community, would you like us to send you an invitation to join? No
```
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/7266c292-f962-495f-9be8-a7cf4e77b6ce" width="300" height="auto"> 
<br />

#### [스키마 정의 ](https://www.sanity.io/docs/schema-types)
- 클라우드 상에 저장할 데이터가 어떤 형태인지, 어떤 문서들이 있는지 정의.

```ts
// sanity-studio/schemas/index.ts
import post from "./post";
import user from "./user";

export const schemaTypes = [user, post]
```
```ts
// sanity-studio/schemas/user.ts

import {Rule} from 'sanity'

export default { 
  title: 'User',
  name: 'user',
  type: 'document',
  fields: [
    {
      // user id
      title: 'Username', // 프론트에서 사용
      name: 'username', // 실제 백엔드에서 접근할 때 사용
      type: 'string', // 타입
    },
    {
      // user name
      title: 'Name',
      name: 'name',
      type: 'string',
    },
    {
      title: 'Email',
      name: 'email',
      type: 'string',
    },
    {
      title: 'Following',
      name: 'following',
      type: 'array',
      of: [
        {
          type: 'reference',
          to: [{type: 'user'}], // 참고할 데이터 스키마
        },
      ],
      // 중복 방지.
      validation: (Rule: Rule) => Rule.unique(),
    },
    
  ],
}
```
#### 실행
```bash
$ cd sanity-studio
$ npm run dev

```
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/62baaedf-1573-4256-9560-e863570c9dce" width="550" height="auto"> 
<br /> 
