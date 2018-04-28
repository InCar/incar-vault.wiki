# Helper class
辅助用途静态方法,所有方法皆为线程安全

## printStackTrace
把异常的栈信息转换为字符串形式，以方便日志输出。内部共享了一个StringBuilder对象，因此不宜过于频繁的调用。