# AutoInsight Windows 便携版

AutoInsight 用于整理 CSV／Excel 和浏览已有 PostgreSQL 数据，再进行关联、汇总和导出。

## 下载与启动

在 [发行页面](https://github.com/Sparks241/AutoInsight-Releases/releases) 选择所需版本的 `AutoInsight-版本-windows-x64.zip`。下载后完整解压到可写目录，双击 **启动.cmd**，浏览器会打开本机工作台。Windows 10／11 x64 无需另装 Python 或 Node.js。选择 Windows 便携附件，略过 GitHub 自动生成的 Source code.zip。

双击 **查看状态.cmd** 可查看实际版本、项目目录和日志位置。双击 **停止.cmd** 正常停止本版服务。

## 1.1.0

- 在“数据 → 从数据库开始”使用已有 PostgreSQL 表或视图。添加到项目时保留范围和引用，可直接进行筛选、分组和分析。
- 工作区四个区域可折叠，偏好保存在当前浏览器。
- 保留 CSV／Excel 本地处理和数据库入库路径。

已在本机隔离 Windows 11 环境验证独立解压、离线文件流程与 PostgreSQL 18.7。目标电脑和业务库权限仍需按实际环境核对。工作台不包含 PostgreSQL 服务、远程模型和 Streamlit 旧界面。

## 1.2.0 起

“设置 → 关于与更新”可检查正式发布、下载并安装签名版本。离线更新需要 Windows ZIP、`.update.json` 和 `.update.sig`。安装前先完成任务、核对待确认的数据库任务、保存编辑并关闭其他工作台页面。

程序版本保存在独立目录，固定启动入口和持久数据目录继续使用。数据格式不兼容时升级会停止。旧版首次升级仍按下文手动指定原数据目录。

## 从旧版试用

在旧版查看并备份完整数据目录，结束任务后正常停止。将新版解压到另一个程序目录，在命令提示符中运行 `run.cmd configure --data-root "原数据目录绝对路径" --port 8765`，再启动。使用其他端口时沿用实际值。启动会检查数据格式，遇到不兼容时请保留原程序与备份。已保存的数据库连接配置随数据目录保留，重启后重新输入密码。

## 许可

包内 `licenses/` 及 Python 依赖的 `*.dist-info` 包含许可说明。PostgreSQL 精确统计实现包含经授权适配的 DataAnalysisPipeline 0.3.1 `metrics.py`。便携包含可读取的 Python 实现。
