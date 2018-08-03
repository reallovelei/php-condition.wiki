Expression/ 目录主要是各种条件的具体实现类。如 Equal(等于) Gt(大于) Lt (小于) In(in) 等
ExpressionWrapper/ 里面是各条件 关系的实现类，如:And Or  
Context/   是上下文   主要getField方法 取得上下文对象里的某个字段的值。 并对于不同类型做一些处理，为后面条件判断做基础。