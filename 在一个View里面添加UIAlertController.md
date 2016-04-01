- 摘自我的项目BS005
```objc
- (IBAction)moreAct:(id)sender {

    UIAlertController *alertVC = [UIAlertController alertControllerWithTitle:nil message:nil preferredStyle:(UIAlertControllerStyleAlert)];
    UIAlertAction *act1 = [UIAlertAction actionWithTitle:@"收藏" style:UIAlertActionStyleDefault handler:^(UIAlertAction * _Nonnull action) {
        NSLog(@"已收藏");
    }];
    [alertVC addAction:act1];
    UIAlertAction *act2 = [UIAlertAction actionWithTitle:@"销毁操作" style:UIAlertActionStyleDestructive handler:nil];
    [alertVC addAction:act2];
    UIAlertAction *act3 = [UIAlertAction actionWithTitle:@"取消" style:UIAlertActionStyleCancel handler:nil];
    [alertVC addAction:act3];
    
    UIViewController *vc = [UIApplication sharedApplication].keyWindow.rootViewController.presentedViewController;
    
    if (vc == nil) vc = [UIApplication sharedApplication].keyWindow.rootViewController;
    NSLog(@"%@", vc.class);
    [vc presentViewController:alertVC animated:YES completion:nil];
}
```

在一个View里面添加UIAlertController时，出现一些报错，目前解决方案是：  
`1.先用根控制器上的presentedViewController添加这个UIAlertController. `  
`2.如果根控制器上没有presentedViewController，就让根控制器来添加这个UIAlertController.`