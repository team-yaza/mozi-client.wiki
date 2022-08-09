서비스 워커를 효과적으로 사용하려면 캐싱 전략을 잘 선택하는 것이 중요하다. 
캐싱 전략을 세우려면 Cache 인터페이스에 대한 이해가 필요하다.

캐싱 전략은 서비스 워커의 `fetch` 이벤트와 `Cache` 인터페이스 간의 상호 작용이다. 예를 들어 정적 요소에 대한 요청을 문서와 다르게 처리하는 것이 바람직할 수 있으며 이는 캐싱 전략이 구성되는 방식에 영향을 미친다. 

## Cache interface vs HTTP Cache

Cache 인터페이스와 HTTP Cache는 관련이 없다.

- The Cache interface is a caching mechanism entirely separate from the HTTP cache.
- Whatever [Cache-Control](https://developer.mozilla.org/docs/Web/HTTP/Headers/Cache-Control) configuration you use to influence the HTTP cache has no influence on what assets get stored in the Cache interface.

