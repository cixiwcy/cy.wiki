
###指令作用域中的区别

@ :作用是把当前属性作为字符串传递。

= :作用是与父scope中的属性进行双向绑定。

& :主要作用是传递一个来自父scope的函数，稍后调用。



###保留原有的子类元素
`<div ng-transclude></div>`

用ng-transclude可以将原来的子元素全部保留在该标签下。


###scope的赋值以及作用域
scope:{
  a:"=" //参考第一条
}
1、这里代表的含义会改变
2、作用域仅限在函数内


###关于$sce
[一些例子](http://www.cnblogs.com/xing901022/p/5100551.html)
controller:

         function($scope,$sce){

            $scope.htmls = $sce.trustAsHtml($scope.a.description);

            console.log($scope.a);

          }