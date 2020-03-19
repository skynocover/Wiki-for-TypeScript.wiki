# interface

```ts
interface IPerson {
    firstName:string,
    lastName:string,
    sayHi: ()=>string
}

var customer:IPerson = { //用變量繼承IPerson
    firstName:"Tom",
    lastName:"Hanks",
    sayHi():string {return "Hi there"}
}

class customer2 implements IPerson{ //用物件繼承IPerson
    firstName:string
    lastName:string
    sayHi():string {return "Hello"}

    constructor(firstName:string,lastName:string) {
        this.firstName = firstName
        this.lastName = lastName
     }
}
```

## 使用索引

```ts
interface ages {
   [index:string]:number
}

var agelist:ages;
agelist["John"] = 15   // 正确
agelist[2] = "nine"   // 错误
```
