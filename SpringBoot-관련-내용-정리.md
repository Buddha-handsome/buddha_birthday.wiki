## SpringBoot (properties vs yaml)
<details>
<summary>  ### YAML이란</summary>
 - XML, C, 파이썬, 펄, RFC2822에서 정의된 e-mail 양식에서 개념을 얻어 만들어진 '사람이 쉽게 읽을 수 있는' 데이터 직렬화 양식.

 - YAML은 모든 데이터를 리스트, 해쉬, 스칼라 데이터의 조합으로 적절히 표현할 수 있다는 믿음을 가지고 만들어졌다.
문법은 상대적으로 이해하기 쉽고, 가독성이 좋도록 디자인되었으며, 고급 컴퓨터 언어에 적합하다.
또한 들여쓰기 및 XML의 특수기호를 사용하기 때문에, XML과 거의 비슷하다.

### 사용방법 
 계층구조로 표현하여 가독성이 좋다. 불필요한 소스의 중복도 제거할 수 있다. 

 리스트 표현 : 여러 줄에 쓸때에는 하이픈으로 시작하는 한 줄에 하나의 요소를 표현한다. 

한줄에 모아쓸때에는 대괄호를 이용하여 쉼표로 각 요소를 구분한다.

ex) properties 
```
my.servers[0]=dev.example.com 
my.servers[1]=another.example.com
```

ex) yaml(여러줄 표현)
```
my: 
 servers: 
  - dev.example.com 
  - another.example.com
```

### 단점
 - @PropertySource 어노테이션으로 프로퍼티 값을 불러 올 수 없다.
 - 해당 어노테이션을 사용 하려면 프로퍼티 파일을 사용해야된다.


출처: https://goddaehee.tistory.com/213 [갓대희의 작은공간]
</details>