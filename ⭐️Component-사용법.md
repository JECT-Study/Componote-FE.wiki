`src/components` 내의 component들에 대한 설명입니다.

## Badge
### Badge
- [Badge 컴포넌트 document 보기](https://www.figma.com/design/DYKX0B40H5ZVViUtva7HPa/%F0%9F%92%A0%EC%BB%B4%ED%8F%AC%EB%85%B8%ED%8A%B8-%EB%94%94%EC%9E%90%EC%9D%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C?node-id=7203-625393&t=vWFc8J72otrnhpSB-4)
- `Props`
  ```ts
  variant : "dot" | "new" | "count";
  text? : string;
  ```
- 사용 예시
  ```tsx
  <Badge variant="dot" />
  <Badge variant="new" />
  <Badge variant="count" text="1" />
  ```
