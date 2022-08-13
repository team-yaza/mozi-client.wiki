이 글은 MOZI에서 백그라운드 동기화를 구현할 때의 고민이 담긴 글이다.

![image](https://user-images.githubusercontent.com/63354527/184313703-baa4759c-a1d0-4332-973b-f0f81d243446.png)


백그라운드 동기화는 사용자가 안정적인 인터넷 연결 전까지 행동을 미루는 웹 API이다. 

서비스 워커를 사용하면 오프라인 환경을 위해 asset을 캐시할 수 있으며 IndexedDB를 통해 데이터 저장소로 작업할 수 있는 인터페이스를 제공한다. 
백그라운드 동기화의 개념은 사용자의 인터넷 연결이 안정적이지 않은 시나리오를 처리하는 것이다.

![image](https://user-images.githubusercontent.com/63354527/184314483-d17d917f-e2f7-46bb-9dfe-196ee50a6f66.png)
![image](https://user-images.githubusercontent.com/63354527/184314931-a5e13849-911a-439c-910d-39ea85223ea9.png)

페이지에서 작업(Ajax 호출과 같은 작업)을 수행하는 대신 동기화 이벤트를 등록한다.
```js
navigator.serviceWorker.ready.then(function(registration) {
    registration.sync.register('send-messages');
})

```

위 코드는 웹페이지에서 실행될 수 있다. 활성화된 서비스 워커의 등록 객체를 받아와 'send-messages'라는 동기화 이벤트를 등록한다.
그 후 서비스 워커에 동기화 이벤트를 수신할 sync 이벤트 리스너를 추가한다. 이 이벤트는 페이지가 아닌 서비스 워커에서 작업을 수행할 때 필요한 로직을 포함한다.

```js
self.addEventListener("sync", function (event) {
  if (event.tag === "send-messages") {
    event.waitUntil(function () {
      var sent = sendMessages()

      if (sent) {
        return Promise.resolve()
      } else {
        return Promise.reject()
      }
    })
  }
})

```

sync 이벤트 리스너에서 리젝된 프로미스를 반환하면, 브라우저는 해당 동기화 작업을 큐에 쌓아 다음 번에 다시 시도되도록 할 것이다. 다시 말해 'send-messages'라는 sync 이벤트는 사용자가 앱을 종료한 후에도 성공할 때까지 다시 시도될 것이다.

## SyncManager

동기화 이벤트와 관련된 모든 상호 작용은 SyncManager를 통해 이루어진다. SyncManager는 동기화 이벤트를 등록하고 현재 등록된 동기화 작업을 가져오는 기능을 제공하는 서비스 워커 인터페이스이다.

활성화된 서비스 워커 등록 객체를 통해 SyncManager에 접근할 수 있다. 등록 객체를 가져오는 방법은 서비스 워커에서 가져오는지, 아니면 페이지에서 직접 가져오는지에 따라 조금 달라진다.

서비스 워커 내에서는 글로벌 객체를 통해 쉽게 서비스 워커 등록 객체에 접근 가능하다.
```js
self.registration
```

서비스 워커가 관리하는 페이지에서는 navigator.serviceWorker.ready를 호출하여 현재 활성화된 서비스 워커 등록 객체에 접근할 수 있다. 함수를 호출하면 성공적으로 리졸브 될 때 서비스 워커 등록 객체를 반환하는 프로미스가 반환된다.

```js
navigator.serviceWorker.ready.then(function(registration){});
```
일단 서비스 워커 등록 객체를 가져왔다면 SyncManager를 통한 나머지 상호작용은 서비스 워커에서 하던 페이지에서 하던 상관없이 동일하다.

서비스 워커에서 'send-messages' 이벤트를 등록하기 위해서는 다음과 같은 코드를 입력한다.

```js
self.registration.sync.register('send-messages')
```

서비스 워커가 제어하는 페이지에 같은 이벤트를 등록하려면 다음과 같은 코드를 사용한다.

```js
navigator.serviceWorker.ready.then(function(registration){
    registration.sync.register('send-messages')
})
```

SyncManager는 간단한 동기화 이벤트 태그 목록을 유지한다. 이 목록에는 각각의 이벤트가 어떤 이벤트인지, 무엇을 하는지에 대한 로직은 포함되어 있지않다. 구현은 전적으로 서비스 워커의 sync 이벤트 리스너 코드에 달려있다. SyncManager가 알고 있는 것은 어떤 이벤트가 등록되었는지, 언제 호출되었는지, 어떻게 동기화 이벤트를 전달할지에 대한 것이다.

SyncManager는 다음과 같은 경우에 sync이벤트를 발생시킨다.

1. 동기화 이벤트 등록 직후
2. 사용자 상태가 오프라인에서 온라인으로 변경될 때
3. 성공적으로 완료되지 않은 동기화 이벤트가 있을 경우, 매 분마다

서비스 워커는 발송된 동기화 이벤트를 프로미스 형식으로 수신하고 처리할 수 있다. 프로미스가 리졸브 되면 SyncManager에서 해당 동기화 이벤트가 삭제된다.
프로미스가 리젝되면 다음 번 동기화 시점에 다시 시도될 수 있도록 SyncManager에 남게 된다.

## 이벤트 태그

이벤트 태그는 유일해야한다. SyncManager에 이미 존재하는 태그명으로 sync 이벤트를 등록하면 SyncManager는 이를 무시하고 중복으로 추가하지 않는다. 처음에는 이것이 제약처럼 느껴질 수 있지만 사실 SyncManager의 가장 유용한 특징 중 하나이다. 이 특징은 많은 수의 비슷한 작업을 하나의 이벤트로 그룹화하여 처리할 수 있도록 한다. 

현재 등록된 모든 이벤트 목록을 출력하려면 아래와 같이한다.

```js
self.registration
  .sync()
  .register("hello-sync")
  .then(function () {
    return self.registration.sync.getTags()
  })
  .then(function(tags) {console.log(tags)})

```


## react-query에서의 고민

react-query에는 나중에 사용할 수 있도록 queryClient 및 해당 캐시의 상태를 유지하는 기능이있다. 

react-query와 background sync기능을 공존 시키고 싶었다.

react-query는 네트워크 연결이 없는 경우 `query`와 `mutation`이 어떻게 작동해야 하는지 구분하기 위해 세가지 다른 네트워크 모드를 제공한다.
이 모드들은 `query`와 `mutation`에 대해 개별적으로 또는 기본값을 전역적으로 설정할 수 있다.

> Since React Query is most often used for data fetching in combination with data fetching libraries, the default network mode is online.


### Network Mode: online

이 모드에서는 여러분이 온라인 상태가 아니라면 `query`와 `mutation`이 실행되지 않는다.
네트워크 연결이 없이 `query`를 수행할 경우 항상 상태(`loading`, `error`, `success`)를 유지한다. 그러나 `fetchStatus`가 추가로 노출된다. 

`fetchStatus`는 아래와 같다.

- `fetching`: The `queryFn` is really executing - a request is in-flight.
- `paused`: The query is not executing - it is `paused` until you have connection again
- `idle`: The query is not fetching and not paused

`isFetching` 및 `isPaused` 플래그는 이 상태에서 파생되며 편의를 위해 노출된다.

만약 `query`가 실행중에 offline 상태가 된다면 react-query는 retry mechanism을 일시 중지한다. 일시 중지된 `query`는 네트워크에 다시 연결되면 계속 실행된다.
이것은 `refetchOnReconnect`와는 무관하다. 오히려 이것은 `refetch`가 아니고 `continue`에 가깝다.
만약 `query`가 취소된다면 `continue`되지는 않는다.

### Network Mode: always

In this mode, React Query will always fetch and ignore the online / offline state. 
This is likely the mode you want to choose if you use React Query in an environment where you don't need an active network connection for your Queries to work - e.g. if you just read from AsyncStorage, or if you just want to return Promise.resolve(5) from your queryFn.

- Queries will never be `paused` because you have no network connection.
- retries will also not pause - you Query will go to `error` state if it fails.
- `refetchOnReconnect` defaults to `false` in this mode, because reconnecting to the network is not a good indicator anymore that stale queries should be refetched. You can still turn it on if you want.

### Network Mode: offlineFirst

This mode is the middle ground between the first two options, where react-query will run the `queryFn` once, but then pause retries.
This is very handy if you have a `serviceWorker` that intercepts a request for caching like in an offline-first PWA, or if you use HTTP caching via the Cache-Control header.

In those situations, the first fetch might succeed because it comes from an offline storage / cache. However, if there is a cache miss, the network request will go out and fail, in which case this mode behaves like an `online` query - pausing retries.


### Devtools
The react-query-devtools will show queries in a `paused` state if they would be fetching, but there is no network connection.
There is also a toggle button to Mock offline behavior. Please note that this button will not actually mess with your network connection, but it will set the OnlineManager in an offline state.

### Signature

- `networkMode`: `online`, `always`, `offlineFirst`
- optional
- defaults to `online`


