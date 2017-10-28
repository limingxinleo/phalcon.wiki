## Mongo工具类

~~~
    // 大于
    const FILTER_GT = '$gt';

    // 大于等于
    const FILTER_GTE = '$gte';

    // 小于
    const FILTER_LT = '$lt';

    // 小于等于
    const FILTER_LTE = '$lte';

    // 不等于
    const FILTER_NE = '$ne';

    // 匹配键值等于指定数组中任意值的文档。类似sql中in.
    const FILTER_IN = '$in';

    // 匹配键不存在或者键值不等于指定数组的任意值的文档。类似sql中not in(SQL中字段不存在使用会有语法错误).
    const FILTER_NIN = '$nin';

    // 如果$exists的值为true,选择存在该字段的文档；若值为false则选择不包含该字段的文档(我们上面在查询键值为null的文档时使用"$exists"判定集合中文档是否包含该键)。
    const FILTER_EXISTS = '$exists';

    // 匹配那些指定键的键值中包含数组，而且该数组包含条件指定数组的所有元素的文档
    const FILTER_ALL = '$all';

    // 用其查询指定长度的数组。
    const FILTER_SIZE = '$size';

    // 指定一个至少包含两个表达式的数组，选择出满足该数组中所有表达式的文档。$and操作符使用短路操作，若第一个表达式的值为“false”,余下的表达式将不会执行。
    // 查询name键值为“t1”,amount键值小于50的文档：db.inventory.find({ $and: [ { name: "t1" }, { amount: { $lt：50 } } ] } )
    const FILTER_AND = '$and';

    // 执行逻辑NOR运算,指定一个至少包含两个表达式的数组，选择出都不满足该数组中所有表达式的文档。
    // 查询name键值不为“t1”,amount键值不小于50的文档：db.inventory.find( { $nor: [ { name: "t1" }, { qty: { $lt: 50 } } ] } )
    const FILTER_NOR = '$nor';

    // 执行逻辑NOT运算，选择出不能匹配表达式的文档 ，包括没有指定键的文档。$not操作符不能独立使用，必须跟其他操作一起使用（除$regex）。
    const FILTER_NOT = '$not';

    // 执行逻辑OR运算,指定一个至少包含两个表达式的数组，选择出至少满足数组中一条表达式的文档。
    const FILTER_OR = '$or';

    // 匹配字段值对（divisor）取模，值等于（remainder）的文档。
    const FILTER_MOD = '$mod';

    // 操作符查询中可以对字符串的执行正则匹配。 MongoDB使用Perl兼容的正则表达式（PCRE)库来匹配正则表达式.
    const FILTER_REGEX = '$regex';

    // 操作符功能强大而且灵活，他可以使用任意的JavaScript作为查询的一部分,包含JavaScript表达式的字符串或者JavaScript函数。
    // JavaScrip字符串形式
    // db.fruit.find( { $where: "this.banana == this.peach" } )
    // db.fruit.find( { $where: "obj.banana == obj.peach" } )
    // JavaScript函数形式
    // db.fruit.find( { $where: function() { return (this.banana == this.peach) } } )
    // db.fruit.find( { $where: function() { return obj.banana == obj.peach; } } )
    const FILTER_WHERE = '$where';

    const _SET = '$set';

    const SORT_ASC = 1;

    const SORT_DESC = -1;

    const OPTION_UPSERT = 'upsert';

    // Update only the first matching document (multi=false), or all matching documents (multi=true).
    const OPTION_MULTI = 'multi';

    const OPTION_COLLATION = 'collation';

    // Delete all matching documents (FALSE), or only the first matching document (TRUE)
    const OPTION_LIMIT = 'limit';

    const OPTION_SORT = 'sort';
~~~