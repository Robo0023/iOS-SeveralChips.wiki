- 摘自BS005
```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    self.commentTableView.estimatedRowHeight = 44;
    self.commentTableView.rowHeight = UITableViewAutomaticDimension;
}
```
在xib中做好约束(所有方向上距离都要确定，**作为变量的距离**用`大于`或者`小于`标明)后，使用上面的方法可以让tableView自动计算cell的高度.  
如果确认约束完整，运行时却发出警告`AutoLayout, Unable to simultaneously satisfy constraints`.可以尝试将**作为变量的距离**优先级`priority`降低，以解决冲突。