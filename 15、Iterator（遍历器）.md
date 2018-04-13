Iterator（遍历器）的作用有三个：一是为各种数据结构 ，提供一个接口，为各种不同的数据结构提供统一的访问机制
                              二是使得数据结构的成员能够按某种次序排列
                              三是ES6创造了一种新的遍历命令for ...of循环，iterator接口主要供for ...of消费


Iterator的遍历过程：
1.创建一个指针对象，指向当前数据结构的起始位置。也就是说，遍历器对象本质上，就是一个指针对象
2.第一次调用指针对象的next方法，可以将指针指向数据结构的第一个成员
3.第二次调用指针对象的next方法，指针就指向数据结构的第二个成员
4.不断调用指针对象的next方法，直到它指向数据结构的结束位置

每一次调用next方法，都会返回数据结构的当前成员的信息。具体来说，就是返回一个包含value和done两个属性的对象。其中，value属性是当前成员的值，done属性是一个布尔值，表示遍历是否结束。

var it = makeIterator(['a', 'b']);

it.next() // { value: "a", done: false }
it.next() // { value: "b", done: false }
it.next() // { value: undefined, done: true }

function makeIterator(array) {
  var nextIndex = 0;
  return {
    next: function() {
      return nextIndex < array.length ?
        {value: array[nextIndex++], done: false} :
        {value: undefined, done: true};
    }
  };
}


对于遍历器对象来说，done: false和value: undefined属性都是可以省略的，因此上面的makeIterator函数可以简写成下面的形式。

function makeIterator(array) {
  var nextIndex = 0;
  return {
    next: function() {
      return nextIndex < array.length ?
        {value: array[nextIndex++]} :
        {done: true};
    }
  };
}

由于 Iterator只是把接口规格加到数据结构之上，所以，遍历器与它所遍历的那个数据结构，实际上是分开的，完全可以写出没有对应数据结构的遍历器对象，或者说用遍历器对象模拟出数据结构。



var it = idMaker();

it.next().value // 0
it.next().value // 1
it.next().value // 2
// ...

function idMaker() {
  var index = 0;

  return {
    next: function() {
      return {value: index++, done: false};
    }
  };
}


for...in循环读取键名，for...of循环读取键值。

for...of循环调用遍历器接口，数组的遍历器接口只返回具有数字索引的属性

let arr = [3, 5, 7];
arr.foo = 'hello';

for (let i in arr) {
  console.log(i); // "0", "1", "2", "foo"
}

for (let i of arr) {
  console.log(i); //  "3", "5", "7"
}

entries() 返回一个遍历器对象，用来遍历[键名, 键值]组成的数组。对于数组，键名就是索引值；对于 Set，键名与键值相同。Map 结构的 Iterator 接口，默认就是调用entries方法。
keys() 返回一个遍历器对象，用来遍历所有的键名。
values() 返回一个遍历器对象，用来遍历所有的键值。

for...in循环有几个缺点:
1.数组的键名是数字，但是for...in循环是以字符串作为键名“0”、“1”、“2”等等。
2.for...in循环不仅遍历数字键名，还会遍历手动添加的其他键，甚至包括原型链上的键。
3.某些情况下，for...in循环会以任意顺序遍历键名。

