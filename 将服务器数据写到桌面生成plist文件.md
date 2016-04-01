- 摘自我的项目BS005
```objc
   [[AFHTTPSessionManager manager] GET:@"http://api.hahaha.com/api/api_open.php" parameters:params progress:nil success:^(NSURLSessionDataTask * _Nonnull task, id  _Nullable responseObject) {
        
        if (params != self.params) return ;
   
        self.maxtime = responseObject[@"info"][@"maxtime"];
        self.topics = [ZYBTopicsModel mj_objectArrayWithKeyValuesArray:responseObject[@"list"]];
        [self.tableView reloadData];
        [self.tableView.mj_header endRefreshing];
        self.page = 0;
        
        NSDictionary *dict = responseObject;
        
        [dict writeToFile:@"/Users/hahaha/Desktop/top2.plist" atomically:YES];

    } failure:^(NSURLSessionDataTask * _Nullable task, NSError * _Nonnull error) {
        if (params != self.params) return ;
        [self.tableView.mj_header endRefreshing];

    }];
}
```

<p>背景：想要看到服务器返回的数据结构，将responseObject写到桌面，生成plist文件。</p>
<p>注意：不要用id类型的对象调用一些方法，例如
```objc
        [responseObject writeToFile:@"/Users/hahaha/Desktop/top2.plist" atomically:YES];
```
会报错方法找不到。
应该先把id类型的对象赋值给一个字典，让字典去调用这个方法。</p>
