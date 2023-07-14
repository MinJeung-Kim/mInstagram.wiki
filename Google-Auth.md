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