历史上js是没有module体系，无法将一个大程序拆分成一些小的程序。在es6之前，有commonJs,AMD两种
CommonJS是如何书写的呢

`
const animal = require('./content.js')
    // content.js
    module.exports = 'a cat'`

require.js是这样做的

define('content.js', function () {
    return 'A cat'
})

require(['./content.js'], function (animal) {
    console.log(animal) // a cat
})


ES6的语法（在我用的vue中，就使用的是这个）

`import animal from './content'
// content.js
export default 'a cat'`

es6 import的其他用法
在vue中可以 import animal from './content'
animal这个值可以根据你的喜欢而改变，但是有一个问题就是如果一旦引入的是函数或者变量时，你就必须和content中的名字保持一致，可以参照
import { say, type } from './content' 
常用的还有一种写法
import * as content from './content' 


ES6 模块的设计思路是尽量的静态化，使得编译时能够确定模块的依赖关系，以及输入和输出变量。
CommonJS和AMD模块，都只能在运行时确定这些东西。

// CommonJS模块
let { stat, exists, readFile } = require('fs');

// 等同于
let _fs = require('fs');
let stat = _fs.stat;
let exists = _fs.exists;
let readfile = _fs.readfile;

上面代码的实质是整体加载fs模块（即加载fs的所有方法），生成一个对象（_fs），然后再从这个对象上面读取 3 个方法。这种加载称为“运行时加载”，因为只有运行时才能得到这个对象，导致完全没办法在编译时做“静态优化”。

ES6 模块不是对象，而是通过export命令显式指定输出的代码，再通过import命令输入。

// ES6模块
import { stat, exists, readFile } from 'fs';

上面代码的实质是从fs模块加载 3 个方法，其他方法不加载。这种加载称为“编译时加载”或者静态加载，即 ES6 可以在编译时就完成模块加载，效率要比 CommonJS 模块的加载方式高。当然，这也导致了没法引用 ES6 模块本身，因为它不是对象。

除了静态加载带来的各种好处，ES6 模块还有以下好处。

1.不再需要UMD模块格式了，将来服务器和浏览器都会支持 ES6 模块格式。目前，通过各种工具库，其实已经做到了这一点。
2.将来浏览器的新 API 就能用模块格式提供，不再必须做成全局变量或者navigator对象的属性。
3.不再需要对象作为命名空间（比如Math对象），未来这些功能可以通过模块提供。


模块功能主要由两个命令构成：export和import。export命令用于规定模块的对外接口，import命令用于输入其他模块提供的功能

一个模块就是一个独立的文件。该文件内部的所有变量，外部无法获取。如果你希望外部能够读取模块内部的某个变量，就必须使用export关键字输出该变量。

export输出的变量就是本来的名字，但是可以使用as关键字重命名

function v1() { ... }
function v2() { ... }

export {
  v1 as streamV1,
  v2 as streamV2,
  v2 as streamLatestVersion
};

import命令是编译阶段执行的，在代码运行之前。

如果多次重复执行同一句import语句，那么只会执行一次，而不会执行多次

import 'lodash';
import 'lodash';
上面代码加载了两次lodash，但是只会执行一次。

除了指定加载某个输出值，还可以你使用整体加载，即用星号*指定一个对象，所有输出值都可以加载在这个对象上面

// circle.js

export function area(radius) {
  return Math.PI * radius * radius;
}

export function circumference(radius) {
  return 2 * Math.PI * radius;
}

import * as circle from './circle';

console.log('圆面积：' + circle.area(4));
console.log('圆周长：' + circle.circumference(14));

export default命令，为模块指定默认输出


// 第一组：默认输出
export default function crc32() { // 输出
  // ...
}

import crc32 from 'crc32'; // 输入

// 第二组：正常输出
export function crc32() { // 输出
  // ...
};

import {crc32} from 'crc32'; // 输入

第一组是使用export default时，对应的import语句不需要使用大括号；第二组是不使用export default时，对应的import语句需要使用大括号。
export default命令用于指定模块的默认输出。显然，一个模块只能有一个默认输出，因此export default命令只能使用一次。所以，import命令后面才不用加大括号，因为只可能唯一对应export default命令。