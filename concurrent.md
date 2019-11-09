# LimitedTask class
限制最大并发数的排队任务。目的是保护相关联的部分不至于过载，软件系统往往存在最在容量/性能限制，如果超过限制，性能往往会急剧下降。

共有4个类
```shell
LimitedSyncTask      # 同步任务，任务是一个实现了Runnable接口的对象
LimitedSyncArgTask   # 同步参数任务，共享一个任务逻辑处理对象，只需提交参数作为任务
LimitedAsyncTask     # 异步任务，任务是一个实现了AsyncTask接口的对象
LimitedAsyncArgTask  # 异步参数任务，共享一个任务逻辑处理对象，只需提交参数作为任务
```

## 同步任务示例
```java
package test;
import com.incarcloud.concurrent.*;
import org.junit.Test;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class LimitedSyncArgTaskDemo {
    private static final Logger s_logger = LoggerFactory.getLogger(LimitedSyncArgTaskDemo .class);

    @Test
    public void demo(){
        // 定义任务逻辑
        Action<Integer> taskDemo = (Integer x)->{
            // TODO: do you task logic
            s_logger.info("run demo task for argument: {}", x);
        };

        // 创建任务执行对象,并设置最大并发数
        LimitedSyncArgTask<Integer> syncArgTaskDemo = new LimitedSyncArgTask<>(taskDemo);
        syncArgTaskDemo.setMax(4); // 最大并发数
        syncArgTaskDemo.setCapacity(1000*1000); // 最大排队任务容量,不设置则没有限制

        // 提交100个任务
        for(int i=1;i<=100;i++){
            syncArgTaskDemo.submit(i);
        }

        // 等待任务执行完成后停止
        syncArgTaskDemo.stop();
        s_logger.info("\n{}", LimitedSyncArgTask.printMetric(syncArgTaskDemo, 0));
    }
}
```

## 异步任务示例
异步任务在结束时（无论正常结束或异常结束）都必须调用`onFinished.run()`，以表明任务完成。
否则视此任务还没有执行完毕，会一直占据并发数
```java
package test;

import com.incarcloud.concurrent.*;
import org.junit.Test;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

public class LimitedAsyncArgTaskTest {
    private static final Logger s_logger = LoggerFactory.getLogger(LimitedAsyncArgTaskTest.class);
    private final ScheduledExecutorService s_scheduler = Executors.newSingleThreadScheduledExecutor();

    @Test
    public void testAsyncDemo(){
        // 创建任务执行对象 和 异步任务逻辑
        LimitedAsyncArgTask<Integer> asyncTaskDemo = new LimitedAsyncArgTask<>((x, onFinished)->{
            s_logger.info("run async task for argument {}", x);
            // TODO: do your task logic here
            // ...

            // 用scheduler模拟异步任务在10ms后结束
            scheduler.schedule(()->{
                // 在异步任务结束时调用
                onFinished.run();
            },10, TimeUnit.MILLISECONDS);
        });
        asyncTaskDemo.setMax(2);

        // 排队1000个任务
        for(int i=1;i<=1000;i++){
            asyncTaskDemo.submit(i);
        }

        // 等待任务执行完成后停止
        asyncTaskDemo.stop();
        s_logger.info("\n{}", LimitedAsyncArgTask.printMetric(asyncTaskDemo, 0));
    }
}
```

更多示例及性能摘要输出请参考单元测试 https://github.com/InCar/incar-vault/tree/master/src/test/java/test