### 관계형 데이터 베이스
Oracle
MSSql  
: Transaction 처리
: 동시성 - 같은 시간에 모든 사용자가 같은 값을 조회할 수 있어야 한다.

NoSQL
1. 데이터를 빨리 저장하고
2. 데이터를 분리할 수 있게

RDBMS : 하나의 데이터베이스안에 모든 레코드를 넣는다.

MongoDB : 데이터를 나눠서 여러대 분리 저장    
          서버 추가 삭제가 자유롭다.
MongoDB는 Join을 하지 않고 Document 형식으로 저장(레코드 하나에 연관 데이터 모두 저장)

Hbase 
- key랑 value중복(MAP)/맵 중첩
- 테이블 형식이 자유로와 레코드 형식이 없다.
- 분산 형식(줄, 칸으로 나눌 수 있다.)
- 스케일 업/ 아웃

** zookeeper error 발생. 메모리 부족으로 zookeeper 다운되어 서버재부팅

* 테이블 생성 
```
create 'table_name', 'column family 1', 'column family 2'
테이블 이름 + 몇 개의 칸으로 나눌 것인가 'column family'
```

```
hbase shell

#테이블 생성
create 'test', 'cf1','cf2'
#테이블 정보 조회
list 'test'

#레코드 삽입
put 'test', 'row1', 'cf1:a', 'value1'
put 'test', 'row1','cf1:b', 'value2'

put 'test', 'row3', 'cf1:a', 'value3'
put 'test', 'row3','cf1:b', 'value4'
put 'test', 'row3','cf2:c', 'value5'

#테이블 레코드 조회
scan 'test'

#레코드 삽입
put 'test', 'row1','cf1:b', 'value6'

#테이블 레코드 조회
scan 'test'
#테이블 cf1:a 컬럼 cf2:c 컬럼 조회
scan 'test', {COLUMNS => ['cf1:a', 'cf2:c']}

#test 테이블의 레코드의 수 조회
count 'test'

#row1 레코드 조회
get 'test', 'row1'

#row1의 cf1:a 삭제
delete 'test','row1','cf1:a'
#test 테이블 조회
scan 'test'
#테이블 삭제 준비
disable 'test'
#테이블 삭제
drop 'test'

exit
```
