### 串行和并行
    串行：任务一个一个的执行，一个执行完之后再把下一个任务放入队列里执行（所以串行异步只会开启一个新线程）
    并行：多个任务可以一起执行

### 主队列 
    dispatch_get_main_queue，主队列不会开启新线程 
    //主队列同步死锁问题
    dispatch_sync(dispatch_get_main_queue(), ^{
        
    });

### 全局队列（属于并行队列）
    dispatch_get_global_queue(0, 0)  //参数1：优先级  参数2：保留参数

### 线程间通信（GCD方法）
    dispatch_async(dispatch_get_global_queue(0, 0), ^{
        //耗时操作
        
        dispatch_async(dispatch_get_main_queue(), ^{
            //回到主线程，刷新UI
        })
    })

   延迟执行:
   dispatch_after  精度比较高
   
   调度组：
     
    dispatch_group_t group = dispatch_group_create();
    
    dispatch_queue_t queue = dispatch_get_global_queue(0, 0);
    
    dispatch_group_async(group, queue, ^{
        //任务1
    });
    
    dispatch_group_async(group, queue, ^{
        //任务2
    });
    
    dispatch_group_notify(group, queue, ^{
        //所有任务完成后收到通知，可以吧queue换成主队列，刷新UI
    });
   
   只执行一次代码(应用场景：单例模式)，比同步锁的性能更高
    
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        NSLog(@"此处只执行一次");
    });
### 同步任务
    任务一执行完之后才会执行任务二
    dispatch_sync(并行queue, ^{
        //任务1
    })
    dispatch_async(并行queue, ^{
        //任务2
    })