点击状态栏回到scrollView最顶部:该功能的实现思路是 创建一个window，监听其点击手势，设置当前可见的scrollView的offset，部分代码如下：
```objc
    for (UIScrollView *subview in superview.subviews) {

        if ([subview isKindOfClass:[UIScrollView class]] && subview.isShowingOnKeyWindow) {
            
            CGPoint offset = subview.contentOffset;
            offset.y = - subview.contentInset.top;
            [subview setContentOffset:offset animated:YES];
        }
        [self searchScrollViewInView:subview];
    }
```
#### 实现过程中出现了几个问题：

- 问题1：  
在`applicationDidBecomeActive:`中调用`+ (void)show{  window_.hidden = NO;  }`程序启动时就会报错。
- 原因：  
window_需要一个根控制器。因为系统不允许在设置rootViewController之前做过于复杂的操作。
- 解决方法1-1：  
不要在程序启动时就调用上面那个show方法。而是在程序加载完毕时，在当前控制器下调用show方法。————**避免之前做过于复杂的操作**
- 解决方法1-2：  
创建window时，给window设置一个根控制器。————**设置rootViewController**

- 问题2：  
这个后创建的window，由于设置为了警告级别（为了覆盖在原有status bar上），会对原有status bar造成一些影响（status bar不可见或者颜色不可控等，其中status bar不可见会影响自动布局。）
- 原因：  
已证实这与window的位置无关。status bar受ViewController控制。
- 解决方法2-1：   
- status bar不可见_是受到了window根控制器的影响（实际最上层的window的控制器才能控制status bar属性）。  
选择1:别给window根控制器就好。  
选择2:自定义window根控制器后，在这个根控制器里实现hidden和style相关方法。  
**还可以将这个根控制器设置为单粒，重写setter方法，这样如果想什么时候改一下status bar，就给这个单粒控制器传值就好。**
- 解决方法2-2：  
设置Info.plist中的`View controller-based status bar appearance`值为NO，即将status bar交给Application控制。（不设置默认为YES，即status bar受ViewController控制）  
我的BS005项目中暂用方案1-1和2-2.  

***
现在最好别用1-1和2-2了，直接给window一个根控制器，还能控制状态栏。
***


