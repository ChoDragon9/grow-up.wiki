> 참고자료: [분기를 작성하는 방법 n가지](https://chodragon9.github.io/blog/branch-n-case/)

> 발표 자료
> - [분기를 작성하는 방법 n가지 발표 MD](분기를-작성하는-방법-n가지---발표-MD)
> - [분기를 작성하는 방법 n가지.pdf](https://github.com/ChoDragon9/grow-up/files/7111943/n.pdf)


> 진척도
> - [x] 자료 수집
> - [x] 발표 스크립트 정리
> - [ ] ~~발표 자료 내에 사용할 이미지 수집~~
> - [ ] 발표 자료 만들기
> - [ ] 발표 연습

안녕하세요. 플랫폼FE파트 피터입니다.
이번에 제가 준비한 주제는 분기를 작성하는 방법 n가지입니다.
이해하기 쉬운 코드를 고민하는 것 일한으로 분기를 좀 더 이해하기 쉽도록 작성하기 위해 고민했었던 부분으로 짧게 준비해봤습니다.
바로 발표를 시작하겠습니다.

---
순서는 다음과 같습니다.

1. 문(statement)으로 분기 작성
1. 식(expression)으로 분기 작성
1. 결론

---

우선 첫 번째로 문으로 분기 작성입니다.

문으로 분기를 작성하는 방법은 switch문 그리고 if문으로 크게 두 가지를 사용하고 있습니다.

---

우선 switch문을 사용하는 경우는 하나의 조건식을 다수 케이스로 분기하고 싶을 때, 그리고 판단을 연쇄적으로 하고 싶을 때 사용합니다.

```
// 하나의 조건식을 다수 케이스로 분기하고 싶을 때
switch (<조건식>) {
  case <케이스1>: return <value1>
  case <케이스2>: return <value2>
  case <케이스N>: return <valueN>
}

// 판단을 연쇄적으로 하고 싶을 때
switch (true) {
  case <판단1>: return <value1>
  case <판단2>: return <value2>
  case <판단N>: return <valueN>
}
```

---

우선 하나의 조건식을 다수 케이스로 분기하는 코드 예시입니다.

`foo` 함수의 인자로 `num`이 전달됩니다. `num` 값에 따라 다른 반환값을 가지고 있습니다.

```js
const foo = num => {
  switch (num) {
    case 0: return 'A'
    case 1: return 'BB'
    case 2: return 'CCC'
  }
}

foo(0) // A
foo(1) // BB
foo(2) // CCC
```

---

다음으로 판단을 연쇄적으로 하고 싶을 때 코드 예시입니다.
이 형태는 조건식이 참이 되지 않을 때 연쇄적으로 다른 조건식으로 넘어갑니다.
이 형태는 장점은 조건식과 반환문이 동일 선상으로 코드를 기술있는 것입니다.

```js
switch (true) {
  case isObject(char):
    return '{}'
  case isArray(char):
    return '[]'
  case isBoolean(char):
    return 'boolean'
  case isNull(char):
    return 'null'
  default:
    return ''
}
```

---

if 문은 옵셔널하게 처리하는 경우에 자주 사용됩니다. if 문을 여러개 사용할 경우 else if를 사용하기도 하지만 제 주관적인 판단으로는 else if를 사용하는 것 보다, if 문이 좀 더 가독성을 높일 수 있다고 생각합니다.

```js
// else if
const foo = num => {
  if (num === 0) {
    return 'A'
  } else if (num === 1) {
    return 'BB'
  } else if (num === 2) {
    return 'CCC'
  }
}

// if
const foo = num => {
  if (num === 0) {
    return 'A'
  }
  if (num === 1) {
    return 'BB'
  }
  if (num === 2) {
    return 'CCC'
  }
}
```

---

두번째 순서로 식으로 분기 작성입니다.

식으로 분기를 작성하는 방법은 리터럴과 삼항연산자로 두 가지가 있습니다.

---

우선 리터럴은 분기를 제거하기 위해 분기 만큼 데이터를 확보 가능할 때 사용합니다.
분기가 많을 수록 코드의 가독성은 저하되고 그만큼 코드를 해석하는 시간이 늘어나게 됩니다.
그래서 분기를 제거하는 방법중에 하나로 리터럴을 사용합니다.

```
{
  <케이스1>: <value1>
  <케이스2>: <value2>
  <케이스N>: <valueN>
}
```

---

리터럴을 사용하면 switch를 쉽게 대체할 수 있습니다.

switch로 작성한 코드를 리터럴로 대체한 예제입니다.

```js
const foo = num => {
  switch (num) {
    case 0: return 'A'
    case 1: return 'BB'
    case 2: return 'CCC'
  }
}

// 리터럴
const EXAMPLE = {
  0: 'A',
  1: 'BB',
  2: 'CCC'
}

const foo = num => EXAMPLE[num]

foo(0) // A
foo(1) // BB
foo(2) // CCC
```

---

다음으로 삼항연산자는 참과 거짓의 평가를 강제할 때 사용합니다.
지금까지 소개된 코드들은 특정 분기에 대한 처리는 가능하지만 예상되는 분기 이외 케이스는 강제하지 않고 있습니다.

삼항연산자과 다른 문법들의 차이점은 분기 이외 케이스를 작성하도록 강제하는 것이라고 생각합니다.

---

방금 설명했던 switch 문, if 문, 리터럴을 분기 이외 케이스를 작성하도록 강제하지 않습니다.

```js
// switch
const foo = num => {
  switch (num) {
    case 0: return 'A'
    case 1: return 'BB'
    case 2: return 'CCC'
    // default: return 'Z' (강제하지 않음)
  }
}

// if
const foo = num => {
  if (num === 0) {
    return 'A'
  } else if (num === 1) {
    return 'BB'
  } else if (num === 2) {
    return 'CCC'
  }
  // return 'Z' (강제하지 않음)
}

// 리터럴
const arr = ['A', 'BB', 'CCC']
const foo = num => arr[num]
```

삼항 연산자를 사용하면 예상하지 못한 케이스를 대비할 수 있고, 강제성을 띄기 때문에 실수를 줄일 수 있습니다.
하지만 제 주관적인 생각으로는 조건식과 참과 거짓 케이스의 식이 외관상으로 Y축이 다른 선상에 위치하기 때문에 한눈에 파악하기 힘든 단점이 있습니다. 

```js
const foo = num => {
  return num === 0
    ? 'A'
    : num === 1
      ? 'BB'
      : num === 2
        ? 'CCC'
        : 'Z'
}
```

---

결론적으로 제 주관적인 생각으로 다음과 같이 판단했습니다.
이해하기 쉬운 코드를 위한 가독성 측면과 코드 안전성을 위한 강제성 측면을 판단했을 때,
문법들중 하나만 사용하는 것은 선택하기 힘들다.
각 코드별로 적재적소에 사용하는 게 가장 이상적이라고 생각합니다.

```
- 참만 필요할 때: if 문
- 참과 거짓이 필요할 때, 분기가 2개 이하일 때: 삼항연산자
- 분기가 3개 이상일 때, 조건식이 3개 이상일 때: switch 문 또는 리터럴
```

이상입니다.
감사합니다.