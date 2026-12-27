# AI 英语学习助手

基于 Streamlit 的英语学习应用：背单词、作文模板与 AI 批改、AI 口语对话。

## 功能
- 四六级词库（带音标）
- 程序员词库（在线补音标）
- AI 作文批改（需配置 API Key）
- 场景口语对话（需配置 API Key）

## 运行
pip install -r requirements.txt
python -m streamlit run app.py

## 本地地址
http://localhost:8501

## 云端地址
https://englishlearner-hqxvvuzncwcmyirzjvppd3.streamlit.app

## 目录
- app.py
- data/
- utils/ai_helper.py

## 词库格式
支持 word/name、meaning/trans、phonetic/usphone/ukphone 兼容。

## API Key 说明
在 utils/ai_helper.py 或环境变量中配置大模型 API Key。
未配置时背单词功能正常，AI 功能不可用。
