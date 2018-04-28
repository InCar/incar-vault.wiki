# LimitedTask class
限制最大并发数的排队任务。目的是保护相关联的部分不至于过载，软件系统往往存在最在容量/性能限制，如果超过限制，性能往往会急剧下降。

共有4个类
```shell
LimitedSyncTask      # 同步任务，任务是一个实现了Runnable接口的对象
LimitedSyncArgTask   # 同步参数任务，共享一个任务逻辑处理对象，只需提交参数作为任务
LimitedAsyncTask     # 异步任务，任务是一个实现了AsyncTask接口的对象
LimitedAsyncArgTask  # 异步参数任务，共享一个任务逻辑处理对象，只需提交参数作为任务
```

异步任务在结束时（无论正常结束或异常结束）都必须调用`onFinished.run()`，以表明任务完成。
否则视此任务还没有执行完毕，会一直占据并发数
```java
public interface AsyncTask {
    /**
     * 异步任务
     * @param onFinished 在异步任务结束（无论正常结束或异常结束）时必须调用此方法，
     *                   否则并发数会被一直占用
     */
    void run(Runnable onFinished);
}
```

示例参考单元测试 https://github.com/InCar/incar-vault/tree/master/src/test/java/test