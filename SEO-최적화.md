## SEO 최적화
### layout
- default : 기본 title
- template : 하위 childer에서 지정한 title 

```ts
// ./app/layout.tsx

...

export const metadata: Metadata = {
  title: { 
    default: "mInstagram", 
    template: "mInstagram | %s",
  },
  description: "mInstagram Photos",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    ...
  );
}
```