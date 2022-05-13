### 참고

[https://jojoldu.tistory.com/528](https://jojoldu.tistory.com/528)

### 일반적인 쿼리 방식

```java
SELECT *
FROM items
WHERE 조건문
ORDER BY id DESC
OFFSET 페이지번호
LIMIT 페이지사이즈
```

### 한계

오프셋 적용을 위해 조회한 결과를 처음부터 페이지 단위로 커서를 옮겨야 한다.

![image](https://user-images.githubusercontent.com/25299428/168213112-9563c672-e8f0-410f-b85e-ca9fb87bc5ad.png)


따라서 인덱스의 이점을 활용할 수 없는 구조이다.

### 어떻게 개선할 수 있는가?

**PK를 인덱스로 잡는다면**, 조회 시작부분을 인덱스로 빠르게 스캔 가능하기 때문에, 조건문에 마지막으로 조회한 PK보다 작은 결과를 조회하도록 한다.

```java
SELECT *
FROM items
WHERE 조건문 + 마지막으로 조회한 ID보다 작은것 //ID로 인덱스를 태울 수 있다.
ORDER BY id DESC
LIMIT 페이지 사이즈
```