---
title: GPT-Image 绘图教程
icon: material-symbols:image-outline
order: 2
---

## 前置准备

GPT-Image 系列模型全部归在 **codex Pro 分组或者image 分组**，`gpt-image-2`、`gpt-image-2.5-flare`、`gpt-image-2.5-sunburst` 都在这个分组里，实时模型列表见TIMI CC 官网的模型广场。

参照 [创建令牌分组](/docs/register/4-token.html#%E8%BF%9B%E5%85%A5%E4%BB%A4%E7%89%8C%E7%AE%A1%E7%90%86) 教程创建令牌，**分组选择 `code Pro 分组或者image 分组`**。

::: tip 接口地址填哪个
接口地址填 `https://timicc.com`。下面所有示例都用这个地址。
:::

## 调用方式

OpenAI 官方把图片相关能力分成 Responses API、Images API、Chat Completions API 三类。TIMI CC 的 GPT-Image 模型只能走 Images API：

| API | 官方用途 | TIMI CC 支持情况 |
|-----|----------|----------------|
| Images API | 生成图片，也可以上传图片做编辑 | 支持，本文推荐方式 |
| Responses API | 把图片作为输入，或通过 `image_generation` 工具出图 | 不支持出图，请改用 Images API |
| Chat Completions API | 分析图片输入，输出文本或音频 | 不支持出图，`size`、`quality`、`output_format` 等参数不会按图片接口生效 |

两个接口分工很简单：**只写提示词就出图**用 `/v1/images/generations`，**要先上传一张图再改**用 `/v1/images/edits`。

### 文生图：`/v1/images/generations`

```bash
curl https://timicc.com/v1/images/generations \
  -H "Authorization: Bearer $TIMI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2",
    "prompt": "A watercolor fox in a misty forest",
    "n": 1,
    "size": "1024x1024"
  }'
```

将 `<YOUR_API_KEY>` / `$TIMI_API_KEY` 替换为你在「API 密钥」页面创建的密钥。

| 参数 | 是否必填 | 说明 |
|------|----------|------|
| `model` | 必填 | 填当前这个模型名。 |
| `prompt` | 必填 | 写清楚主体、场景、风格、比例，以及图上要出现的文字。 |
| `n` | 可选 | 生成张数，大于 0 的整数。不传按 1 张。 |
| `quality` | 可选 | 对应绘画页的三档，也可以传 `auto`。取值：`low`（快速）、`medium`（标准）、`high`（精细）、`auto`。 |
| `size` | 可选 | 常用尺寸：`auto`、`1024x1024`、`1536x1024`、`1024x1536`。也可以写自定义的宽x高，限制见下方。 |
| `output_format` | 可选 | 图片格式。网关原样转发，兼容性最好用 `png`。取值：`png`、`jpeg`、`webp`。 |
| `output_compression` | 可选 | `0` 到 `100`。`output_format` 为 `jpeg` 或 `webp` 时生效。 |
| `background` | 可选 | 背景。这几档都会转给上游，不传按上游默认。取值：`auto`、`opaque`、`transparent`。 |
| `moderation` | 可选 | 安全审核强度，不改变画面风格。不确定就别传。取值：`auto`、`low`。 |
| `stream` | 可选 | 设为 `true` 时按流式返回，不传就等整张图完成。 |
| `partial_images` | 可选 | 配合 `stream` 使用，表示先返回几张中间图。 |
| `style` | 可选 | 旧参数。`gpt-image-2` 系列不用传，传了网关仍会转发。 |

绘画页收的自定义尺寸：宽和高都是 16 的倍数，宽高比在 1:3 到 3:1 之间，单边不超过 3840，总像素在 655360 到 8294400。网关会把你写的尺寸原样转发出去。计费按实际返回的图片尺寸分档，多张时取最高档；上游没返回尺寸时按你传的尺寸算；两者都判断不出（比如不传或传 `auto`）时按 2K 计费。

### 图片编辑：`/v1/images/edits`

JSON 用 `images` 数组，每一项带 `image_url`，可以是图片地址或 data URL。multipart 上传时字段名是 `image`。

```bash
curl https://timicc.com/v1/images/edits \
  -H "Authorization: Bearer $TIMI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2",
    "prompt": "Add a red scarf to the fox",
    "images": [
      {
        "image_url": "https://example.com/source.png"
      }
    ],
    "size": "1024x1024"
  }'
```

将 `<YOUR_API_KEY>` / `$TIMI_API_KEY` 替换为你在「API 密钥」页面创建的密钥。

| 参数 | 是否必填 | 说明 |
|------|----------|------|
| `images` / `image` | 必填 | JSON 用 `images` 数组，每一项带 `image_url`，可以是图片地址或 data URL。multipart 上传时字段名是 `image`。不支持 `file_id`。单个文件不超过 50MB。 |
| `mask` | 可选 | 局部修改时再传。PNG 里透明的地方表示允许改动的位置，不传就按整图编辑。JSON 用 `mask.image_url`，multipart 字段名是 `mask`。不支持 `file_id`。 |
| `model` | 必填 | 填当前这个模型名。 |
| `prompt` | 必填 | 写清楚保留什么、改什么、最终要什么效果。 |
| `n` | 可选 | 生成张数，大于 0 的整数。不传按 1 张。 |
| `quality` | 可选 | 对应绘画页的三档，也可以传 `auto`。取值：`low`（快速）、`medium`（标准）、`high`（精细）、`auto`。 |
| `size` | 可选 | 同文生图。常用尺寸：`auto`、`1024x1024`、`1536x1024`、`1024x1536`。 |
| `output_format` | 可选 | 图片格式。网关原样转发，兼容性最好用 `png`。取值：`png`、`jpeg`、`webp`。 |
| `output_compression` | 可选 | `0` 到 `100`。`output_format` 为 `jpeg` 或 `webp` 时生效。 |
| `background` | 可选 | 背景。这几档都会转给上游，不传按上游默认。取值：`auto`、`opaque`、`transparent`。 |
| `moderation` | 可选 | 安全审核强度，不改变画面风格。不确定就别传。取值：`auto`、`low`。 |
| `stream` | 可选 | 设为 `true` 时按流式返回，不传就等整张图完成。 |
| `partial_images` | 可选 | 配合 `stream` 使用，表示先返回几张中间图。 |
| `input_fidelity` | 可选 | `gpt-image-2` 系列不要传，官方不接受这个参数。其他模型是否生效看线路，部分线路会忽略它。 |
| `style` | 可选 | 旧参数。`gpt-image-2` 系列不用传，传了网关仍会转发。 |

### 返回结果

正常出图会返回图片下载地址：

```json
{
  "created": 1776923999,
  "data": [
    {
      "url": "https://timicc.com/file_download/xxxxxxxx-xxxx",
      "revised_prompt": "..."
    }
  ]
}
```

访问返回的 `url` 就能下载图片。`revised_prompt` 是模型实际使用的改写后提示词，看到它是正常现象。

个别线路不给 `url`，而是直接返回 Base64 数据：

```json
{
  "created": 1776923999,
  "data": [
    {
      "b64_json": "iVBORw0KGgoAAAANSUhEUgAA...",
      "revised_prompt": "..."
    }
  ]
}
```

这时需要自己把 `b64_json` 解码成图片文件。

## 在 Codex 中使用

Codex 的生图能力来自内置技能 `$CODEX_HOME/skills/.system/imagegen`（Windows 上是 `C:\Users\你的用户名\.codex\skills\.system\imagegen`），它有两套模式：

- **内置 `image_gen` 工具（默认）**：按技能自己的说明，这条路径不需要 `OPENAI_API_KEY`，也不用你填接口地址。
- **CLI 兜底 `scripts/image_gen.py`**：真正去调 Image API，需要 `OPENAI_API_KEY` 和网络。

所以在 TIMI CC 上直接让 Codex「帮我画张图」，走的是内置工具，请求根本不会发到我们的 Images API。正确做法是让它照抄这个技能里的 CLI 脚本、把接口指到 TIMI CC —— 内置文件不要改（技能里明确禁止修改 `image_gen.py`），所以下面直接复制一份出来单独用。

### 一次性配置

不用改内置的 `imagegen`，也不用动 `AGENTS.md`：让 Codex 给自己**新建一个生图技能**就行，只粘一次。

::: warning 粘之前先把 key 换掉
提示词里的 `OPENAI_API_KEY=sk-在这里粘贴你的codex pro分组或者image分组key` 是一行**占位文本**，要把 `sk-在这里粘贴…` 整段换成你自己的 `image` 分组令牌key（就是[创建令牌分组key](/docs/register/4-token.html#%E8%BF%9B%E5%85%A5%E4%BB%A4%E7%89%8C%E7%AE%A1%E7%90%86)那一步复制到的、`sk-` 开头那串）。不替换就直接粘，Codex 会拿这串占位文字去请求，必然鉴权失败。
:::

```text:no-line-numbers
给我新建一个生图技能，别改内置的 imagegen。

技能目录：~/.codex/skills/timicc-imagegen/
1. 把内置技能的 scripts/image_gen.py 原样复制过来，不要修改它。
2. 写 .env：
   OPENAI_BASE_URL=https://timicc.com
   OPENAI_API_KEY=sk-在这里粘贴你的codex pro分组或者image分组key
3. 写 SKILL.md：frontmatter 的 description 要写明
   「用户要生成或编辑图片时用本技能，走 TIMI CC 的 Images API，
   优先于内置 image_gen 工具」；
   正文写清：跑 scripts/image_gen.py，先 source 同目录 .env，
   默认模型 gpt-image-2，输出到 output/imagegen/，
   命令超时按 600 秒算。

建好后用 --dry-run 验证一次，把请求体给我看。
```

::: tip 密钥会不会留在聊天记录里
会留一次——提示词里带的是明文。介意的话先把 `.env` 自己建好，再让 Codex 只做第 1、3 步；或者配完把这条会话删掉。
:::

建好后 Codex 会回一份清单，技能目录、`SKILL.md`、`.env`、执行脚本都在里面：

![](/assets/image/Paint/gpt-image-2/codex-skill.webp)

之后**新会话里直接说「帮我画一张……」就行**——Codex 每个会话都会带上技能列表，`description` 里写明了画图就走这个技能，不用再贴提示词，密钥也跟着技能目录走。下面就是一个新开的会话：

![](/assets/image/Paint/gpt-image-2/codex-newchat.webp)

::: tip 三个细节
- 脚本要靠 `openai` SDK 发请求，环境里没有就 `pip install openai`。
- **脚本是按 `b64_json` 落盘的**：如果这次接口返回的是图片 `url`（我们这边有渠道只给 url），脚本解不出来。这时让 Codex 用 curl 按同样的请求体取 `data[0].url` 下载即可，别去改脚本。
- **用 2.5 模型时尺寸会被脚本拦住**：脚本只对 `gpt-image-2` 放开自定义尺寸，`gpt-image-2.5-flare`、`gpt-image-2.5-sunburst` 的 `--size` 只能用 `1024x1024`、`1536x1024`、`1024x1536`、`auto`。
:::

::: warning 沙盒与代理
1. **沙盒没有网络**：Codex 默认不给命令网络权限，脚本会直接连不上接口。`~/.codex/config.toml` 里至少要有下面这段；改完重启 Codex。

```toml
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = true
```

2. **代理会掐断长连接**：出图请求比聊天请求慢得多，代理在 60 秒左右主动断连时会表现为超时或空响应。把接口域名 `timicc.com` 加进直连或白名单，规则写法和文末 Cherry Studio 那节一致。
:::

<!-- ## 在 Cherry Studio 中使用

1. 参照 [创建令牌分组](/docs/register/4-token.html#%E8%BF%9B%E5%85%A5%E4%BB%A4%E7%89%8C%E7%AE%A1%E7%90%86) 一章的教程，创建**令牌分组**为 `image` 的令牌。提交后会弹出完整密钥，点右侧复制按钮复制到剪切板（只显示一次）。

2. 访问 [Cherry Studio](https://www.cherry-ai.com/) 官网下载并安装软件。

3. 打开 Cherry Studio，进入 `设置` → `模型服务`，点击 `添加`，选 `自定义提供商`。

4. 在「添加自定义提供商」窗口里填三处（名字随意，这里用 `TIMI CC`）：

   - `提供商名称`：`TIMI CC`
   - `API 密钥`：粘贴第 1 步复制的 `image` 分组令牌
   - `端点设置` 里除了默认的 `OpenAI`，还要把 `图像生成 Base URL` 和 `图像编辑 Base URL` 都填成 `https://timicc.com`

   填完这两个地址，窗口里会直接显示实际请求路径：`https://timicc.com/v1/images/generations` 和 `https://timicc.com/v1/images/edits`。确认无误后点 `添加`。

![](/assets/image/Paint/gpt-image-2/01.webp)

5. 保存后会直接弹出「选择模型」窗口，勾选 `GPT-Image-2`、`GPT Image 2.5 Flare`、`GPT Image 2.5 Sunburst`，再点 `添加所选模型`。

![](/assets/image/Paint/gpt-image-2/02.webp)

6. 回到提供商页面核对三项：`API 密钥` 已保存、`API 地址` 是 `https://timicc.com`、`模型` 列表里能看到刚添加的模型。模型少了就点 `同步模型` 再选一次。

![](/assets/image/Paint/gpt-image-2/03.webp)

7. 回到 `启动台`，在 `应用` 里点 `绘画`。

![](/assets/image/Paint/gpt-image-2/04.webp)

8. 进入绘画页：挑一个模板作为起点，或直接在下方描述框写提示词（也可以上传图片做编辑）。底部确认模型是 `GPT Image 2.5 Flare` 这类 GPT-Image 模型。

![](/assets/image/Paint/gpt-image-2/05.webp)

9. 点发送开始生成，出图后可以点 `收起提示词` 查看整张图。

![](/assets/image/Paint/gpt-image-2/06.webp)

::: tip 使用建议
- `API 地址` 和两个图像端点都填 `https://timicc.com` 即可，Cherry Studio 会自己拼兼容路径，不用手动补 `/v1`。
- 模型列表里没有想要的模型，先点 `同步模型` 刷新；还是画不出来，回头检查 `图像生成 Base URL`、`图像编辑 Base URL` 有没有填。
- 在普通对话页直接调 GPT-Image 模型时，建议关掉 `流式输出`；用 `绘画` 应用则不用额外处理。
:::

### 可能出现的问题

如果 Cherry Studio 弹出 `Failed to fetch`，通常是请求连接被中断，可能和本机代理或网络有关。先确认 Cherry Studio 能正常访问 `https://timicc.com`，再重试。

![](/assets/image/Paint/gpt-image-2/07.webp)

如果弹出 `Unexpected token '<', "<html><h"... is not valid JSON`，说明请求过程中收到了 Cloudflare 之类的页面内容，客户端按 JSON 解析就报错了。直接重试，或稍后再生成一次。

![](/assets/image/Paint/gpt-image-2/08.webp)

## 特别注意：长连接与代理设置

不管是用 API 直连还是在 Cherry Studio 里用，图片生成都比普通聊天慢得多——编辑模式、高清质量、高分辨率尤其明显。本机代理、网络工具或中间网关如果限制长连接，可能在 60 秒左右主动断开，表现为请求超时、没有返回内容，或者客户端提示 `Failed to fetch`。

下面以在 Cherry Studio 里上传图片做编辑为例：长连接被中断时，程序直接弹 `Failed to fetch`；开发者工具里能看到 `edits` 请求停在 1 分钟左右。直接调 API 时提示形式不同，但原因一样，都是连接在出图完成前被掐断。

![](/assets/image/Paint/gpt-image-2/09.webp)

确认是代理导致的，就把接口域名加进代理工具的直连或白名单规则。不同代理软件入口不一样，核心是加一条类似 `domain:timicc.com` 的规则。

![](/assets/image/Paint/gpt-image-2/10.webp)

放行之后，同类请求就能等更久并正常返回：下图中请求在约 1.6 分钟后拿到图片。分辨率更高、质量更高时，时间还会更长。想少踩网络问题，绘图请求尽量直连 `timicc.com`，不要走会限制长连接的代理或中转。

![](/assets/image/Paint/gpt-image-2/11.webp) -->
