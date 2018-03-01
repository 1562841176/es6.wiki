es6引入rest参数，用于获取函数的多余参数，这样就不需要使用arguments对象了

`function add(...values) {
    let sum = 0
    for(var val of values) {
        sum += val
    }
    return sum
}`