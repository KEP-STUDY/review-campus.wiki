1. RelayEnvironment 생성  
Relay는 하나의 endpoint에 post method를 호출하여 통신한다. 따라서 다음과 같이 RelayEnvironment를 구성한다.

```ts
async function fetchGraphQL(params: RequestParameters, variables: Variables) {
  const response = await fetch(__RELAY_API_ENDPOINT__, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      query: params.text,
      variables,
    }),
  })

  return await response.json()
}

export default new Environment({
  network: Network.create(fetchGraphQL), // GrpahQL 서버 통신이 가능하도록 해준다.
  store: new Store(new RecordSource()),  // 캐싱을 위한 스토어
})
```
