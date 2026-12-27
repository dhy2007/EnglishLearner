# AGENTS.md

## 项目概述
AI 英语学习助手，基于 Streamlit。

## 启动
pip install -r requirements.txt
python -m streamlit run app.py

## 目录约束
- app.py：主入口
- utils/ai_helper.py：大模型调用
- data/cet4.json：四六级词库（name/trans/usphone/ukphone）
- data/programmer.json：程序员词库（word/meaning，缺音标在线补）

## 修改约束
- 修改 load_words 必须兼容 word/name、meaning/trans、phonetic/usphone/ukphone
- 词库必须放 data/，禁止根目录随意上传
- JSON 必须合法
- 一次只改一个模块，本地验证后再提交
- 未配置 API Key 时，AI 功能应给出明确提示，不应崩溃

## 验收
- 四六级显示音标
- 程序员词库显示音标
- 页面无报错
