## 调试
1. 打印sql语句:
```
\DB::listen(function($query) {
    echo $query->sql . "\n";
});
```