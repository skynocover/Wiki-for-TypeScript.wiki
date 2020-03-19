# number

## 方法

```ts
var num = new Number(25.305465)

//四捨五入
console.log(num.toFixed())
console.log(num.toFixed(4))
//指定長度而非指定位數
console.log(num.toPrecision(3)); // 7.123456
console.log(num.toPrecision(2)); // 7.1

//指數
console.log(num.toExponential()) //1.2253e+3

//改成進位制並輸出
console.log(num.toString());  // 10進位
console.log(num.toString(2)); // 2進位
console.log(num.toString(8)); // 8進位
```
