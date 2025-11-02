## HKUST-BYD-Joint LAB

**严禁占卡，发现封号**

还在测试，随时删库

目前可使用集群：
1. A6000*20
2. Coming Soon

使用skyspilot提交cluster和job， cluster对标实例，job对标任务。

模板见skypilot-templete

Kai-Scheduler 已经部署，目前调度基于workspace。不同workspace对应不同队列，不同队列有不同quota，limit等。可以超额使用，但会被被kill。

<!--目前没有GPU调度器，后面会加上kai scheduler基于公平原则调度所有任务。-->

<!--

**Here are some ideas to get you started:**

🙋‍♀️ A short introduction - what is your organization all about?
🌈 Contribution guidelines - how can the community get involved?
👩‍💻 Useful resources - where can the community find your docs? Is there anything else the community should know?
🍿 Fun facts - what does your team eat for breakfast?
🧙 Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
-->
