现有两个类A和B, A能拿到B.
block传值,可以在**期望时刻**将b的属性值传给a.

现在期望B中点击按钮,可以将B生成的字典传给A,实现如下:

B.h<br>
`@interface B : UITableViewHeaderFooterView`

`/** block传值 */`
`@property (nonatomic, copy) void(^blockDict)(NSDictionary *dict);`

`@end`

B.m<br>
`- (IBAction)saveButtonAct:(id)sender {`
    `self.beingUsed = NO;`
    
    `NSMutableDictionary *dict = [NSMutableDictionary dictionary];`
    `[dict setValue:@0 forKey:@"type"];`
    `[dict setValue:self.nameTextField.text forKey:@"name"];`
    `[dict setValue:self.contentTextView.text forKey:@"content"];`
    `[dict setValue:@0 forKey:@"number"];`
    `if (self.addTextField.text) [dict setValue:self.addTextField.text forKey:@"add"];`
    
    `//block传值，把字典传给父控件`
    `self.blockDict(dict);`
`}`

A.m 这段代码随便写在哪,保证只设置一次就行  实际上A会假装看不见这段代码,直到dict传过来A才会执行这段.<br>
`self.B.blockDict = ^(NSDictionary *dict){`
            `ZYBMainModel *model = [ZYBMainModel modelWithDict:dict];`
            `if ([model writeToFile:@"/contribute.plist"]) {`

                `//保存成功的提示`
                `UIAlertController *alert9 = [UIAlertController alertControllerWithTitle:@"保存成功" message:[NSString stringWithFormat:@"%@ : %@", model.nameStr, model.contentStr] preferredStyle:UIAlertControllerStyleAlert];`
                `UIAlertAction *shared9 = [UIAlertAction actionWithTitle:@"确定" style:UIAlertActionStyleDefault handler:^(UIAlertAction * _Nonnull action) {`
                `}];`
                `[alert9 addAction:shared9];`
                `[self.models3 addObject:model];`
                `[self.notesTableView reloadData];`
                `[self ActionSheet:alert9 withModel:model];`
            `}`
        `};`