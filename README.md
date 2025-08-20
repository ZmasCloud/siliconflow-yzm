# siliconflow-yzm
基于坤坤流动的验证码ai


基于 OpenAI 的验证码识别辅助工具，支持滑块验证码与点击验证码的自动化坐标识别

[ ](https://img.shields.io/badge/Python-3.7.1%2B-blue)

[图片]https://img.shields.io/badge/License-MIT-green

一、项目简介

silenflow-yzm 是一个轻量级验证码识别辅助模块，通过调用 OpenAI 接口实现对滑块验证码（滑动拼图）和点击验证码（点选图片）的自动化分析。核心功能包括：

• 类型判断：识别验证码类型（滑块=1，点击=2）。

• 滑块坐标获取：返回滑块目标滑动位置 (x, y)。

• 点击坐标获取：返回需点击的坐标列表 [(x1,y1), (x2,y2)]。

二、环境要求

• Python 版本：3.7.1 及以上（推荐 3.8+）。

• 依赖库：仅需安装 openai（用于调用 OpenAI 接口）。

三、安装与使用

1. 安装依赖

pip install openai


2. 快速使用示例

以下是从加载图片到获取坐标的完整流程：

from siliconflow_yzm import leixing, huakuai, dianji

# 替换为你的验证码图片 Base64 编码（带/不带头部均可）
# 示例：data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD...
base64_image = "你的图片Base64编码"

# 步骤1：判断验证码类型（1=滑块，2=点击）
captcha_type = leixing(base64_image)
print(f"验证码类型：{captcha_type}")  # 输出：1 或 2

# 步骤2：根据类型获取坐标
if captcha_type == 1:
    # 滑块验证码：获取目标位置
    x, y = huakuai(base64_image)
    print(f"滑块需滑动至坐标：({x}, {y})")  # 输出：(300, 200)
elif captcha_type == 2:
    # 点击验证码：获取所有点击位置
    click_coords = dianji(base64_image)
    print(f"需点击的坐标列表：{click_coords}")  # 输出：[(100, 150), (200, 300)]


四、核心 API 说明

1. leixing(base64_image: str) -> int

• 功能：判断验证码类型（滑块/点击）。

• 参数：

  ◦ base64_image：验证码图片的 Base64 编码字符串（支持带头部 data:image/xxx;base64, 或纯数据部分）。

• 返回值：

  ◦ 1：滑块验证码。

  ◦ 2：点击验证码。

2. huakuai(base64_image: str) -> tuple[int, int]

• 功能：获取滑块验证码的目标滑动坐标。

• 参数：

  ◦ base64_image：滑块验证码图片的 Base64 编码（需与 leixing() 传入的图片一致）。

• 返回值：元组 (x, y)，表示滑块需滑动到的目标坐标（基于 512x512 图片尺寸的绝对坐标）。

3. dianji(base64_image: str) -> list[tuple[int, int]]

• 功能：获取点击验证码的所有需点击坐标。

• 参数：

  ◦ base64_image：点击验证码图片的 Base64 编码（需与 leixing() 传入的图片一致）。

• 返回值：列表 [(x1, y1), (x2, y2), ...]，每个元组表示一个需点击的坐标（基于 512x512 图片尺寸的绝对坐标）。

五、注意事项

1. 网络要求

需确保能正常访问 OpenAI 接口地址 https://api.siliconflow.cn/v1（无特殊网络限制）。

2. API 密钥配置

• 需在代码中替换 a.py 内置的示例密钥（sk-thpvzveuyvyqxvsqqppctxuzqzxdqiphxbulxpwymtmgogdy）为你自己的有效密钥（点击获取(https://console.siliconflow.cn/)）。

3. 图片格式要求

• Base64 字符串需为图片的完整编码（支持 JPG、PNG 等常见格式）。

• 建议使用高分辨率原图（512x512 最佳），模糊或压缩过度的图片可能影响识别准确率。

4. 异常处理

• 若接口调用失败（如网络问题、密钥错误），函数会抛出 ValueError，建议使用 try...except 捕获异常：

try:
    captcha_type = leixing(base64_image)
except ValueError as e:
    print(f"类型判断失败：{e}")


六、许可证

本项目采用 MIT 开源协议(LICENSE)，允许自由使用、修改和分发，只需保留版权声明。


------

提示：若有功能优化或问题反馈，欢迎提交 Issue 或 PR！

项目仓库：https://github.com/ZmasCloud/siliconflow-yzm(https://github.com/ZmasCloud/siliconflow-yzm)
