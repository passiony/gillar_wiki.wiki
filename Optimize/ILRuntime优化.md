## ILRuntime优化

* out 无法使用枚举
* foreach有gc性能瓶颈，hotfix不要使用
* Dictionary的key不要使用int类型，否则无法序列化
* 结构体强转，在手机上可能有问题