# class

## 結構

```ts
class Car {
    //屬性
    engine:string;

    //建構子
    constructor(engine:string) {
        this.engine = engine
    }  

    //方法
    disp():void {
        console.log(this.engine)
    }
}
```

## 靜態宣告

> static

```ts
class StaticMem {  
   static num:number;

   static disp():void {
      console.log("num 值为 "+ StaticMem.num)
   }
}

StaticMem.num = 12   // 可以直接使用不需要實例化
StaticMem.disp()
```

## 繼承

```ts
class Shape {
   para:number
   constructor(a:number) {
      this.para = a
   }
   area():number {
      return this.para
   }
}

class Circle extends Shape {
   area():number { //覆寫原本的方法
      return this.para*this.para*3.14/4
   }
   father():number{
      return super.area(); //使用super call原本的方法
   }
}

var obj = new Circle(10);
console.log(obj.area());
console.log(obj.father());
```

## 物件處理

```ts
class Person{ }
var obj = new Person()
var isPerson = obj instanceof Person; //判斷是否屬於某個物件
console.log(isPerson);
```

## prorotype

> 增加屬性

```ts
function employee(id:number,name:string) {
    this.id = id
    this.name = name
}

var emp = new employee(123,"admin")
employee.prototype.email = "admin@runoob.com"

console.log("员工号: "+emp.id)
console.log("员工姓名: "+emp.name)
console.log("员工邮箱: "+emp.email)
```
