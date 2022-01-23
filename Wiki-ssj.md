20220123 작성
-----------







* Parameters
 -> premitive parameters: passed by value
 -> object parameters: passed by reference

* Function
+ 코드
```javascript
 // Function
 // - fundamental building block in the program
 // - subprogram can be used multiple times
 // - performs a task or calculates a value
///1. Function declaration
  // function name(param1, param2) {  body... return; }
  //one function === one thing
  //naming: doSomething, command, verb
  //e.g. createCardAndPoint -> createCard, createPoint
  //function is object in JS
```

*Equality 
+ 코드
```javascript
const stringFive = '5';
const numberFive = 5;

// == loose equality, with type conversion
console.log(stringFive == numberFive); // true
console.log(stringFive != numberFive); // false

// === strict equality no type conversion
console.log(stringFive === numberFive); // false
console.log(stringFive !== numberFive); // true
```

* Logical operators: || (or), && (And), ! (not)
  -> || (or), finds the first truthy value
  -> && (and), finds the first falsy value
  -> ! (not), Opposition


* Increment and decrement operators
+ 코드
```javascript
let counter = 2;
const preIncrement = ++counter;
//counter = counter +1;
//preIncrement = counter;
console.log(`preIncrement: ${preIncrement}, counter: ${counter}`); 
//결과값 -> preIncrement: 3, counter: 3

let counter = 2;
const postIncrement = counter++;
//postIncrement = counter;
//counter = counter + 1;
console.log(`postIncrement: ${postIncrement}, counter: ${counter}`);
//결과값-> postIncrement: 3, counter: 4
```
***
20220117 공부 진행사항
-----------

 1. AJAX
 ASYNCHRONOUS JavaScript And XML 웹페이지에서 동적으로 서버에게 데이터를 주고받을 수 있는 기술.

  2. XHR 
 XMLHttpRequest 브라우저 API에서 제공하는 오브젝트 중 하나로 이 오브젝트를 이용하면 간단하게 서버에게데이터를 요청하고 받아올 수가 있다.

  3. JSON 
 JavaScript Object Notation
  1999년도 ECMASCript 3번째 버전에 쓰였던 이 오브젝트에서 큰 영감을 받아서 만들어진 데이터 포맷, JSON은 브라우저뿐만 아니라 모바일에서 서버와 데이터를 주고받을 
 때 또는 서버와 통신을 하지 않아도 오브젝트를 파일시스템에 저장할 때도 이 JSON 데이터 타입을 많이 이용하고 있다.

* simplest data interchage format
* lightweight text-bases structure
* easy to read
* key-value pairs
* used for serialization and transmission of data between the network the network connection
* **independent programming language and platform**







***
20220110 공부 진행사항
-----------
* 조건문 (if)

*if (조건){조건에 부합했을 때 결과값}

else{조건에 부합하지 않았을 때 결과값}

else를 여러개 만들어서 다수 조건 지정 가능

조건을 여러개 설정할 수도 있다 (else의 확장)

*if (조건) {트루일 때 결과}

else if (조건2) {조건2가 트루일때 결과}

else if (조건3) {조건3가 트루일때 결과}

else{모두 false일 때 결과}
cf. '%+숫자'는 변수를 '숫자'로 나눈 후의 나머지 값을 구하는 수식어

*And 조건 : 모든 조건들이 true 여야 true 출력

if(person.age >= 20 && person.age < 30) →  이때 &&이 and의 의미

​

cf. 한 딕셔너리의 요소를 가져오는 코드 : person.age / person ['age']

= person 이라는 딕셔너리에서 age 요소를 가져와라

*Or 조건 : 조건 중 하나라도 충족하면 true!

if (person.age <20 || person.age >=30) → 이때 || 표시가 or의 의미

*반복문(for문)*

for ( 시작조건, 반복조건, 매 반복 후 할 일){매 반복마다 실행될 명령어}

*01. 반복문은 언제 쓰일까

0, 1, 2, 3, 4, 5 ... 100 까지의 수를 코드로 뽑으려면

console.log(1) ... console.log(100)까지 하나하나 타이핑 해야하는데,

이 때 반복문을 사용해서 내 일을 줄인다.

+ 코드
```javascript
for (let i=0; i < 100; i++){

       console.log(i);) 
```

→ 인덱스(i) = 0부터 시작해서 100 이전의 수까지 반복할 거고,

i는 1씩 커지며 증가할거다 (i++) 이때 i를 출력해라

→ 결과값 : 0, 1, 2, 3, 4, 5 ... 99



***
20220106 공부 진행사항
-----------
+ 코드
```javascript
console.log('hi') //주석입니다.
```
`<p></p>` : 짧ㅂ은 코드

~취소~선**ㄹㄹㄹㄹ**

* ㅇㄹㄹ

1. ㄹㄹㄹㄹ

> ㄺㄺㄺ
> ㄷㅇㅇㄷ


***

[ㅇㅊㅇㅊㅇㅊ](http://www.naver.com)

ㅈㅈㅇㅈㅇ

# ㅇㅇㅇㅇ