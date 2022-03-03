## any

   any 는 타입도 다 받아들인다 
   하지만 ts 목적과 상반되니 any는 지양하는게 좋다 
    ts로 현업에서 하다보면 일정에 밀려서 any 떡칠로 하는경우도 있는데
    any는 왠만하면 지양하도록 하자

### unknown

  만약 타입을 미리 알 수 없는 값이 있을 때 는 any 대신 unkown 을 사용하자
  ts 에서 unknown 타입을 refine 하기 전 까지는 사용 할 수 없게 한다
   typeof,instanceof || 비교연산자 등으로 refine 이 가능하다 
  그리고 unkown은 추론하는 상황이 일어나지 않는다
  ts에서 추구하는 타입을 추론할때는 쓰지않는게 좋다
  uknown 은 명시적으로 사용하는게 좋다
  

```jsx
let a:unkown = 30; //unkown
let b=a===123 // boolean
let c=a+10 //error
```

### boolean

1. 어떤 값이 boolean인지 추론한게 한다
2. 어떤 값이 특정 boolean인지 추론하게 한다
3. 값이 boolean 임을 명시적으로 한다
4. 값 으로  특정 boolean인지 명시적으로 한다

```tsx
let a=true; //1 boolean
var b=false; //1 boolean
const c=true //2 (위 와 다른점은 const때문이다 const나 let 이냐에 따라 추론이 달라진다.
             //const 로 상수를 선언 해서 ts에서 상수라 인식이 되어 추론이 좁혀서 추론한다
             // 그래서 결과 값이 true 가 나오는거다
let d:boolean=true //3
let e:true=true //4
let f:true=false //4(err 가 난다 true 타입에 할당이 불가능하다)
```

### number

  number 도 boolean과 마찬가지로 추론 할 수 있게 사용하는게 좋다
  위와 마찬가지므로 설명들은 생략하겠다

```tsx
const a=1;
const b=2;
const c=5;
let d=a<b; //boolean
let e:number=100
```

### bigint

 es2020 에 새로 등장한 문법이다 es문서를 자주읽어야 한다
  적게라도 문법이 추가되고 그러니까
  bigint 는 int 가 2^53-1 보다 큰 수를 표현 못해서 나온거 같다 bigint 는 bigint 끼리만 사칙연산이 된다
  그리고 위와 마찬가지로 bigint도 추론하게 사용하는게 좋다

### string

 문자열에 집합이다 java나 c 계열 정적언어를 사용했으면 잘 알것이다
  이 도 마찬가지로 추론하도록 하는게 best 다

### object

  js를 사용해봤으면 {},new 로 만든 거는 console.dir 로 보면 object 로 나오는거를 알수가 있다
  ts 도 js처럼 구조기반 타입을 선호 한다

  

```tsx
let a:object={
  b:1;
}
a.b // err 가 난다 명시적 선언은 값을 사용하지 않을때 쓰는게 좋을거 같다

let a={
 b:1;
}
a.b // number

let b={
c:{
  d:'foo';
 }
} // {c:{d:string}} ts가 추론을 한다

let a:{b:number}={
 b:12
} //{b:number} 중괄호 안에서 명시적으로 타입을 묘사할 수 있다

const a:{b:number}
a={} // 타입에 필요한 프로퍼티가 없으면 에러가 난다

a={
 b:1,
  c:2
} // 지정한 타입과 프로퍼티만 가능하다
```

### type

  타입 을 가리킬 수 있다

 

```tsx
type Age=number

type Person={
 name:string,
 age:Age
}
//type 지정은 추론하지 않으므로 반드시 명시적으로 정의해야 한다
```

### array

 자주쓰는 배열이다

  배열 값에 따라 타입 을 추론한다  

```tsx
let a=[1,2,3]
let b=[1,'2'] // number | sting 타입을 유니온한다

let c:number[]=[1,2]
let c:Array<number> = [1,2] 

let c:[number]=[1] //배열의 서브타임 인 튜플이다 length 가 고정이고 타입을 명시해야한다
```