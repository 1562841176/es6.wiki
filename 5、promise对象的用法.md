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