# string

- 宣告

```ts
var txt = new String("string");
var txt = "string";
```

## 方法

### 字串查詢

```ts
var str1 = new String("RUNOOB");

//回傳位置的字元
console.log(str1.charAt(0)); // R
console.log(str1.charAt(2)); // N
//回傳位置的unicode編碼
console.log(str1.charCodeAt(0)); // 82
console.log(str1.charCodeAt(2)); // 78

//字串結合
var str2 :string = "GOOGLE" ;
console.log("str1 + str2 : "+str1+str2)   // RUNOOBGOOGLE
console.log("str1 + str2 : "+ str1.concat(str2)) // RUNOOBGOOGLE

//字串擷取
var str3 = str1.slice(2,4);//開始與結束位置
console.log(str3) //NO
console.log(str1.slice(5));    // B

var str4 = str1.substring(2,4);//開始與結束位置
console.log(str4) //NO
console.log(str1.substring(5));// B

var splitted = str1.substr(2, 2);
console.log(splitted) //NO

//字串查詢
var index = str1.indexOf( "O" );
console.log(index);  // 3

var index = str1.lastIndexOf( "O" ); //由後往前查詢
console.log(index ); // 4

//字串分割
var str = "Apples are round, and apples are juicy.";
var splitted = str.split(" ", 3);
console.log(splitted)  // [ 'Apples', 'are', 'round,' ]

//大小寫轉換
var str = "Runoob Google";
console.log(str.toLowerCase( ));  // runoob google
console.log(str.toUpperCase( ));  // RUNOOB GOOGLE
```

### slice substring 差異

```ts
var str1 = new String("0123456");
// substring() 中的參數如果 start > end 則兩者會互換
console.log(str1.substring(3, 1))    // '23'
// slice() 不會互換
console.log(str1.slice(3, 1) )     // ''

// substring() 當 index 為負值時，會直接當作 0 處理
console.log(str1.substring(-2, 4))    // '12'
// slice 中的參數如果 startIndex 是負值時，則會以字串結尾算起
console.log(str1.slice(-2, 4))    // '789'

// slice 中的參數如果 endIndex 是負值時，會是 string.length – Math.abs(endIndex)
console.log(str1.substring(3, -1))  // '12'
console.log(str1.slice(3, -1))   // '78'
```
