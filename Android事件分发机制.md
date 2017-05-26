 个人感觉事件分发的最常用的是处理onTouch,onClick 事件。  onTouch 优先于 onClick.  
 onTouch 时间返回值，false 表示 继续分发下去。  true 表示事件已处理，不在往下分发。
 点击任一组件，首先触发的是组件 dispatchTouchEvent 方法。  然后 onInterceptTouchEvent 判断是否 向子view 分发事件。

 层级关系 MyRelativeLayout  --->  MyLinerLayout -----> MyButton
05-26 16:52:57.099 9875-9875/com.wjf.mystudy E/MyRelativeLayout: MyRelativeLayout  dispatchTouchEvent0
05-26 16:52:57.099 9875-9875/com.wjf.mystudy E/MyLinerLayout: MyLinerLayout  dispatchTouchEvent0
05-26 16:52:57.099 9875-9875/com.wjf.mystudy E/MyButton: MyButton  dispatchTouchEvent0
05-26 16:52:57.099 9875-9875/com.wjf.mystudy E/MyButton: MyButton  onTouchEvent0
05-26 16:52:57.218 9875-9875/com.wjf.mystudy E/MyRelativeLayout: MyRelativeLayout  dispatchTouchEvent1
05-26 16:52:57.219 9875-9875/com.wjf.mystudy E/MyLinerLayout: MyLinerLayout  dispatchTouchEvent1
05-26 16:52:57.219 9875-9875/com.wjf.mystudy E/MyButton: MyButton  dispatchTouchEvent1
05-26 16:52:57.219 9875-9875/com.wjf.mystudy E/MyButton: MyButton  onTouchEvent1

上述代码显示了，事件父组件向下分发事件，如果中间有个事件阻挡了对应的事件，则不会向下分发。


1. onTouch和onTouchEvent有什么区别，又该如何使用？
从源码中可以看出，这两个方法都是在View的dispatchTouchEvent中调用的，onTouch优先于onTouchEvent执行。如果在onTouch方法中通过返回true将事件消费掉，onTouchEvent将不会再执行。

另外需要注意的是，onTouch能够得到执行需要两个前提条件，第一mOnTouchListener的值不能为空，第二当前点击的控件必须是enable的。因此如果你有一个控件是非enable的，那么给它注册onTouch事件将永远得不到执行。对于这一类控件，如果我们想要监听它的touch事件，就必须通过在该控件中重写onTouchEvent方法来实现。


常见事件分发处理，表现在scollview  嵌套listview 等，出现滑动冲突时。   处理scollview 的滑动事件


1. Android事件分发是先传递到ViewGroup，再由ViewGroup传递到View的。
2. 在ViewGroup中可以通过onInterceptTouchEvent方法对事件传递进行拦截，onInterceptTouchEvent方法返回true代表不允许事件继续向子View传递，返回false代表不对事件进行拦截，默认返回false。
3. 子View中如果将传递的事件消费掉，ViewGroup中将无法接收到任何事件。
