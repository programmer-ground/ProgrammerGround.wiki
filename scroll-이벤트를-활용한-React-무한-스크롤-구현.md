한 파일 내에서 axios로부터 받은 무한 스크롤을 구현하였습니다.

먼저 저는 상태를 지정하기 위해서 2가지 변수를 지정하였습니다.

1. result는 현재 렌더링되는 playground 리스트를 의미합니다.
2. item은 처음에 axios를 통해서 모든 데이터를 담을 변수입니다.

```javascript
     const [result, setResult] = useState<any[] | any>([]);
     const [item, setItem] = useState<any[] | any>([]);
```

3. fetchMoreData는 스크롤할 경우 추가적으로 데이터를 받아오는 함수입니다.

```javascript
     const fetchMoreData = async () => {
     setResult(result.concat(item.slice(0, 15)));
     setItem(item.slice(15));
    };
```

4. infiniteScroll

clientHeight : 사용자가 지금 보는 높이
scrollTop : 사용자가 보는 페이지와 최상단과의 차이
scrollHeight : 화면의 높이값

즉 화면의 높이값 <= clientHeight + scrollTop이 성립하는 경우에 데이터를 추가한 후 렌더링을 해줍니다. 

저의 경우는 페이지 전체에 적용되어야 하기 떄문에 전역 객체에 이벤트를 등록해주었습니다.

```javascript
 window.addEventListener('scroll', infiniteScroll, true);
```

