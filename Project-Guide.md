***시간이 한정적이기 때문에 시맨틱에는 덜 집중하더라도, 문법은 틀리지 않도록 수시로 검사합니다.***

## 기본 환경

### 이미지 네이밍 규칙

이미지 이름은 `의미_영역_상태` 순서로 조합한다.

- 담당하는 파트를 `영역`에 필수로 추가합니다.
- 상태의 변환이 없는 이미지의 경우에는 `상태`를 생략합니다.

잘못된 예 | 올바른 예 | 설명
-- | -- | --
liveShow | liveShow_header | 의미_영역 을 포함하여 작성한다.
btn_f.png | btnLion_footer.png | 영역을 축약하지 않는다.
btnSearch_header_h.png | btnSearch_header_hover.png | 상태를 축약하지 않는다.
1btn_search.gif | btn_search1.gif | 숫자로 시작하지 않는다.

### 경로

- **`npm start`로 서버를 열게 되면 `index.html`이 기본으로 열리게 됩니다.**
    
    **이때, 다른 페이지로 이동하고 싶은 경우에는 `/pages/파일명`을 서버 주소 뒤에 추가합니다.**
    

> `index.html`의 위치를 기준으로 `root` 경로가 잡힙니다.<br>
`index.html`이 `client` 폴더 내에 있기 때문에 `client` 폴더부터 찾아간다고 생각하면 됩니다.

***위와 같은 이유로, 이미지를 불러올 때의 경로에도 `/client`는 포함시키게 되면 불러올 수 없습니다.***

<br>

## Tailwind CSS

### 환경

- **`npm start`로 구동하여야 `tailwind css`의 `comfile`을 바로 확인할 수 있습니다.**

> 컴퓨터 환경에 따라 다르겠지만, `css` 적용에 조금 딜레이가 있기도 합니다.
> 

### 사용법

- **`tailwind css`로 숨김텍스트를 만들기**

```html
<div class= "sr-only"></div>
```

- **`tailwind css`에서 없는 속성 값 주기**
    
    `value`를 넣는 자리에 `[ ]` 안에 `value`를 넣으면 됩니다.
    

```html
<div class= "text-[원하는px]"></div>  // font size 예시
```

- **`tailwind.config.js`에 있는 `extend` 사용하기**

```html
<div class= "-text--lion-black"></div>  // colors
<div class= "-text--lion-heading-medium"></div> // fontSize
```