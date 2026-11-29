---
license: mit
tags:
  - 本地推理
  - Windows
  - llama.cpp
  - Electron
  - OpenAI兼容
---

> 本仓库在 GitHub 镜像发布；模型权重不在本仓库，见 README 中指向魔搭模型仓库的链接。

# llama.cpp 客户端（b11149）· 本地大模型桌面客户端

> **⬇️ 安装包在 GitHub Releases**：[**llama.cpp-Client-Setup-0.2.0.exe**](https://github.com/masteramoliu/kunlun-fashi-llamacpp-engine/releases/latest/download/llama.cpp-Client-Setup-0.2.0.exe)　约 599.3 MB（628,443,564 字节）　sha256 `7934EA73…`
>
> 备用镜像（魔搭）：`https://www.modelscope.cn/models/masteramo/kunlun-fashi-llamacpp-engine/resolve/master/llama.cpp-Client-Setup-0.2.0.exe`；校验值见仓库内 [SHA256SUMS.txt](SHA256SUMS.txt)。
>
> 命令行续传：`curl.exe -L -C - -O "https://github.com/masteramoliu/kunlun-fashi-llamacpp-engine/releases/latest/download/llama.cpp-Client-Setup-0.2.0.exe"`

> **0.2.0 更新（2026-11-26）**
> 1. **修好了“点下载模型没反应/失败”**：原因是客户端请求没带浏览器 User-Agent，魔搭 CDN 直接回 HTTP 403。现已带上 UA + Referer，下载正常；同时对 403/404 给中文提示，下载完成校验字节数，不完整会保留 `.part` 继续续传。
> 2. **软件名去掉“昆仑法师”**：程序名、安装包名、窗口标题、快捷方式统一叫 `llama.cpp 客户端`，品牌只作为软件内的标注保留。
> 3. **界面内嵌公众号二维码**：左侧导航底部扫码即可关注「昆仑法师」。
**把本地大模型包装成 OpenAI 兼容服务的 Windows 桌面客户端。随包自带 llama.cpp 引擎（b11149，含 CUDA 后端），点两下就有一个能用的本地模型接口。**

配套模型：[**masteramo/qwen36-35b-a3b-fp8**](https://www.modelscope.cn/models/masteramo/qwen36-35b-a3b-fp8)（Qwen3.6-35B-A3B-FP8 的 Q8_0 GGUF，35.21 GB）—— 客户端可以一键从该仓库下载、断点续传、自动识别。

![控制台界面](fashi_ui.png)

---

## 一、它解决什么问题

llama.cpp 本身很好用，但命令行参数对一个只想用模型的人来说太陡：`-ngl` 该给几层、MoE 专家要不要丢 CPU、上下文开多大才不炸显存、MTP 投机解码怎么开 —— 每一项都有代价。

这个客户端把这些都收进界面：

- **不用拼参数** —— 引擎路径、端口、上下文、`-ngl`、`--n-cpu-moe`、MTP 全部由程序统一生成，默认值是按本机实测调出来的，不是拍脑袋。
- **模型可视化管理** —— 自动扫描 `C:\lcj` 下的 GGUF / basalt 文件，区分"能加载的模型"和"别的引擎的模型包"（`.basalt` 会灰显，不会被误加载）。
- **服务生命周期可控** —— 启动 / 停止 / 重启、健康轮询、日志落盘、显存与延迟实时指标。
- **关窗不掉缓存** —— 关闭窗口默认隐藏到托盘，服务继续跑，前缀缓存保留；要从托盘「退出」才是真正停止。
- **WorkBuddy 一键配置** —— 「WorkBuddy 配置」页自动带出真实的 base URL、模型名、API Key 提示，复制粘贴即可接入。

---

## 二、技术构成

| 部件 | 说明 |
|---|---|
| 推理引擎 | **llama.cpp 0.5.0-dev（build 11149，commit d2e54583c）**，Clang 20.1.8 编译，Windows x86_64，随包约 706 MB |
| GPU 后端 | CUDA 13（`ggml-cuda.dll`、`cublasLt64_13.dll`、`cudart64_13.dll`），另带全套 CPU 变体（zen4 / sapphirerapids / alderlake 等） |
| 客户端 | Electron 31 + React 18 + MUI，TypeScript 全量类型检查，MIT 许可 |
| 配套模型 | Qwen3.6-35B-A3B-FP8（MoE，A3B 激活），Q8_0 量化 GGUF，**35.21 GB** |
| 对外协议 | OpenAI 兼容：`/v1/chat/completions`、`/v1/models` |

### 默认启动参数（T0 实测确定，界面可改）

```
-m <gguf 绝对路径> --alias Qwen3.6-35B-A3B-FP8-q8_0
-c 65536 -ngl 41 --n-cpu-moe 41 --parallel 1 --cache-prompt
--port 8081 --host 127.0.0.1
--spec-type draft-mtp --spec-draft-n-max 4 --spec-draft-p-min 0.75 --device-draft CUDA0
```

翻译成人话：**64K 上下文，41 层放显卡、MoE 专家丢给 CPU**，单槽位，开前缀缓存，再叠加**内嵌 MTP 投机解码**（最多 4 个草稿 token、接受阈值 0.75）。

> 参数名是按引擎 `--help` 实测核对的，踩过的坑写在下面「常见问题」里（比如不存在 `-p`，必须用 `--port`；`--draft` 是投机 token 数而不是模型路径）。

---

## 三、文件清单

| 文件 | 说明 |
|---|---|
| `llama.cpp-Client-Setup-0.2.0.exe` | **安装包，599.3 MB（628,443,564 字节）**，NSIS，内嵌引擎，无需另装 CUDA 运行时；默认装到当前用户程序目录，快捷方式名 `llama.cpp 客户端` |
| `fashi_ui.png` | 控制台界面截图（服务运行中，MTP 已生效） |
| `SHA256SUMS.txt` | 校验值 |

安装包 SHA256：

```
7934EA7363B2C086E2358B0320B4D889263998A3877C5EEC2FBF184F836E7644
```

---

## 四、安装

1. 下载上面的 exe，双击。
2. 安装向导可选安装目录（不是强制装 C 盘），自动创建**桌面**和**开始菜单**快捷方式。
3. 装完直接启动，主界面「控制台」。

**安装包不含模型权重**（模型 35 GB 单独下载，见下一节）。

### 硬件要求

| 项 | 最低 | 实测机器 |
|---|---|---|
| 显卡 | NVIDIA，显存 ≥ 8 GB（可降到 `-ngl 0` 纯 CPU 跑） | RTX 5060 Ti 16 GB |
| 内存 | 32 GB | 64 GB |
| 硬盘 | 模型盘预留 40 GB | SSD |
| 系统 | Windows 10/11 x64 | Windows 11 |

推荐模式（`-ngl 41 --n-cpu-moe 41`）**显存只占 5.5~5.8 GB**，剩下的专家权重放内存 —— 这就是 MoE 模型的好处：35B 的参数量，只激活 3B 量级，显存压力比同尺寸稠密模型小得多。

---

## 五、首次使用（含模型下载）

1. 启动客户端。
2. 进入「**模型库**」→ 点「**扫描本地模型**」。
   - `C:\lcj\qwen3.6-35b-a3b-fp8\Qwen3.6-35B-A3B-FP8-q8_0.gguf` 已存在 → 自动识别，标记"推荐 / Q8_0"
   - 没有 → 点「**下载推荐模型 Q8_0**」，从 [masteramo/qwen36-35b-a3b-fp8](https://www.modelscope.cn/models/masteramo/qwen36-35b-a3b-fp8) 下载到 `C:\lcj`，**支持断点续传**（临时文件 `.part`，完成后原子落盘，不会留下半个坏文件）
3. 在模型库把目标模型「**设为当前模型**」。
4. 回「**控制台**」→ 点「**启动服务**」，状态灯变「运行中」，`MTP 已生效` 徽标出现即表示投机解码已开。
5. 打开「**WorkBuddy 配置**」页，按三要素接入（见下节）。

> 模型文件也可以手工放进 `C:\lcj`，扫描会自动发现。`.basalt` 格式是另一个引擎（Basalt）的模型包，本引擎不会加载，会灰显。

---

## 六、接入 WorkBuddy（三要素）

服务启动后监听 `http://127.0.0.1:8081`：

| 字段 | 填什么 |
|---|---|
| base URL | `http://127.0.0.1:8081/v1` |
| 模型名 | `Qwen3.6-35B-A3B-FP8-q8_0`（取自当前模型的原始文件名，去扩展名） |
| API Key | **留空**（本机服务没有设 `--api-key`） |

步骤：WorkBuddy → 设置 → 自定义模型 → 添加 OpenAI 兼容模型 → 填上述三项 → 保存 → 选它开始对话。

「WorkBuddy 配置」页里这三项都是**一键复制**，且会随当前模型自动变化，不用手抄。

**注意**：界面上「接口地址」显示的是完整端点 `http://127.0.0.1:8081/v1/chat/completions`，但填进客户端的是 **base URL**（到 `/v1` 为止），客户端自己会补后半段。填重了就是 404。

---

## 七、MTP 投机解码

设置页「启用内嵌 draft-mtp」默认开启。日志里出现 `creating MTP draft context` 即生效，Dashboard 显示接受率（accepted/generated）。

| 状态 | 参数 |
|---|---|
| 开启 | `--spec-type draft-mtp --spec-draft-n-max 4 --spec-draft-p-min 0.75` |
| 关闭 | 去掉以上三项（等价 `--spec-type none`） |

实测接受率 **0.89~0.96**，这是它比同类配置快的最主要原因。切换 MTP 会自动重启服务（换参数必须重启）。

> 别拿同一个 GGUF 当"外部草稿模型"：T0 实测二次加载时 KV cache 申请 1280 MiB 直接失败 OOM。内嵌 MTP 才是对的路子。

---

## 八、实测性能（T0 基线）

条件：27K prompt token + 96 completion token，取前缀命中后的第 2/3 次请求；RTX 5060 Ti 16 GB + 64 GB 内存。

| 配置 | 稳态 decode |
|---|---|
| 无 MTP，`-ngl 14` | 12.4 tok/s |
| 无 MTP，`-ngl 41 --n-cpu-moe 41` | 32.6 tok/s |
| **draft-mtp + `-ngl 41 --n-cpu-moe 41`** | **43.9 tok/s** |

- 冷缓存 prefill：**83~90 秒**（对 27K token 前缀的首轮，正常）
- 前缀命中后：**0.09~0.27 秒**
- MTP 接受率：**0.89~0.96**
- 显存：**5.5~5.8 GB**；进程内存：服务跑满 64K 上下文时实测约 **37 GB**

---

## 九、和「Basalt」的区别

同一套本地推理生态里有两条路线，按你要跑的模型选：

| | **本仓库（llama.cpp）** | [Basalt](https://github.com/masteramoliu/kunlun-basalt-engine) |
|---|---|---|
| 引擎 | llama.cpp b11149 + CUDA 13 | Basalt 0.5.0 |
| 模型 | Qwen3.6-35B-A3B-FP8（Q8_0 GGUF，35 GB） | Qwen3.8-Flash-Next（NVFP4-DQ6K，122.6 GB `.basalt`） |
| 接口 | `127.0.0.1:8081/v1`，模型名 `Qwen3.6-35B-A3B-FP8-q8_0` | `127.0.0.1:8080/v1`，模型名 `kunlun-basalt` |
| 速度 | 43.9 tok/s（开 MTP） | 25.7 tok/s |
| 显存/内存 | 5.5~5.8 GB 显存 + 约 37 GB 内存 | 约 9 GB 显存 + 33~40 GB 内存 + SSD 流式 |
| 形态 | Electron 桌面客户端（托盘常驻） | 单文件 GUI 控制台 |

**两个不能同时满负荷跑。** 64 GB 内存装不下：本服务常驻约 37 GB，basalt 引擎还要 33~40 GB。要换着用就一个先停。而且 basalt 占显存约 15.7 GB，本客户端在 GPU 模式下也会抢显存 —— 错峰使用最稳。

---

## 十、常见问题

**Q：第一次回答特别慢，是不是出问题了？**
不是。冷缓存要对约 27K token 的前缀做 prefill，实测 83~90 秒；第二次起命中前缀缓存，TTFT 掉到 0.1 秒级。别关「启用前缀缓存」。

**Q：前缀缓存为什么没生效？**
三个条件缺一不可：启动参数带 `--cache-prompt`、请求体带 `cache_prompt: true`、期间没有换模型或改上下文参数。**重启服务会清空缓存**，这是设计如此。

**Q：WorkBuddy 连不上？**
依次查：服务是不是「运行中」→ 8081 端口有没有被占 → base URL 是不是以 `/v1` 结尾（别带 `/chat/completions`）→ 模型名是否与控制台「接口地址」卡片下那行完全一致。

**Q：和别的本地模型能共存吗？**
软件之间不会互相杀进程，但显存和内存是硬约束。basalt 引擎占 15.7 GB 显存，同时开就只能给本引擎降 `-ngl`，速度会掉到 12 tok/s 甚至更低。

**Q：`.basalt` 文件为什么是灰的？**
那是 Basalt 引擎的模型包格式，llama.cpp 读不了。本引擎只认 GGUF。

**Q：能换模型吗？**
可以。模型库扫描到即用，参数按模型规模在设置页调（`-ngl`、`--n-cpu-moe`、上下文）。模型名会自动跟着文件名走，不用手动改别名。

---

## 十一、许可与致谢

- 本客户端与安装包：**MIT License**（作者：昆仑法师）
- **llama.cpp**：MIT，上游项目 ggml-org/llama.cpp，随包版本 b11149
- **OpenMP 运行时**：LLVM OpenMP（Apache-2.0 with LLVM exceptions），见包内 `LICENSE-LLVM-OpenMP`
- 配套模型 **Qwen3.6-35B-A3B-FP8**：Apache-2.0，见 [模型仓库](https://www.modelscope.cn/models/masteramo/qwen36-35b-a3b-fp8)

本软件不附带模型权重，首次使用时从上述模型仓库下载。仅供个人本地使用，请遵守上游模型许可条款。
