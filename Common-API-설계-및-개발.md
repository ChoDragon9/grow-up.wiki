## 레이어 아키텍처
- 토스트 기능에 의존 필요

![Common API Design-Layer Architecture](https://user-images.githubusercontent.com/17817719/88502713-53a82400-d00a-11ea-99ad-72f4bde8b9f8.png)



## 공통 Api Workflow
- 백엔드 API 서버에서 항상 HTTP Status Code를 200으로 내려줌
- 만약에 HTTP Status Code가 200이 아닐 경우 백엔드 API 서비스 문제 발생임으로 **에러 페이지** 이동

![Common API Design-Common Api Workflow](https://user-images.githubusercontent.com/17817719/88502715-54d95100-d00a-11ea-9a94-64173ef30c1e.png)

## 공통 Api 사용측 Workflow
- Promise 기반으로 성공/실패 유무 판단

![Common API Design-Common Api Consumer Workflow](https://user-images.githubusercontent.com/17817719/88502716-5571e780-d00a-11ea-8345-39d12274c4b4.png)

## Common Api 샘플 코드
```ts
export default function ({ $axios, redirect }, inject) {
  // Create a custom axios instance
  const api = $axios.create({
    headers: {
      common: {
        Accept: 'text/plain, */*'
      }
    }
  })

  // Set baseURL to something different
  api.setBaseURL('https://my_api.com')

  $axios.onError(() => {
    redirect('/error')
  })

  // Inject to context as $commonApi
  inject('commonApi', {
    get: (url, options) => {},
    post: (url, options) => {},
    delete: (url, options) => {},
    put: (url, options) => {}
  })
}
```

## Store Action 코드
```ts
export const actions = {
  fetchData () {
    this.$commonApi
      .get(url, options)
      .then(() => console.log('Done'))
      .catch(() => console.error('Error'))
  }
}
```

## 변경 사항 대응