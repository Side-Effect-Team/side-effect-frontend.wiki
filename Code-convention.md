## 컴포넌트 작성
- `함수 선언문`을 사용 : export default를 함수 선언과 동시에 사용하여 더욱 편리함
- 예시
```tsx
// Header.tsx
export default function Header() {
  const [state, setState] = useState();
  // ...
}

```

## 함수 작성
- `화살표 함수(함수 표현식)`를 사용
- 예시
```ts
const mediaQuery = (size: number) => {
  return size;
}
```