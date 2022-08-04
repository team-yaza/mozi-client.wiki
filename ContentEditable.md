MOZI에서 Todo의 Title이나 Description같은 요소를 수정할 때 input으로 할 것인가 div 태그의 content-editable이라는 속성을 사용할 것인가 고민이 있었다.

우선 content-editable은 HTML요소를 수정 가능하게 만들어주는 속성이다. 

예를 들어 div에 content-editable 속성을 true로 설정하면 div 요소도 input처럼 입력을 할 수 있게 된다. (노션 페이지 내부 하나의 블록)
content-editable을 사용하는 이유는 웹 에디터를 쉽게 만들기 위함이다. content-editable을 사용하면 브라우저가 자체적으로 클립보드, 드래그&드롭, 실행 취소, 서식과 같은 기능을 전부 제공해준다.

또한 특정 내용을 편집모드로 수정하기 쉽다는 장점이 있다. 
편집 모드 변경시 input이나 textarea로 수정할 필요가 없이 content-editable 속성만 추가해줘도 편집 모드로 변경할 수 있다. 
때문에 div를 input으로 바꿨을 때 발생할 수 있는 스타일 변경을 신경쓰지 않아도 되어 편리하다.

content-editable은 React에서 사용할 때 꽤나 문제가 많다. input과 동작 방식이 다르기 때문이다.

![image](https://user-images.githubusercontent.com/63354527/182744938-00ea8d33-1fa4-452a-bc95-94c66d6acc0e.png)

먼저 입력시 change event가 아니라 input event가 동작한다. 또한 input이 아니기 때문에 value 값이 없다. 이 때문에 제어 컴포넌트처럼 리액트가 DOM을 제어할 수 없다. 

따라서 비제어 컴포넌트 방식으로 contentEditable을 관리해줘야한다.

```ts
export const useContentEditable = (initialContent: string) => {
  const $contentEditable = useRef<HTMLDivElement | null>(null);
  const [content, _setContent] = useState(initialContent);
 
  const onInput = (event: ChangeEvent<HTMLDivElement>) => {
    _setContent(event.target.innerText);
  };
 
  const setContent = (newContent: string) => {
    if ($contentEditable.current) {
      $contentEditable.current.innerText = newContent;
      _setContent(newContent);
    }
  };
 
  useEffect(() => {
    setContent(initialContent);
  }, []);
 
  return { content, setContent, onInput, $contentEditable };
};
```

