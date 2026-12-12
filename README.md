<p><img width="100%" alt="Eason · LLM Evaluation  /  Data Analytics" src="assets/header.svg"></p>

<p><strong>我看球有个习惯，赛前先猜谁能赢，赛后再琢磨自己哪儿看走了眼。</strong></p>

<h2><a href="https://github.com/eason95276/CourtVision">CourtVision · 第25秒</a></h2>

<a href="https://github.com/eason95276/CourtVision"><img align="right" width="124" alt="第25秒手机页面，76人对尼克斯赛前分析" src="assets/courtvision.png"></a>

<p>最初做「第25秒」，是想给自己找个聊球的“嘴替”。我把自己分析比赛的思路写进了这个 Agent，也给它准备了过去三个赛季的比赛数据。<br><br>我希望它既懂球，也懂球迷想听什么。比如，看到首发控卫缺阵的消息，我更想知道，今晚谁来组织进攻？到了最后两分钟，球又会交到谁手里？</p>

<p><strong>我怎么做评测</strong></p>

<p>我会把赛前的阵容、伤病消息和预测理由一起存下来，赛后逐条核对。哪怕猜对了胜负，也得看看理由站不站得住。比如，一名球员上赛季为这支球队打过球，就能断定他今晚会上场吗？缺少可靠消息时，出战状态就该写“未知”。</p>

<p><a href="https://nba.weitao.si/">来「第25秒」看赛前分析</a>　·　<a href="https://github.com/eason95276/CourtVision#模型评测">评测结果</a>　·　<a href="https://github.com/eason95276/CourtVision/blob/main/evaluation/finalization/RCA_STORIES.md">错误案例</a>　·　<a href="https://github.com/eason95276/CourtVision/blob/main/docs/ARCHITECTURE.md">系统架构</a></p>

<br clear="right">

<h2>其他项目</h2>

<p><strong><a href="https://github.com/eason95276/educs-insight-agent">EduCS Insight</a></strong>　<code>Pandas</code> <code>RAG</code></p>

<p>培训达标率为什么下降了？我用模拟数据排查原因，再结合业务规则生成月报。 <a href="https://github.com/eason95276/educs-insight-agent/blob/main/tests/test_core.py">查看测试</a></p>

<p><strong><a href="https://github.com/eason95276/olist-text2sql-agent">Olist Text-to-SQL</a></strong>　<code>MySQL</code> <code>LangGraph</code></p>

<p>想知道哪个品类的复购率最高？直接用中文提问，系统会用只读 SQL 查询指定的分析视图。 <a href="https://github.com/eason95276/olist-text2sql-agent/blob/main/tests/test_sql_agent.py">查看测试</a></p>
