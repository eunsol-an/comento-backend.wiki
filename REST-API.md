# REST란?

### REST(Representational State Transfer)의 개념

- 자원을 ‘이름’으로 구분하여 해당 자원의 ‘상태(정보)’를 주고 받는 모든 것!
- 즉 자원(Resource)의 표현(Representation)에 의한 상태 전달을 말한다.
- 구체적으로 HTTP URI(Uniform Resource Identifier)를 통해 자원(Resource)을 명시하고, HTTP Method(POST, GET, PUT, DELETE)를 통해 해당 자원에 대한 CRUD Operation을 적용하는 것을 의미한다.
- 한마디로 URI와 HTTP 메소드를 이용해 객체화된 서비스에 접근하는 것!

### REST CRUD Operation

- Create: 생성(POST)
- Read: 조회(GET)
- Update: 수정(PUT)
- delete: 삭제(DELETE)

### REST의 장점

- HTTP 프로토콜의 인프라를 그대로 사용하므로 REST API 사용을 위한 별도의 인프라를 구축할 필요가 없다.
- HTTP 표준 프로토콜에 따르는 모든 플랫폼에서 사용 가능하다.
- RestAPI 메시지가 의도하는 바를 명학하게 나타낼 수 있다.
- 여러가지 서비스 디자인에서 생길 수 있는 문제를 최소화 한다.
- 서버와 클라이언트의 역할을 명확하게 분리한다.

### REST의 단점

- 표준이 존재하지 않는다.
- 사용할 수 있는 메소드가 제한적이다.
- 구형 브라우저저가 아직 제대로 지원하지 못한다.(PUT, DELETE, pushStats)

### REST가 필요한 이유는?

- 애플리케이션 분리 및 통합
- 다양한 클라이언트의 등장
- 멀티 플랫폼에 대한 지원

# REST API란?

### REST API의 개념

- API(Application Programming Interface)란?
    - 데이터와 기능의 집합을 제공하여 서로 정보를 교환 가능 하도록 하는 것
- REST 기반으로 서비스 API를 구현한 것을 REST API라고 한다.
- 최근 OpenAPI, 마이크로 서비스 등을 제공하는 업체 대부분은 REST API를 제공한다.

### REST API 설계 규칙

- URI는 정보의 자원을 표현
    - resource는 동사보다는 명사, 대문자보다는 소문자
    - resource의 도큐먼트 이름으로는 단수 명사를 사용
    - resource의 컬렉션 이름으로는 복수 명사를 사용
    - reousrce의 스토어 이름으로는 복수 명사를 사용
        - ex) GET /Member/1 (x)  →  GET /members/1 (o)
- 자원에 대한 행위는 HTTP Method로 표현(GET, POST, PUT, DELETE)
    - URI에 HTTP Method 사용 X
        - ex) GET /members/show/1 (x)  →  GET /members/1 (o)
    - URI에 행위에 대한 동사표현 X
- 경로 부분 중 변하는 부분은 유일한 값으로 대체
    - id는 하나의 특정 resource를 나타내는 고유 값

![image](https://user-images.githubusercontent.com/87196958/202717656-c12bb9d0-c947-4b0b-8a8e-78912babe0c0.png)

# RESTful이란?

- RESTful은 REST의 비공식적 구현 가이드이다.
- ‘REST API’를 제공하는 웹 서비스를 ‘RESTful’하다고 할 수 있다.
- 이해하기 쉽고 사용하기 쉬운 REST API를 만드는 것이 목적이다.
- CRUD 기능을 모두 POST로만 처리한다던가, route에 resource, id 외의 정보가 들어가는 경우는 RESTful 하지 못한 경우라고 볼 수 있다.