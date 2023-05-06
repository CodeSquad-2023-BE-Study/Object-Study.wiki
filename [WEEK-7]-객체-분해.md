# 6~7장 이야기

## 하향식 프로그래밍 관련

- 기능을 추가할 때 어떤 식으로 하고 계셨는지?
    - view 부터 하향식으로
    - 도메인부터 만들기
    - 절차적으로 메서드를 만들기
- 설계된 기능을 구현할 때와는 달리 기능을 추가할 때가 문제
    - 너무 클래스가 비대해진다.
    - 이린 : 120줄 정도가 기준으로 클래스를 분리한다.
    - 감자 : 기능이 추가 되는데 필드가 너무 많아지면 안되는 것 같다.
        - 단일책임원칙은 상대적으로 쉬우므로 그것을 생각해서 많이 한다. `public` 메서드 중에 쌩뚱맞게 들어간 메서드가 있는지 맥락을 고려한다. 최대한 메서드 위주로 생각하려 노력한다.
    - 클래스 응집도를 판단하는 방법 object chapter5
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6809aa2d-93ae-456b-be81-e86fe0d91bc3/Untitled.png)
        
    - 도메인의 멤버가 많을 때 어떻게 하는가?
        - wrapping을 하는 식으로 줄인다.
        - 5-6 개정도 괜찮지 않나???
- 메서드 이름
    - `getter`로 데이터를 가져올 때 메서드 이름

# 발표

[[[Spring] DTO는 어디서, 어떻게 변환해야 할까?](https://velog.io/@jinny-l/Spring-DTO%EB%8A%94-%EC%96%B4%EB%94%94%EC%84%9C-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%B3%80%ED%99%98%ED%95%B4%EC%95%BC-%ED%95%A0%EA%B9%8C)](https://velog.io/@jinny-l/Spring-DTO는-어디서-어떻게-변환해야-할까)

# 더 생각해볼 문제

- 인터페이스를 왜 써야할까?
    - 구현체를 바꾸기 쉬움
        - 기능을 강제할 수 있음
    - 테스트가 용이함
    - 새로운 클래스를 만들때 인터페이스가 없으면 좀 지저분해진다.
- `Autowired` retentions 이 runtime으로 되어있음.
    - 공백 생성자를 만든 후 `setter`로 생성함. → 컴파일 단계때 잡을 수 없음
    - 반면 생성자 주입방법을 선택하면 컴파일 단계에서 잡을 수 있음
        - `stack over flow`
- `controller` 가 아닌 `service`에서 엔티티를 변환했을 때 문제점
    - 순환 참조가 일어난다.

[[Layered Architecture | Learn the Benefits of the Layered Architecture](https://www.educba.com/layered-architecture/)](https://www.educba.com/layered-architecture/)