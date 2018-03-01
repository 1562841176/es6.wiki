Set 本身是一个构造函数，类似于数组，但成员值都是唯一的

`const set = new Set([1,2,3,4,4])
[...set] // [1,2,3,4]
Array.from(new Set())是将set进行去重`