## [Debounce & Throttling](https://redd.one/blog/debounce-vs-throttle)
- Keyword를 타이핑 하는 순간 마다, 삭제하는 순간마다 SWR이 계속 네트워크 요청하는 문제 발생.
- 사용자 fronend 네트워크 용량을 많이 잡아먹음.
- 과부하가 여러군데 걸릴 위험이 높음.
<img src="https://github.com/MinJeung-Kim/mInstagram/assets/79193369/95f81438-6b8d-484c-96cd-87f570f04578" width="600" height="auto"> 

### Debounce
- 이벤트가 빈번히 발생하는 곳에서 Debouncing이 필요.
- 이벤트가 발생하고 있을때는 처리하지 않고 이벤트가 끝나면 설정한 시간이후에 이벤트 처리.

### Throttling
- 일정한 간격으로 끊어서 이벤트 처리.
