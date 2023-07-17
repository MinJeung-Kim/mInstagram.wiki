## [next-auth.js](https://next-auth.js.org/configuration/initialization#route-handlers-app)
- v13 이상
```bash
npm install next-auth
```

```ts
// /app/api/auth/[...nextauth]/route.ts

import NextAuth, { NextAuthOptions } from "next-auth";
import GoogleProvider from "next-auth/providers/google";

export const authOptions: NextAuthOptions = {
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_OAUTH_ID || "",
      clientSecret: process.env.GOOGLE_OAUTH_SECRET || "",
    }),
  ],
};
const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```

#### Google login 계정 생성 방법
1. https://console.cloud.google.com/ 접속.
2. 상단 프로젝트 선택 -> `새 프로젝트` 클릭. <br />
  
   <img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/675e3e66-f8c4-4870-b5a3-18087d4ac95a" width="800" height="auto">

3. 프로젝트 명 입력 -> `대시보드` 클릭 -> `API 개요로 이동` 클릭 -> `OAuth 동의 화면` 클릭 -> `외부` 클릭 -> 앱 이름, 사용자 지원 이메일 입력.
![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/bd7a9847-77c1-4702-b22a-de5ac093cf78)

4. 사용자 인증 정보 -> 사용자 인증 정보 만들기 -> OAuth 클라이언트 ID -> 애플리케이션 유형 선택 -> 이름 입력 -> 클라이언트 ID, 클라이언트 보안 비밀번호 복사. <br />
   <img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/64537108-de8d-4d9d-9792-7c8ef250d4c6" width="900" height="auto"> 

5. URI 추가 나중에 배포된 url로 수정✨
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/d5024517-2ad7-40ce-8e01-650b0a4c1b7d" width="600" height="auto">  
<br />

## [로그인/로그아웃](https://next-auth.js.org/configuration/providers/oauth)
#### contextAPI 셋팅
```ts
// ./context/AuthContext.tsx

"use client";
import { SessionProvider } from "next-auth/react";

type Props = {
  children: React.ReactNode;
};

export default function AuthContext({ children }: Props) {
    // 로그인한 사용자의 상태를 가지고 있는 context
  return <SessionProvider>{children}</SessionProvider>;
}
```
```ts
// ./app/layout.tsx
...

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" className={openSans.className}>
      <body className="w-full max-w-screen-xl overflow-auto mx-auto">
        <AuthContext>
          <header className="sticky top-0 bg-white z-10 border-b">
            <Navbar />
          </header>
          <main>{children}</main>
        </AuthContext>
      </body>
    </html>
  );
}
```

#### Warrying 
- 배포전, .env.local에 설정.
- 배포시, 배포하는 환경 변수에 설정.

![image](https://github.com/MinJeung-Kim/mInstagram/assets/79193369/fb052eee-7bef-4b0e-9d59-80acac1b16e2)

#### [Strong Password Generator](https://www.strongpasswordgenerator.org/)

```local
// .env.local
...
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=Jp1MFTrvdWIY67jarXD6zv54k61S
```
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/130e1d73-9446-4033-ae05-4aac1aef9470" width="500" height="auto">   


