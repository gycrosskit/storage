# @gycrosskit/storage-native

提供纯 ArkTS MMKV 驱动和 C++17 桥头文件。`1.0.0` 已发布到受管私有 OHPM；本轮 `1.0.1` 候选将最低 HarmonyOS 版本降至 API20（6.0.0），target 保持 API22（6.0.2），不改变驱动、存储格式或 MMKV 2.4.3 依赖。SDK 打包、产物最低版本与消费尚待验证。

配置受管私有 Registry 的 scope 与认证后，按精确版本安装；以下候选尚未发布：

```sh
ohpm install @gycrosskit/storage-native@1.0.1
```

宿主以应用级实例持有 `NativeMmkvStorage`，显式注入原 `filesDir/mmkv` 与 `cacheDir`。安装函数由宿主提供，组件不依赖 Shared、Renderer 或宿主专用符号。桥头文件随包位于 `src/main/resources/rawfile/native/gyc_storage_bridge.h`。

完整合同与接线以仓库的[功能与平台差异](https://github.com/gycrosskit/storage/blob/main/docs/功能与平台差异.md)、[接入指南](https://github.com/gycrosskit/storage/blob/main/docs/接入指南.md)和[开发与验证](https://github.com/gycrosskit/storage/blob/main/docs/开发与验证.md)为准。

私有 OHPM 发布与消费验收遵循[组件发布流程](https://github.com/gycrosskit/.github/blob/main/docs/发布流程.md)。

Apache-2.0，见 [LICENSE](LICENSE)；官方 MMKV 的许可证由其依赖包提供。
