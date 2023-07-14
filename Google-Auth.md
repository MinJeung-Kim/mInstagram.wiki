## [next-auth.js](https://next-auth.js.org/configuration/initialization#route-handlers-app)
- v13 이상
```bash
npm install next-auth
```

```ts
// /app/api/auth/[...nextauth]/route.ts

import NextAuth from "next-auth"

const handler = NextAuth({
  ...
})

export { handler as GET, handler as POST }
```