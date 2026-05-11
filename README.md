# IntersectionObserver
IntersectionObserver 샘플 코드

## IntersectionObservar 기본 사용 법

```js
// Observer init
const observer = initObserver();
const listItems = document.querySelectorAll('.list-item'); //등록할 요소를 모두 불러옴
if (listItems) {
  listItems.forEach((el) => {
    observer.observe(el); //관찰할 요소 등록
  });
}
```

```js
function initObserver() {
  const observer = new IntersectionObserver(
    (entries) => {
      //동록된 요소
      entries.forEach((entry) => {
        const target = entry.target;
        if (entry.isIntersecting) {
          //화면에 보여지고 있을 때 실행할 코드
          target.classList.add('visible');
        } else {
          //보여지고 있지 않을 떄 실행할 코드
          target.classList.add('visible');
        }
      });
    },
    {
      threshold: 0, // 겹침 정도 (1: 전체보임 / : 기본 - 조금이라도 보이면 실행)
    },
  );

  return observer;
}
```

## Polling에 활용 법

```js
async functio callPollingApi(){
    const data = await getPollingApiData();
    /*
    * 데이터 바인딩 코드
    */
}
async function getPollingApiData() {
  try {
    //현재 보여지고 있는 item 리스트의 index ID를 불러오기
    let visibleItems = [];
    document.querySelectorAll('.listitem.visible').forEach((item) => {
      visibleItems.push(item.getAttribute('data-no'));
    });

   if(visivleItems.length < 1>) return;

    //파라미로 넘길 queryString 생성
    const params = {
      ...typeParam,
      items: encodeURI(visibleLots),
    };
    const paramString = '?' + window.Qs.stringify(params);
    //GET API 호출
    const rs = await axios.get('{호출할API}' + paramString);
    return rs.data.data;
  } catch (error) {
    clearInterval(interval); //오류시 clearInterval
    console.error(error);
  }
}
```

```js
let interval;
window.onload = () ={
   //페이지 로드시 setInterval
    interval = setInterval(await callPollingApi, 1000);
}
```
