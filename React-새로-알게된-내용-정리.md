## Button onClick 후 다른 페이지로 넘어가기 
 방법 1. `useNavigate()` 사용
   ```javascript 
      import {useNavigate} from "react-router-dom" //를 통해 import
      let navigate = useNavigate(); // 함수 선언
      const handleClick = () =>{
           navigate("/home");
       }
```




