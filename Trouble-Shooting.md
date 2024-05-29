### mysql과 mariadb 어떤걸 선택할까

mariaDB가 이것저것 추가된 기능이 많고 커넥션 풀 또한 20만개 이상을 유지할 수 있어 더 좋다고 한다.

커넥션 풀 부분에서 고민을 많이 하긴 했다.

만약 서비스가 정말정말 많이 커져서 풀을 많이 유지하게 된다면 문제가 생길 수 있으니..

하지만 스프링 공식 가이드 예제에 mariaDB는 없고,

ORM인 JPA를 사용할 것이라 내부에서 최적화가 다 되는데다 SQL을 직접 사용할 일이 적을 것 같았다.

그래서 mysql로 정했다.

근데 사실 거의 하나 인 것 같다.
brew로 mariadb를 설치 했었는데 fork 했기 때문인가 mysql도 같이 설치된다.

mariaDB 에서 만든 데이터베이스가 mysql에도 있다. 파일 경로가 같았다.

mariaDB로 서버를 스타트 하면 mysqld_safe가 실행된다.

gradle implementation 설정에 따라 어떤걸 사용할 지 선택할 수 있는걸까?

이 부분에 대해서 좀 더 공부해보면 좋을 것 같다.

###  디비 설정하면서 생겼던 이슈
application.properties 설정 중 오류가 발생했다.

```
Caused by: org.hibernate.HibernateException: Unable to determine Dialect without JDBC metadata (please set
 'jakarta.persistence.jdbc.url' for common cases or 'hibernate.dialect' when a custom Dialect implementation must be provided)
```
이런 오류가 있었는데 스프링 부트 컨테이너가 MySQL Dialect 설정을 못찾아서 생긴 이슈라고 한다.
spring.jpa.properties.hibernate.dialect= org.hibernate.dialect.MySQLDialect

application.properties에 해당 코드를 넣어주어 해결했다.

하지만 찍히는 로그를 보면

```
 HHH90000025: MySQLDialect does not need to be specified explicitly using 'hibernate.dialect' 
(remove the property setting and it will be selected by default)
```
이런 로그가 찍혀있는데 해당 dialect를 명시해줄 필요가 없다고 한다.