# Style-component 적용하기

style-component 설치
```
$ npm i styled-components
```

예시 code
`Image.jsx`
```js
import React from 'react';
import styled from "styled-components"

const StyledImage = styled.img`
    width:${props => props.W};   
`;

const Image = props => (
    <StyledImage src={props.src} W={props.W}/>
);

export default Image;
```
`Title.js`
```js
import React from "react";
import SmallButton from "../atoms/Buttons/SmallButton";
import hamburgerBtn from "../../images/hamburgerButtonIcon.png"
import Image from "../atoms/Image";
const Title = () => {

  const clickHandler = () => {
    console.log("success");
  }

  return (
    <Div>
      <Span>To do List</Span>
      <SmallButton onClick={clickHandler} >
        <Image src={hamburgerBtn} W="10px" />
      </SmallButton>
    </Div>
  );
};
```
SmallButton에 hamburgerBtn 이미지 넣기 
이미지 크기 조정하기 

### 주의할 점
*  직접 만든 Component는 `대문자`
*  예약문자는 prop속성값이나 Component이름으로 만들지 않기 (ex `width`...)