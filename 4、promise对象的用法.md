promise是一个构造函数，下面是一个简单实例
`var promise=new Promise((resolve,reject)=>{
      if (操作成功) {
        resolve(value)
    } else {
        reject(error)
    }
})
promise.then(function(value){
  //success
},function(value){
  //failure
})`

promise对象必须实现then方法，then是promise规范的核心，而且then方法也必须返回一个promise对象，同一个promise对象可以注册多个then方法，并且回调的执行顺序跟它们的注册顺序一致。

promise将原来回调地狱中的回调函数，从横向式增加巧妙的变为纵向增长。以链式的风格，纵向的书写，使得代码更加的可读和易于维护。
promise是可以传递的，可以继续then方法延续下去，也可以在纵向扩展的途中改变为其他promise或者数据