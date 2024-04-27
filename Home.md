# 遇到的疑惑

`virtio-sound`驱动的整体架构和一些`struct`定义已经写在了[src/device/sound.rs](https://github.com/muxinyu1/virtio-drivers/blob/master/src/device/sound.rs)，目前的疑惑在于，不知道应该为我的`virtio-sound`驱动实现什么方法。现在只是实现了`new()`方法。

我发现不同的`device`实现的方法名字都不同，每个`device`驱动提供的方法都是独特的，这些“应该被实现的方法”是基于经验判断的、还是有具体的手册参考呢？

我也在[virtio v1.2](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.pdf)中发现了一些看上去像是我应该实现的方法的东西，就是`Device Operation`，但是文档没有给出每个操作对应的函数的函数签名，所以我现在对于“应该实现什么方法”没有头绪。
![image](https://github.com/muxinyu1/virtio-drivers/assets/76441207/85ed7050-32b1-4ee4-9b20-8afa7913ed2e)
