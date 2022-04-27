## Button onClick 후 다른 페이지로 넘어가기 
 방법 1. `useNavigate()` 사용
   ```javascript 
      import {useNavigate} from "react-router-dom" //를 통해 import
      let navigate = useNavigate(); // 함수 선언
      const handleClick = () =>{
           navigate("/home");
       }
```

## Button onClick 후 다른 페이지로 넘어가기 
 방법 2. `Link()` 사용
   ```javascript 
import {  BrowserRouter as Router, Switch, Route} from "react-router-dom";
      import {Link} from "react-router-dom"; //를 통해 import
      function App() {
  return (
  <Router>
    <Switch>
      <Route path="/login">
    </Route>
      <Route path="/">
        <Home />
      </Route>   
    </Switch>
  </Router>); // Router, Swithch, Route를 통해 화면 전환 
              // 주의 할점! 메인 화면인 /이 먼저 배치되면 스위치가 처음에 걸려서 다음 페이지로 안넘어감 따라서 path = '/'는 마지막에 배치할 것
}
```

