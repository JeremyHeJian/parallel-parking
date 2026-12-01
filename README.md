# 平行停车 · Parallel Parking

俯视角平行停车小游戏，单个 HTML 文件，无需构建，用浏览器打开 `index.html` 即可游玩。

A top-down parallel parking game in a single HTML file. No build step: open `index.html` in a browser.

## 操作 Controls

| 按键 Key | 作用 Action |
|---|---|
| A / D (← / →) | 转向 Steer |
| W / S (↑ / ↓) | 换挡 R · N · D / Shift gear |
| K | 油门 Throttle |
| J | 刹车 Brake |
| H | 轨迹线开关 Toggle guide lines |
| R | 重来 Restart level |
| Esc | 选关 Level select |
| L | 中 / EN 切换 Toggle language |

手机上会显示触屏按键。Touch controls appear on phones.

## 模式 Modes

- **闯关 Challenge**：超时或剐蹭超限即失败。停好后按 100 分制评分：精度 30、用时 20、碰撞 30、揉库 20，90 分以上三星。
  Fail on timeout or too many bumps. Parks are scored out of 100 (precision 30, time 20, bumps 30, moves 20); 90+ earns three stars.
- **练习 Practice**：所有关卡开放，超时、碰撞、停好都不会结束，不计分。
  All levels open; nothing ends the run and nothing is scored.

## 关卡 Levels

第 0 关为入门关（车位后方无车）。第 1–10 关车位从 2.0 倍车长逐步缩短到 1.25 倍，并加入锥桶和来车；第 10 关之后进入无尽模式。

Level 0 is an intro with no car behind the space. Levels 1–10 shrink the space from 2.0× to 1.25× the car length and add cones and traffic; after level 10 it becomes endless.

进度保存在浏览器的 localStorage 中。Progress is saved in the browser's localStorage.
