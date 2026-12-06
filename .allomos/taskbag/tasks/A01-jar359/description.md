**结果**
仓库的介绍文字说对投桃现在能做的事：除了局域网，还能通过公网版在互联网上传文件（广场、房间码、二维码）。外部读者在 GitHub 和 README 上看到的不再是"只能局域网"的旧说法。

**完成标准**
- README.md 开头一句和简介改成如实的说法：局域网内自动发现，也可以经公网版 https://tosstoss.mypals.workers.dev 跨网络传文件（广场、房间）。
- README 里说明两种用法：本地运行（`npm start`，局域网）和公网版（Cloudflare 部署）；"启动"一节不再暗示只能局域网用。
- GitHub 仓库描述（现为 "投桃 Tosstoss — send files between devices on the same network, from the browser"）改成如实的说法，例如 "send files between devices — on the same network or over the internet, from the browser"。
- 通读 README 其余部分和 package.json 的 description，没有别处还写着"只能局域网"。

**备注**
- 来源：Allomos 的 A07-city987（外部审核者几秒内看懂 Allomos）把 `allomos/tosstoss-public` 列为样例项目，发现这两处描述过时（2026-12-06）。
- 待批准者决定：改 GitHub 仓库描述是对外操作（`gh repo edit --description`），要先经批准者同意。提议：同意按上面的写法改。
- 目标任务 A01-01 的标题也写着"局域网内"，那是当初的目标原话，不在本任务里改。
