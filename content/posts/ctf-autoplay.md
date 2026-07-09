+++
title = "AutoCTF in 2026：利用 AI Agent 速通 CTF"
draft = true
kicker = "我在一个新生赛级别的CTF上，用 AI agent 一人 AK 了全方向。（脚本小子 Pro Max，确信）"
hero = "/ox-hugo/_20260214-090116screenshot.png"
+++

我在一个新生赛级别的CTF上，用 AI agent 一人 AK 了全方向。
以下是 AK 题目的建议。

1.  为当前的 agent 提供好的环境，它自己知道怎么用。
    比如 Windows 的命令行一定要配好，scoop + uv 是神器；
    如果使用 Windows，则必要配置 WSL，可选 Kali-linux。
    {{< sidenote >}} 关于具体怎么配置 CTF 的环境，请看这篇文章。 {{< /sidenote >}}

    其次则是 MCP 服务器，最重要的比如 [IDA Pro MCP](https://github.com/mrexodia/ida-pro-mcp) 让 agent 用上最强反编译工具，
    或是引入 [MCP-Kali-Server](https://github.com/Wh0am123/MCP-Kali-Server) 打 Web 题，包括扫端口、扫路径、爆破字典等都很方便。
    {{< sidenote >}} 后者现已加入 [Kali 官方安全仓库](https://www.kali.org/tools/mcp-kali-server/)豪华午餐。 {{< /sidenote >}}

2.  遇到很难的问题，用英文问问题。
    这也包括让 agent 写文档，总结当前进度，用英文方便交接上下文。
    {{< sidenote >}} 一段开始做题的 prompt 示例。 {{< /sidenote >}}
    ```text
    I am now working on a CTF problem with the direction of Web. The name of this problem is "baby-web?", given the problem description in `chall.md` and an attachment file `upload_handler.php`, and we also have opened the remote container in `1.116.118.188:31785`. Please try to interact with this remote container and capture the flag. You may use the WSL Kali-Linux in this computer to interact with the remote container. I assume this problem is an original problem, so you won't need to search its writeup on the internet. I also have record the current progress of solving this problem, and you can refer it in `context.md`.
    ```
    因为代码和等等材料都是英文的，
    有时候哪怕一直用中文问题，最后他也会拐回到英文上。
3.  使用 agent 做题时， Codex 等等“道德感强”的先进模型有可能会哈气，拒绝回答。
    你可以尝试更换其他模型，或者在历史模型里挑一个更早的模型，不太会有很多道德感。
    最有实力的当然是自部署的本地大模型，规避任何道德限制。
    {{< sidenote >}} 到最后你要参加线下赛，这时候就不一定有大模型来给你解题了，比如只能携带限量的几张光盘内的数据等等，或是像 ICPC 一样，带 25 张 A4 纸以内的代码。如果你没有显卡跑本地大模型，那还是做不了题。 {{< /sidenote >}}

    然而[开源的模型](https://rentry.org/recommended-models)在当前（2026年1月）没有那么强的能力，
    开源界的顶流仍然还是国产 DeepSeek，GLM 和 Qwen。
    在拿到经费之前，我以为实在难以考虑开源模型，
    当前我能想到最好的结果就是拿 Qwen3 Coder 30B (24GB) 来跑内存里做题。

4.  做好 prompt 工程，给他提供足够多的信息，让他明白怎么交互。
    实际上最强的模型，你只需要把信息给到它一次，它自己就能把题做出来。
5.  如果 AI 停住，你要知道现在能做什么，仍然是很重要的。
    这其实仍然要求你熟悉 CTF 考点，
    关键是 **知道有什么攻击方法** ，比具体怎么搞重要得多得多。
    如果只是让 AI 盲目的找思路的话，的确能做，但是很浪费 token。
    并且现在 AI 的性能和 token 是不可持续的，大模型的性能巅峰已经接近了，
    以前更像是企业烧投资人的钱大量补贴砸下来用的廉价 API。

    {{< sidenote >}} CTF 相比于 ICPC ，出题人还可以在旧版本已有的公开漏洞里边去找出题点。这告诉我们不是让 AI 自己想怎么做，而是让 AI 在网上搜[CVE](https://www.cve.org/)，这就要求你有复现漏洞的意识。这种题目也十分有利于学习。 {{< /sidenote >}}
    这就像在 AI 时代写算法题一样，
    具体怎么写不重要，但知道有个复杂度更低的算法很重要。
    到最后，高手利用 AI agent 的比拼，就变成谁能挖掘最细微的考点。
    如果你真的不熟悉考点，那么能发现可疑之处也很重要。
    请记住，AI 总是只能死记硬背的记住它看过的东西，
    而刚好很多 CTF 也只是走流程的解题，所以 AI 很容易解它们。

然而 AI 给你做题的好处，是它的能力已经足以写出很好的 writeup。
你跟着懂行的人学习是最快的；因为 CTF wiki 恐怕已经年久失修，上面的东西都语焉不详。
