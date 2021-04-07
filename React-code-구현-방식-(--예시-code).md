# React component Atoms 단위로 사용하기

atoms단위의 button을 molecules단위에서 사용하기 + click 이벤트 

`Smallbutton.jsx`

```js
import React from "react";

const Button = ({ children, ...props }) => (
  <SmallButton {...props}>{children}</SmallButton>
);

export default Button;
```

`Title.jsx`
```js
import SmallButton from "../atoms/Buttons/SmallButton";

const Title = () => {

  const clickHandler = () => {
    console.log("success");
  }

  return (
    <Div>
      <SmallButton onClick={clickHandler} >버튼</SmallButton>
    </Div>
  );
};

export default Title;
```
```js
<SmallButton onClick={clickHandler} >버튼</SmallButton>
<SmallButton {...props}>{children}</SmallButton>
```
부모와 자식을 비교하면 
SmallButton의 ...props  = onCLick
SmallButton의 propsChildren = 버튼
이와 같이 react의 props 속성을 가져와 사용하게 된다.
