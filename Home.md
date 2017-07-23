# 1.let的用法
## (1) 不存在变量提升的问题
```
alert(a);
 var a ;
 ```  
输出的结果是undefined

```
alert(b);
let b;
```
输出的结果是报错
## (2)暂时性死区：只要块级作用域内存在let命令，它声明的变量就绑定这个区域，不再受外部的影响。
```
var tmp = 123;
var b = true;
    if (b) {
	tmp = 'abc';
	let tmp;
	alert(tmp);
    }
```
输出的结果报错，有全局变量tmp，在块级作用域内let又声明了局部变量tmp，这样就绑定了这个块级作用域。  
**es6规定，如果区块中存在let和const命令，这个区块对这些声明的变量就形成了一个封闭作用域。凡是在申明之前使用这些变量就会出错。**
## (3)不允许重复声明
```
var a = 10;
var a = 1;
console.log(a);
```
输出结果 1
```
let a = 10;
let a = 1;
console.log(a);
```
输出的结果是报错   
**不能在一个函数内重新声明参数**
```
let arg;
func(arg);
function func (arg) {
    let arg;
    console.log(arg);
}
```
输出的结果报错
```
let arg;
func(arg);
function func (arg) {
    {
	    let arg;
		console.log(arg);
	}
}
```
输出结果 undefined
### (4) ES6块级作用域
1）块级作用域允许任意嵌套  
2）外层作用域无法读取内层作用域的变量  
3）内层作用域可以定义外层作用域的同名变量  
4）块级作用域的出现使得立即执行函数表达式没有必要了
# 2.const的命令
**const用来申明常量，一旦声明，其值就不可以改变。**
```
const pi = 1;
pi = 2;
console.log(pi);
```
输出结果： 报错  
**const一旦申明，就必须初始化，不能留到以后赋值**
```
const pa;
pa =1;
console.log(pa);
```
输出结果： 报错  
**const也不存在变量提升，也存在暂时性死区。**  
**对于复合类型的变量，变量名指向数据所在的地址,const只是保证变量名指向的地址不变，并不保证该地址的数据不变。**
```
const a = {};
a.name = 'zhangyan';
console.log(a);
```
输出的结果是 Object {name: "zhangyan"} 
```
const a = {};
a.name = 'zhangyan';
a = {};
console.log(a);
```
输出的结果是  报错  
**可以给对象添加属性，但是不可以将该对象的地址指向另一个地址**
```
const a = [];
a.push('hello');
console.log(a);
```
输出的结果是  ['hello']
```
const a = [];
a.push('hello');
a = ['hello'];
console.log(a);
```
输出的结果是  报错  
**要是想将对象冻结，不可以添加属性，使用Object.freeze**
```
const a = Object.freeze({});
a.name = 'zhangyan';
console.log(a);
```
输出结果是 Object {}  

**var,function命令申明的全局变量依旧是全局对象的属性，let,const,class命令声明的变量不属于全局对象的属性**
# 3.解析赋值
### 数值和布尔值的解析赋值
**解析赋值时，如果等号右边是数值或布尔值，先转换为对象**
### 用途
### (1) 交换变量
```
var x = 3;
var y = 5;
[x,y] = [y,x];
console.log(x);//5
```
### (2)从函数返回多个值
```
function example () {
    return [1,2,3];
}
var [e,f,g] = example();
console.log(e);
```
**函数只能返回一个值，如果要返回多个值，只能将它放在数组和对象里，es6的解析赋值，取出这些值就很方便了**
### (3) 函数参数的定义
可以很方便的将一组参数和变量名对应起来  
```
function aa({x,y,z}) {
	return z;
}
console.log(aa({z:3,y:1,x:2}));
```
### (4) 快速提取json里的数据
```
let jsonDate = {
	id: 42,
	name: 'zhangyan',
	parent: [
		{
			name: 'mother'
		},
		{
			name: 'father'
		}
	]
};
let {id,name,parent} = jsonDate;
console.log(id,name,parent);
```
输出的结果：42 "zhangyan" Object {name: "mother"}
### (5) 遍历Map结构
**任何部署Iterator接口的对象，都可以用for...of循环遍历。获取键名和键值就很方便了**
```
var map = new Map();
map.set('name','zhangyang');
map.set('age','18');
for (let [key,value] of map) {
    console.log(key + ' is ' + value);
}
```
输出结果：name is zhangyang
          age is 18
## 4.字符串的扩展
**确定一个字符串是否包含在另一个字符串中的方法**
(1)indexOf  (es5里有的)  
(2)includes()返回布尔值，表示是否找到参数字符串  
(3)startWith(),endsWith() 表示字符是否在字符串的头部或尾部  
(4)repeat()返回新的字符串，将原字符串重复n次，如果是小数会取整，如果是负数或者infinity会报错
```
var string = 'hello';
console.log(string.repeat(2)); //hellohello
```
## 5.模版字符串
```
html = "a is" + data.id + "b";//传统方式
html = `a is ${data.id} b`;//es6方式
```
 ${}里可以放入任意js表达式，还可以调用函数  
## 6.数值的扩展
### (1) Number.isFinite()和Number.isNaN()
```
a = Number.isFinite(15);//TRUE
a = Number.isFinite(NaN);//FALSE
a = Number.isNaN(5);//FALSE
a = Number.isNaN(NaN);//TRUE
```
### (2) Number.parseInt()和Number.parse.parseFloat()
```
b = parseInt(12.11);//es5写法
b = Number.parseInt(13.11);//es6写法
c = parseFloat('111.2a')//es5写法
c = Number.parseFloat('12.aa');//es6写法
```
减少全局语法，使语言模块化
### (3) Number.isInteger()
是否为整数,12.0这样的小数后面是0的也是整数
```
d = Number.isInteger(12.0);//true
d = Number.isInteger(12.1);//false
```
### (4)Number.EPSILON可接受范围的误差
```
e = Number.EPSILON;//2.220446049250313e-16
```
### (5)Math对象的扩展
1) Math.trunc(),用于去除一个数的小数部分，返回整数部分。对于非数值的，内部使用number先转换为数值，对于空，无法截断获取数值的字符串返回NAN
```
f = Math.trunc(4.1);//4
f = Math.trunc('-1.1');//-1
f = Math.trunc('f00');//NAN
f = Math.trunc('');//0
f = Math.trunc();//NAN
```
2) Math.sign()用于判断一个数是否是整数和负数还是0，先将传入的值转为数值  
参数为正数，返回+1；  
参数为负数，返回-1；  
参数为0，返回0；  
参数为-0，返回-0;  
其他值，返回NaN。  
```
g = Math.sign(-5); //-1
g = Math.sign(0); //0
g = Math.sign(6); //1
g = Math.sign(NaN); //NaN
g = Math.sign('字符'); //NaN
g = Math.sign('12'); //1
g = Math.sign(); //NaN
g = Math.sign(-0); //-0

```
