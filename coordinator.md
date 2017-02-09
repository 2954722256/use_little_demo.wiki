---
## coordinator
一些 coordinator以及对于的理解类    
后面 再做说明
较详细的说明，可以见 [自己简书相关文章](http://www.jianshu.com/p/e8f14a1f16a3)



对应的包：
- do_
  - 0 一个跟随Action Move 变动的View， 简单的不关联的Button 

  - 1 一个跟随Action Move 变动的View（只能上下动），一个关联Behavior的Button
     - layoutDependsOn， instanceof 前面这个dependency 的view 
     - onDependentViewChanged， 获得前面这个dependency 的view的 getY() 的 y值
        - 通过  CoordinatorLayout.MarginLayoutParams来设置 topMargin
        - 从而变动这个拥有Behavior的Button 

  - 2 一个跟随Action Move 变动的View，一个关联Behavior的Button
     - layoutDependsOn， instanceof 前面这个dependency 的view 
     - onDependentViewChanged， 获得前面这个dependency 的view的 getTop() 和 getLeft()值
        - 通过整个屏幕的width - getTop() - btn的Width 获得当前的 x
        - 同理， 获得y
        - 通过  CoordinatorLayout.MarginLayoutParams来设置 topMargin，leftMargin， width等值（width为 y/2， 所以y越大，越宽）

  - 3 一个跟随Action Move 变动的View，一个关联Behavior的Button
     - layoutDependsOn， instanceof 前面这个dependency 的view 
     - onDependentViewChanged， 设置child的setY， 为 dependency 的 Y + Height

  - 4 CoordinatorLayout中， 添加2个 NestedScrollView
     - **注意**
        - 之前是layoutDependsOn，onDependentViewChanged 这2个方法
        - 现在是 onStartNestedScroll， onNestedScroll， onNestedFling
        - 这里是NestedScrollingChild ， NestedScrollingParent 的理论关系
        - 嵌套滑动事件 不需要指定DependOn， 所有NestedScrollingChild的滑动， Parent默认都可以获得
     - DodoBehavior1scroll的Behavior类，来接收
        - onStartNestedScroll， 开始滑动，是否消费 （这里竖着滑动，需要消费，可以判断nestedScrollAxes == ViewCompat.SCROLL_AXIS_VERTICAL ）
        - onNestedScroll， 滑动的时候，这里获得 target也就是传递滑动的ScrollY值， 再设置 当前child的Y值
        - onNestedFling， 就是快速Fling的时候， 设置 ((NestedScrollView) child).fling((int)velocityY);

  - 5 CoordinatorLayout中， 添加3个 NestedScrollView
     - 和 4 类似， 只是有2个一样的Behaivor同时接收

  - 6 CoordinatorLayout中， 有一个 NestedScrollView ，一个Button
     - Button 设置 DodoMoveBigerBehavior 来接收 NestedScrollView 的事件
     - 一定程度的时候，变大， 变小， 消失，  来设置互动


- doa （ToolBar相关，以及联动）
  - 0 简单ToolBar的显示

  - 

