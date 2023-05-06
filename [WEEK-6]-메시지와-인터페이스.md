# 1. 온라인에서 논란이 있는 거

## 비즈니스 로직은 domain에 있어야 하는 가 service에 있어야 하는가

- 스프링과 스프링 부트가 다른가?
    - 스프링 : service
        - controller + service + dao밖에 없었음
    - 스프링부트 : domain 에 로직, service 도메인 제어
        - mvc 개념이 도입되고 만들다보니 세분화 되었음
        - Service가 커지는걸 방지하기 위해.

## `article` 이 `user`를 어떻게 알게 할 것인가?

- DDD ??
- DTO??

## Entity↔DTO service에서? controller에서??

[[The DTO Pattern (Data Transfer Object) | Baeldung](https://www.baeldung.com/java-dto-pattern)](https://www.baeldung.com/java-dto-pattern)

- controller에서 했을 때 좋은점
    - 필드가 바뀌어도 비즈니스 로직을 건들일이 없다.
    - 의존성이 1번으로 끝남. service까지 들어가면 의존성이 2가 되어버림.
    - 뭔가 하나 바뀌어야 한다그럼 둘다 바뀌어야함

## 로그인 컨트롤러 - 유저 컨트롤러

- 회원가입 기능, 로그인 기능 - 같은 Controller에 있나요? 따로 분리했나요?
    - 로그인 컨트롤러를 따로 만들면 UserService를 참조하게 된다.

## Domain별로 패키지를 나누는 거

- 기준 == 그 패키지만 뺐을 때도 돌아가는가?
- 최고로 좋은 패키지 분리는 모듈화가 잘 되어있는가이다.
- 패키지 의존성 낮추는 게 좋다
- 궁금증) User 패키지 안에 Login 패키지를 두는건 어떤가요??

## DTO - Entity (순환참조? 역참조?)

- 고급 객체 : 더 중요한, 더 건들이면 안되는? Entity > DTO
    - 일방향으로 의존한다면 누가 누구한테 의존해야한다?
    - DTO가 Entity에게 의존해야 하지 않나?
- 혹은 Mapper를 사용한다면 - mapper 비용을 고려할 것

# 학습에 대한 고민거리가 있는지?

- 공부하는 방법
    - raw 한 부분을 해야하나?
    - 우직하게 공부해야하나
    - 기준을 잘 잡자
- 진로를 어떻게 잡아야 할까
    - 대기업? / 작은 회사??
        - 깊게 파보는 것 / 자유롭게 다해볼 수 있다.
    - 성향에 맞게 선택해보자
- 취업을 하려면 어떻게 해야할까?
    - 일단은 빠르게 + 보여지는 것을 해서 취업을 하는게 나을까
    - 개인프로젝트 / 팀프로젝트??
    - 리드미를 잘 쓰자 [[바이블](https://github.com/jinny-l/be-java-cafe-max)](https://github.com/jinny-l/be-java-cafe-max)
        
        [https://github.com/jinny-l/be-java-cafe-max](https://github.com/jinny-l/be-java-cafe-max)
        
# 발표
- 발표자 : 이린
- 발표 주제 : DDD와 객체지향에 대해