[文档](https://help.smartchart.cn/) \|
[在线体验](https://www.smartchart.cn/) \|
[Gitee](https://gitee.com/smartchart/smartchart) \|
[GitHub](https://github.com/JohnYan2017/SmartCharts) \|
[Wiki](https://gitee.com/smartchart/smartchart/wikis/pages) \|
[English](README-EN.md)

<p align="center">
	<a href="https://www.smartchart.cn"><img src="https://help.smartchart.cn/smartviplogo.png" width="45%"></a>
</p>
<p align="center">
	<strong>AI 原生的一体化数据应用平台</strong>
</p>
<p align="center">
	智能问答 · 智能体开发 · 数据可视化 · 3D 大屏 · 中国式报表 · 低代码业务应用
</p>
<p align="center">
	<a href="https://www.smartchart.cn">https://www.smartchart.cn</a>
</p>

<p align="center">
	<img src="https://img.shields.io/badge/Release-V8.1-green.svg" alt="Release">
	<a target="_blank" href="https://www.python.org/downloads/release/python-312/">
		<img src="https://img.shields.io/badge/Python-3.9%2B-green.svg" alt="Python" />
	</a>
	<a href="LICENCE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License"></a>
	<a href="https://gitee.com/smartchart/smartchart/members"><img src="https://gitee.com/smartchart/smartchart/badge/fork.svg?theme=dark" alt="fork"></a>
	<a href="https://gitee.com/smartchart/smartchart/stargazers"><img src="https://gitee.com/smartchart/smartchart/badge/star.svg?theme=dark" alt="star"></a>
	<a target="_blank" href="https://github.com/JohnYan2017/Echarts-Django">
		<img src="https://img.shields.io/github/stars/JohnYan2017/Echarts-Django.svg?style=social" alt="github star"/>
	</a>
</p>
<p align="center">
	<a href="https://qm.qq.com/cgi-bin/qm/qr?k=eC34KwVvEtMvfh8Zyn1RSfYlzZvuvm7i&jump_from=webapi"><img src="https://img.shields.io/badge/QQ群-476715246-orange"/></a>
	<a target="_blank" href="https://www.smartchart.cn"><img src="https://img.shields.io/badge/Author-John%20Yan-ff69b4.svg" /></a>
	<a target="_blank" href="https://www.smartchart.cn"><img src="https://img.shields.io/badge/Copyright%20-@smartchart.cn-%23ff3f59.svg" /></a>
</p>

---

## 简介

SmartChart 是一个 AI 原生的一体化数据应用平台，基于 Python + Django 构建，集智能问答、智能体开发、数据集开发、ECharts 图形配置、布局拖拽、CRUD 业务页面与权限管理于一体。会写 SQL（或 Python）就能搭建数据大屏、仪表盘和业务系统。

平台已在 **5000+** 企业使用，核心项目在多家上市公司稳定运行 **5 年+**。

> 自 v8.0 起产品全面 AI 化（smartAi）：旧版顶部菜单改为「首页工作台 + 页面右下角 SC 开发面板」，数据集、图形、模板三个编辑器都内置 AI 助手。

## 核心能力

| 领域 | 能力 |
| :--- | :--- |
| **AI 原生开发** | 首页智能问答，数据集 / 图形 / 模板三处 AI 助手；生成 SQL、建表语句、ECharts 配置和页面代码，先审阅再写回，可撤销 |
| **智能体应用** | 智能体、技能、组件、接口都是一种数据集；用 `{"tool":...}` 调用技能，Python 编排串联模型、SQL、写库与外部接口；支持读图、OCR、语音转写 |
| **数据可视化** | 基于 ECharts 的全图形支持，联动、钻取、筛选、动画与 3D 场景；仪表盘、大屏、移动端一套数据复用 |
| **低代码业务** | 拖拽与栅格布局、可视化模板编辑器、CRUD、表单、数据填报、文件上传，内置 OA 组织架构与审批流 |
| **数据接入与服务** | 40+ 连接器（主流关系库、ClickHouse、StarRocks、DuckDB、Hive、ES、MongoDB、Redis、MQTT 等），以及 Excel、REST、GraphQL、Python 数据集；数据集即 API |
| **工程化** | 用户/组功能权限、行级与字段级数据权限、企微/钉钉/OAuth 单点登录、APScheduler 调度、备份与快照、Django 插件嵌入、Jupyter |

模型接入不绑定厂商：OpenAI 兼容接口、阿里百炼智能体、Anthropic Claude、Ollama 本地模型都可以登记为数据源，平台统一调用。

## 产品架构

```
数据源 ──► 数据集 ──┬──► 图形 / 布局 / 模板 ──► 仪表盘、大屏、移动端、业务页面
                    ├──► 智能体 / 技能 / 编排 ──► 智能问答、问数、业务办理
                    └──► 数据服务 API ──► 外部系统、外部 AI
```

| 模块 | 说明 |
| :--- | :--- |
| **SmartChart** | 低代码可视化与 AI 应用平台，对应本仓库的 Django 工程 `magiccube` |
| **SCApp** | 移动端 App，基于 uni-app + Vue 3，支持 H5 / App / 微信小程序 |
| **SmartPip** | 数据治理与管道平台，负责任务编排、数据资产与多租户 |
| **数据服务** | API、自助取数、数据订阅、智能助手 |

## 仓库结构

| 路径 | 说明 |
| :--- | :--- |
| `magiccube/` | Django 工程：`settings.py`、`urls.py`、`wsgi.py`，挂载 `smart_chart` 的 echart、oa、scheduler 路由 |
| `SCApp/` | 移动端 App 源码（uni-app + Vue 3），详见 [SCApp/readme.md](SCApp/readme.md) |
| `deploy/` | 生产部署配置：uwsgi、Nginx、systemd 服务与启动 / 停止 / 重启 / 升级脚本 |
| `templates/`、`static/` | 页面模板与静态资源；`static/` 由 `collectstatic` 生成，不纳入版本库 |
| `requirements.txt` | 运行依赖，核心只有 `smartchart` 包，其余依赖由包自带 |
| `manage.py` | 启动入口，启动时会打印当前 `smartchart` 版本 |

## 快速开始

### 方式一：启动器（最快）

适合个人开发者在自己的电脑上试用，脚本会自动建环境、装程序、初始化数据库。

1. 打开 [下载页](https://smartchart.cn/files/)，下载对应平台的启动器（Windows `SMC启动.bat`，macOS `SMC启动.command`），放到任意目录，路径建议不含中文与空格
2. 双击启动器，按提示设置管理员账号与密码
3. 安装完成后自动打开浏览器，默认地址 <http://127.0.0.1:9000>
4. 后续双击桌面「SMC启动」即可启动 / 停止 / 重启服务、查看状态、升级程序

> macOS 若提示「无法验证开发者」，右键 → 打开，或先执行 `chmod +x SMC启动.command`。


### 方式二：本仓库部署

```shell
git clone https://gitee.com/smartchart/smartchart.git smartcharts
cd smartcharts

python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

python manage.py makemigrations
python manage.py migrate
python manage.py collectstatic --noinput

# 开发调试
python manage.py runserver 0.0.0.0:8000
```

生产环境使用 `deploy/` 下的配置：`uwsgi.ini` 负责应用进程，`nginx.conf` 负责静态资源与反向代理，`start.sh` / `stop.sh` / `restart.sh` 管理启停，`upgrade.sh` 完成升级；`smartchart.service` 可注册为 systemd 服务。部署前先设置环境变量：

```shell
export SMC_HOME=/data/smartchart
export MAGICCUBE_HOME=$SMC_HOME/_magiccube
```

### 移动端 SCApp

```shell
cd SCApp
npm install
npm run dev:h5        # H5 调试
npm run build:app     # 打包 App
npm run build:mp-weixin
```

## 开发流程速览

> 新建仪表盘 → 点右下角 **SC** → 新增图形组件 → 编辑数据集（写 SQL）→ 编辑图形（配置 ECharts / HTML）→ 布局拖拽调整 → 发布上线


> V8 持续发布中，关注头条 smartAi 获取最新动态；完整操作流程请先阅读 [SmartChart 入门文档](https://help.smartchart.cn/)。

## 设计理念

| 理念 | 说明 |
| :--- | :--- |
| 敏捷数据中台 | 基于真实场景设计，支持多年大型企业应用 |
| 低代码而非无代码 | 对技术人员友好，保留扩展自由度 |
| 精减设计 | 隐藏低频功能，减少界面复杂度 |
| 数据高速公路 | 不定义开发语言，只建立数据与图形的连接 |
| 养成类体验 | 积累图形、模板，支持快速复用 |

## 更新日志

<details>
<summary>展开完整更新日志（2020 - 2026）</summary>

```shell script
2020/12/14  静态资源本地化
v3.9.8.2    支持所有常见数据库,支持VUE,DATAV
v3.9.8.7    支持Jupyter,支持一键分享和应用dashboard模板
v3.9.8.9    帐号绑定功能上线
v3.9.8.10   用户自定义图形管理上线
v3.9.8.17   支持最新的Echarts5.0, 优化加载速度
v3.9.8.20   用户自定义图形管理功能升级
v3.9.8.23   Echarts升级5.0.1, 支持一个数据集对应多查询, 资源本地化
v3.9.9.0    print函数优化,新增数据透视函数,个人静态资源路径显示, db2支持
v3.9.9.1    开发界面美化
v3.9.9.5    开发界面优化,fix定时刷新BUG,新增批量数据集删除
v3.9.9.7    增加python连接器,数据池,自定义主模板,优化开发界面
v3.9.9.10   DIV设定中可以写css,新增内置动态表格,优化布局支持,增加config文件
v3.9.9.12   优化后台数据处理性能,Jupyter使用体验
v3.9.9.16   新增模板编辑功能,增加嵌入报表TOKEN方式,优化编辑界面,优化连接池选择
v3.9.9.18   修复vue bug, 增加elementUI支持, 优化DataV开发体验
v3.9.9.24   模板开发界面增加编辑功能,自动建立数据集,新增数据集测试功能,Echarts升级到5.2
v3.9.9.25   增加变更未保存提示,数据集选择执行,优化保存模板重复提交的问题
v3.9.9.28   Admin适配UI, 资源文件优化
v3.9.9.33   增加文件上传功能,增加basesimple模板,优化开发菜单
v4.0
- 取消boostrap布局,采用全新的24格或12格网格布局,更小的文件引用,更方便的功能
- 增加拖拽布局方式,同时不损失自由开发模式, 可混合使用
- 增加HTML组件区别与数据集组件
- 更为用户友好的首页,全新的UI体验, 自动识别用户与开发者身份
- 优化了开发菜单, 增强用户开发体验
- 数据集开发界面完成数据源,后台同步, 前端同步修改
v5.0
- 全新开发UI体验, 优化拖拽
- 完全移除boostrap, 减少安装包
- 全部40个图形主题开放
- 新增自定义主题开发功能,新增调色器
- 新增嵌入和弹出窗口开发切换
- 联动钻取界面化
- 图形编辑器优化增加常用图形一键导入
- 增加模板t3兼容3.0报表
- 增加数据集开发可设定图形联动
- 增加数据集开发可设定缓存及定时
- 增加数据集开发可一键转化为共享数据集
v5.1
- 新增离线初始化DB, 新增数据集对外服务api配置
- 静态资源优化, 增加VIP模板功能
- 增加一键实现滚动表格及图片轮播图形, 增加一键实现边框效果
- 增强体验去除默认加载地图js, 所有非常用js改为动态加载
v5.1.10 增加rem与px互转功能,优化模板开发体验
v5.2
- 优化通用数据集开发
- 自由模式开发序号问题解决
- 增加频幕日志打印
- 增加样式可视化开发
- 增加仪表盘版本控制,备份恢复
- 增加仪表盘服务器之间同步
- 增加资源文件上传功能
- 增加对clickhouse,达梦等数据库支持
- 增加JDBC连接器
- Echarts升级到5.3
- 首页增加主题选择
- 仪表盘V,R,E增加图标防呆
v5.3
- 合并仪表盘上传下载到同一界面,并优化体验
- 增加LineUp图形的支持
- 优化模板自由开发体验, 现在拖拽后能自动同步
- 增加开发过程快速备份仪表盘
- 增加安全模式,在图表异常时可使用此模式进入
v5.4
- 增加图形管理
- 增加可外部调用定时刷新数据集
- 增强版本控制功能
- 优化自动保存拖拽
- 增加数据填报功能
- 优化数据服务及嵌入认证方式
v5.5
- 调整模板中样式引用的顺序
- 增加数据集编辑器可调整区域大小
- 增加数据集编辑器查询时长显示
- 增加数据集编辑器显示表格功能
- 增加数据集增加历史查询结果显示与删除
- 优化初始化数据集的数据源问题
- 优化了一些图形端函数
- 隐藏系统数据集/仪表
- 增加pivot图形模板
v5.6
- 新增数据集懒加载功能
- 新增报表嵌入传入参数id加密方案
- 新增ds_setParam,ds_mapToList函数
- 数据集权限与图形权限绑定
- 连接池升级
- 项目名显示逻辑修改
- 优化加载速度
- 修复filter_param位置
- 修复图形最后一行注释后不显示
- 修复basevue未自动引入拖拽
- 修复数据集表格预览模式不超出宽度
- 修复django模式下上传自定义数据源问题
- 取消高级中的初始参数设定
- 移除滑动条样式
v5.7
优化模板中自由开发体验
- 在模板中进行图形新增不再自带栅格布局
- 新增插入栅格菜单
- 插入拖拽或栅格现在有两种智能模式
- 修改编辑器快捷键
- 增加功能清空上传的文件
- 增加样式列表
- 增加组件列表
- 增加工具菜单
- 增加UI组件列表
- 增加快速资源引入
- 合并数据集编辑功能
- 合并容器功能
- 现在炫酷背景边框字体的应用更顺畅
极大的优化了图形编辑器体验
- 帮助及图形商店的浏览状态将会保持
- 基础图形位置现在放在了合适的地方
- 增加自定义图形管理
- 图形编辑器增加echarts样列
- 增加ds_sort函数
大幅改善竖屏报表开发拖拽体验
- 竖向可屏幕外拖拽
- 带padding的容器问题
其它功能性增强
- 优化非激活数据集
- api服务增加了限流控制
- 加入一个内置数据分页查询下载模板一键应用
- 修复DIV编辑器插入不换行
- 增加mongodb连接器
- 增加ES连接器
- 增加数据集查询数量限定设定
- 现在定时刷新会保持当前的查询参数
- 增加资源可上传到通用静态目录
- 登录界面动画柔和化
- 仪表盘备份增加interval
- 修复_id问题
v6.0
- 新增复杂报表开发
- 新增3D场景开发
- 新增上线数据集零代码使用
- 新增界面化高级设定
- 新增背景切换
- 新增移动端适配支持
- 开发界面新增了隐藏容器
- 通用数据集/懒加载数据集使用更顺畅
- 新增apiconfig配制界面化
- 开发工具栏更清晰顺畅
- 数据集开发新增表及字段联想
- 新增Prometheus/influxdb连接
- 数据集序号自动化
- 全面优化了数据集数据预览
- 全面优化了拖拽体验
- 全面优化了开发界面
- 移除了body设定
v6.1
- 增加ds_loadpivot透视表组件
- 增加smtmail连接
- 增加仪表盘数据集模式
- 增强仪表盘开发页编辑框拖拽体验
- 数据集开发增加表,字段联想功能
- 升级并轻量化elementui
- 优化图形配置提示
- 优化数据集预览表格
- 优化图标
v6.2
- 新增数据集预览时下载功能
- 新增复杂报表填充方向及格式功能
- 新增仪表盘缩略图设定
- 优化sql执行日志
- 优化sql commit
- 修复登录后仪表盘url无参数
v6.4
- 修复数据集模式下, 序号不连续可能导致的问题
- 修复定时刷新在联动时的问题
- 修复数据集恢复图形问题
- 修复在模板中序号不连续时编辑的bug
- 修复复制数据集的图形问题
- 优化通数据集开发体验
- 优化刷新resize
- 取消图形中需写chartpush
- 优化拖拽性能
- 增加集成chatGPT, 文心一言等大模型AI生成
v6.5
- 拖拽布局增加网格辅助定位
- 数据集开发增加横向区域调整
- 编辑器增加编辑器菜单并移除编辑器主题选择
- API连接器增加timeout设定
- 移除不必要的处理,优化查询性能
- 修复图形ES6代码压缩后异常
- 增加数据源图标显示
- 增强ds_df的功能,可将ds数据转为df
v6.5.5
- 数据集开发增加库清单点击下钻到表清单
- 数据集开发新增获取执行语句
- 优化图形调试print的显示逻辑
- 优化图形数据处理参考显示
- 增加ds_filter函数
- 免费版现在支持首页报表清单
v6.6.8
- 大模型增强
v6.6.9
- 大模型与企业知识库集成
- 向量化数据库客户端
v6.8
- 升级echarts到5.5
- 增加简易滚动表格,增强ds_pivot及更多处理函数
- 增加飞书表格, 企微消息连接器
- 向量客户端优化
- 优化数据开发相关问题
v7.0
- 强大的CRUD模板化开发功能
- 全面优化首页体验
- 增加资源管理功能
- 增加报表拖拽分组
- 增加报表导入导出功能
- 增强AI大模型支持，智能体开发
- 增加对阿里百炼智能体支持
- 增加二维扫码及生成，打印等多种函数功能
- 数据服务增强,支接数据更新，接收等
- excel数据导入导出无代码化
v7.1
- 全面优化基础图形，增加了大量图形组件
- 3D模型组件并入图形组件相应移除了3D模板
- vue相关组件图形化
- 拖拽定位增加了固定高度功能
- 增加了支持企微、钉钉等单点登录配置
- 增加了仪表盘收藏功能
- 增加了首页仪表盘模糊查询
v7.5
- 全面AI智能体化
- 大幅优化数据集（智能体）开发体验
- 模板开发体验适应大模型时代要求
- 首页元素支持拖拽排序
- 首页元素支持自定义图标，颜色等
- echarts升级到6.0
- 大量CRUD模板功能新增与优化
V8.0
- 新增审批流、定时任务等
- UI 全面升级
- 数据集全面升级为 AI 智能体
- 产品进化为 SmartAi
- 大量功能升级重构
```

</details>

> 完整更新日志与版本说明请参考 [官方文档](https://help.smartchart.cn/)。

## 联系我们

你也可以加入 QQ 群进行问题讨论，如群已满可联系客服加入微信群：

**QQ 群：476715246　暗号：smartchart**

#### 合作微信

加微信请备注公司名 + 手机号码

<a href="https://work.weixin.qq.com/kfid/kfcded01b07b7ba963b" target="_blank"><img src="https://foruda.gitee.com/images/1662372287435411063/1c7ddbe7_5500438.png" width="200px"></a>
