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


ES6 模块的设计思路是尽量的静态化，使得编译时能够确定模块的依赖关系，以及输入和输出变量