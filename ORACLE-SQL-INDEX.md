# Oracle Sql Index이론
### 10g로 시작하는 오라클 245P부터 정리

* 인덱스란 무엇인가?

> 도서관에서 책을 찾기위해 제공하는 목록을 데이터 베이스에서말하는 인덱스에 비유할 수 있다.

* 어떻게 구성되어 있는가?
> 오라클에서는 _ROWID_와 해당 칼럼의 값의 집합으로 이루어진다.
* ROWID란 무엇인가?
> 디스크에 저장된 행의 물리적 위치> 를 나타내는 정보이며, 모든 행은 ROWID를 가지고 있다.

```sql
SQL> SELECT rowid, employee_id, last_name FROM employees; (실행해보자)
```