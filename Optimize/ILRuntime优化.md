# ILRuntime优化

## [1.ILRuntime官方的性能优化建议](https://ourpalm.github.io/ILRuntime/public/v1/guide/performance-optimization.html)

## [2.其他建议]


* out 无法使用枚举
* foreach有gc性能瓶颈，尽量使用for，hotfix不要使用
* 空Update也耗时
* Dictionary的key不要使用int类型，否则无法序列化
* 结构体强转，在手机上可能有问题

