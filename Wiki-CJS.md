# 코드 백업
## 리엑트 hook(useState사용),onchange이벤트 사용

```javascript
import { useState } from 'react';
//import './App.css';
import styled from 'styled-components';

### useState사용
function Text(){
  const [text, setText]=useState(null);;
### onchange이벤트사용
  const handlechange=(e)=>{
    setText(e.target.value);
  }
  return(
    <div className={styles.superMain}> 
    <h1 className={styles.main}>디지철 철판</h1>
    <textarea value={text} 
    ></textarea>
     <textarea placeholder='값을 입력하시오'  value={text}
     onChange={handlechange}></textarea>
    </div>
  )
}
export default Text;
```