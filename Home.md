Welcome to the crossfilterAPI wiki!
欢迎访问crossfilterAPI详解页面
# 1.关于crossfilte
    Crossfilter是一个js库，为js环境下（通常是前端）处理多维度大数据集提供了有力工具。现今，客户端机器的性能已得到飞跃式发展，有了这个库，我们大可以放心地把大量数据查询到客户机，然后在此基础上进行多维度的数据统计汇总分析。据介绍，其运算速度极快，在百万级别的数据量下，仍然可以把响应时间控制在30ms之内。
    下面介绍其API的使用方法。详细参见：![http://square.github.io/crossfilter/](http://square.github.io/crossfilter/)。
# 2.创建crossfilter对象crossfilter([records])
   在调用API之前，我们需要首先以记录集矩阵为输入，调用构造函数，创建crossfilter对象。
 
   返回值是一个经过复杂封装的crossfilter对象，它具备以下方法。
1.	add:ƒ add(newData)，增加数据记录。
2.	dimension:ƒ dimension(value)，创建维度。
3.	groupAll:ƒ groupAll()，全量汇总。
4.	remove:ƒ remove()，清空数据，如果已在维度上设置了filter，则删除所有满足条件的数据；否则清空所有数据。
5.	size:ƒ size()，返回记录数。


1.1	记录数crossfilter.size()
调用本方法，得到整个记录集的总记录数。
console.log(payments.size());
12

2.	维度（Dimension）
    在数据分析领域，所谓维度就是对实体某种属性的描述，通常为离散的取值。（相对于指标而言）。
crossfilter.dimension(value)
基于数据集返回一个维度对象，以函数value的值作为数据集的一个维度。
var paymentsByTotal = payments.dimension(function(d) { return d.total; });//d代表是的记录集中的一条记录
1.	bottom:ƒ bottom(k)
2.	dispose:ƒ dispose()
3.	filter:ƒ filter(range)
4.	filterAll:ƒ filterAll()
5.	filterExact:ƒ filterExact(value)
6.	filterFunction:ƒ filterFunction(f)
7.	filterRange:ƒ filterRange(range)
8.	group:ƒ group(key)
9.	groupAll:ƒ groupAll()
10.	remove:ƒ dispose()
11.	top:ƒ top(k)

value的值必须是可排序的，也就是说可应用于JavaScript的 <, <=, >= 和 > 操作符。
一般来说，就是典型的原型类型，如: boolean, number 或 string。
但是，也可以是对象（object），这要求我们必须通过重载object.valueOf方法，以保证对象的返回值是可排序的。（如Date对象）
维度对象绑定到crossfilter对象上，比较消耗资源，一般不要创建超过8个。如果实在需要比较多，则需要使用dimension.dispose方法删除已创建的维度。

2.1	top(k)/buttom(k):取前k行或后k行数据（返回的是矩阵array）
维度对象中的数据集默认是按维度取值进行排序的，可以调用top(k)/button(k)方法取前k行或后k行数据。
如果数据集不大，可以通过创建一个空维度，快速查看整个crossfilter中的数据集。
var tempDim = payments.dimension(function() { ; });
tempDim.top(payments.size())


2.2	基于维度对象的数据过滤
数据过滤是常用的分析，基于维度对象可以对数据进行过滤。例如：
paymentsByTotal.filter([100, 200]); // 取payments中 total介于 100 和 200之间的记录
paymentsByTotal.filter(200); // 取payments中 total= 200 的记录
paymentsByTotal.filter(function(d) { return d % 2; }); // 取payments中 total为偶数的记录
paymentsByTotal.filter(null); // 取payments中所有记录
注意：
1）	对维度多次添加filter时，后面添加的会替换掉前面的
2）	添加filter后，该维度对应的数据集只剩下满足条件的记录，而原crossfilter对象对应的数据集则保持不变。
这里可以验证一下filter对remove方法的影响：
首先设置过滤器: paymentsByTotal.filter(200); // 取payments中 total= 200 的记录
然后调用删除数据方法：payments.remove();
清除过滤器paymentsByTotal.filter();
查看数据：paymentsByTotal.top(12);
1.	(10) [{…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}]
1.	0:{date: "2011-11-14T16:28:54Z", quantity: 1, total: 300, tip: 200, type: "visa"}
2.	1:{date: "2011-11-14T16:20:19Z", quantity: 2, total: 190, tip: 100, type: "tab"}
3.	2:{date: "2011-11-14T16:17:54Z", quantity: 2, total: 190, tip: 100, type: "tab"}
4.	3:{date: "2011-11-14T16:54:06Z", quantity: 1, total: 100, tip: 0, type: "cash"}
5.	4:{date: "2011-11-14T17:22:59Z", quantity: 2, total: 90, tip: 0, type: "tab"}
6.	5:{date: "2011-11-14T17:07:21Z", quantity: 2, total: 90, tip: 0, type: "tab"}
7.	6:{date: "2011-11-14T16:58:03Z", quantity: 2, total: 90, tip: 0, type: "tab"}
8.	7:{date: "2011-11-14T16:53:41Z", quantity: 2, total: 90, tip: 0, type: "tab"}
9.	8:{date: "2011-11-14T16:48:46Z", quantity: 2, total: 90, tip: 0, type: "tab"}
10.	9:{date: "2011-11-14T16:30:43Z", quantity: 2, total: 90, tip: 0, type: "tab"}
11.	length:10
12.	__proto__:Array(0)
从以上运行结果可以看到，total=200的两条记录已经从数据集中删除了。
3.	汇总dimension.group([groupValue])
把维度数据集按groupValue返回值进行分类统计。默认是统计记录数。
例如，希望按total字段每100分划为一段进行统计：
var paymentGroupsByTotal = paymentsByTotal.group(function(total) { return Math.floor(total / 100); });
paymentGroupsByTotal.size()
4
paymentGroupsByTotal.top(4);  （注：同样，也可调用buttom方法）
1.	(4) [{…}, {…}, {…}, {…}]
1.	0:{key: 0, value: 6}
2.	1:{key: 1, value: 3}
3.	2:{key: 2, value: 2}
4.	3:{key: 3, value: 1}
5.	length:4
6.	__proto__:Array(0)
注意：维度的group操作是忽略filter的，只有crossfilter对象的groupAll操作才会使用到已设置的filter。这种设计可能会令人感到奇怪，只是如果corssfilter与dc.js结合使用的话，这种设计就比较方便了。
3.1	取得所有数据（返回矩阵）group.all()
paymentGroupsByTotal.all() （返回与top(4)是一致的）
1.	(4) [{…}, {…}, {…}, {…}]
1.	0:{key: 0, value: 6}
2.	1:{key: 1, value: 3}
3.	2:{key: 2, value: 2}
4.	3:{key: 3, value: 1}
5.	length:4
6.	__proto__:Array(0)


3.2	自定义其它汇总方法group.reduce(add, remove, initial)
默认的汇总是统计记录数，实质上就是设置了以下三个统计函数。
function reduceAdd(p, v) {
  return p + 1;
}

function reduceRemove(p, v) {
  return p - 1;
}

function reduceInitial() {
  return 0;
}

如果我们希望统计total字段的总和，则修改如下：
paymentGroupsByTotal.reduce(
function reduceAdd(p, v) {
  return p + v.total;
},
function reduceRemove(p, v) {
  return p - v.total;
},
function reduceInitial() {
  return 0;
}
)
修改后再次查看
paymentGroupsByTotal.top(4);
1.	(4) [{…}, {…}, {…}, {…}]
1.	0:{key: 0, value: 540}
2.	1:{key: 1, value: 480}
3.	2:{key: 2, value: 400}
4.	3:{key: 3, value: 300}
5.	length:4
6.	__proto__:Array(0)
快捷统计记录数group.reduceCount()
paymentGroupsByTotal.reduceCount().top(4)
1.	(4) [{…}, {…}, {…}, {…}]
1.	0:{key: 0, value: 6}
2.	1:{key: 1, value: 3}
3.	2:{key: 2, value: 2}
4.	3:{key: 3, value: 1}
5.	length:4
6.	__proto__:Array(0)
3.3	快捷统计总和group.reduceSum(value)
表示对value的值进行分类加总。
如
var paymentQuantityByTotal = paymentGroupsByTotal.reduceSum(function(d) { return d.quantity; });

paymentQuantityByTotal.top(4);
1.	(4) [{…}, {…}, {…}, {…}]
1.	0:{key: 0, value: 12}
2.	1:{key: 1, value: 5}
3.	2:{key: 2, value: 3}
4.	3:{key: 3, value: 1}
5.	length:4
6.	__proto__:Array(0)
3.4	排序group.order(orderValue)
例如，
function reduceAdd(p, v) {
  ++p.count;
  p.total += v.total;
  return p;
};

function reduceRemove(p, v) {
  --p.count;
  p.total -= v.total;
  return p;
};

function reduceInitial() {
  return {count: 0, total: 0};
};

function orderValue(p) {
  return p.total;
};

var paymentsByType = payments.dimension(function(d) { return d.type; });
var paymentVolumeByType = paymentsByType.group().reduceSum(function(d) { return d.total; });
var topTotals = paymentVolumeByType.reduce(reduceAdd, reduceRemove, reduceInitial).order(orderValue);

topTotals.top(3);
(3) [{…}, {…}, {…}]0: key: "tab"value: {count: 8, total: 920}__proto__: Object1: key: "visa"value: {count: 2, total: 500}__proto__: Object2: key: "cash"value: {count: 2, total: 300}__proto__: Objectlength: 3__proto__: Array(0)
3.5	按KEY值进行排序group.orderNatural()
paymentGroupsByTotal.orderNatural().all()
(4) [{…}, {…}, {…}, {…}]0: {key: 0, value: 6}1: {key: 1, value: 3}2: {key: 2, value: 2}3: {key: 3, value: 1}length: 4__proto__: Array(0)

3.6	group.dispose()
取消汇总，数据更新时不再按此汇总。

4.	维度下的整体汇总dimension.groupAll()

var ga = paymentsByTotal.groupAll();
function reduceAdd(p, v) {
  ++p.count;
  p.total += v.total;
  p.quantity += v.quantity;
  p.tip += v.tip;
  return p;
};

function reduceRemove(p, v) {
  --p.count;
  p.total -= v.total;
  p.quantity -= v.quantity;
  p.tip -= v.tip;
  return p;
};

function reduceInitial() {
  return {count: 0, total: 0, quantity: 0, tip: 0};
};
ga.reduce(reduceAdd, reduceRemove, reduceInitial);
ga.value();
{count: 12, total: 1720, quantity: 21, tip: 500}
5.	数据集的整体汇总dimension.groupAll()
前面结果可以看到，维度下的汇总操作group/groupAll是忽略其filter的，filter只对crossfilter对象的整体汇总操作生效。下面验证一下。
paymentsByTotal.filter(200);
payments.groupAll().reduceSum(function(d) {return d.total;}).value();
这时返回结果是400，如果我们清除filter后再做同样的汇总，返回结果则是整个数据集的汇总。
paymentsByTotal.filter(200);
payments.groupAll().reduceSum(function(d) {return d.total;}).value(); //返回结果是1720

6.	多维度汇总
很多时候我们需要多维度结合进行汇总，这就要求使用一些技巧了。
下面的代码，我们把type和quantity两个维度组合起来，对计算记录数和total字段的sum值。（其结果等效于SQL命令：select type,quantity,sum(total) from payments group by type,quantity）
var paymentsByTypeAndQuan = payments.dimension(function(d) { return d.type+":"+d.quantity; });
var paymentGroupsByTypeAndQuan = paymentsByTypeAndQuan.group(function(typeAndQuan) { return typeAndQuan; });
function reduceAdd1(p, v) {
  p.type=v.type;
  p.quantity = v.quantity;
  ++p.count;
  p.total += v.total;
  return p;
};

function reduceRemove1(p, v) {
  p.type=v.type;
  p.quantity = v.quantity;
  --p.count;
  p.total -= v.total;
  return p;
};

function reduceInitial1() {
  return {type: '', quantity: 0, count: 0, total: 0};
};
paymentGroupsByTypeAndQuan.reduce(reduceAdd1, reduceRemove1, reduceInitial1);
paymentGroupsByTypeAndQuan.all();
1.	(4) [{…}, {…}, {…}, {…}]
1.	0:
1.	key:"cash:1"
2.	value:{type: "cash", quantity: 1, count: 1, total: 100}
3.	__proto__:Object
2.	1:
1.	key:"cash:2"
2.	value:{type: "cash", quantity: 2, count: 1, total: 200}
3.	__proto__:Object
3.	2:{key: "tab:2", value: {…}}
4.	3:{key: "visa:1", value: {…}}
5.	length:4
6.	__proto__:Array(0)


