# 香港用戶點樣用到最新 GPT 6.3 Astra 同 Claude Opus 5.6？一文睇清設定教學

## 香港用家使用 OpenAI 與 Anthropic 模型的常見難題

香港同內地一樣，都屬於 OpenAI 及 Anthropic 官方嘅「不支援地區」，平日直接申請或調用呢兩間公司嘅模型 API 往往比較麻煩。雖然有部分用家會選擇開 VPN 去用 Codex 或 Claude Code，但始終唔夠穩定方便。其實透過第三國嘅中轉聚合平台嚟統一管理 API，會係更省心、實際嘅做法。

## 開源 AI 編程工具 OpenCode 接駁 GPT 6.3 Astra、Claude Opus 5.6 API

如果你平時有寫 Code 習慣，非常推薦試下 [OpenCode](https://opencode.ai/)。相比之下，點解唔直接用 Claude Code 或者 Codex？因為 OpenCode 係免費開源嘅 AI 編程工具，近期更新得相當頻密，順手程度同功能已經拍得住甚至超越同類工具。

最吸引嘅地方在於「高自由度」：OpenCode 本身已經內置十幾款免費模型可以任用。雖然免費版有 Token 額度限制，但對於一般小型專案嚟講，每日嘅額度其實好夠使。更重要嘅係，除咗自家服務，OpenCode 仲支援過百間大模型供應商，你可以隨時透過 API Key 接駁自己鍾意嘅聚合平台。

我個人比較推薦 **[來自新加坡嘅 WaveSpeed AI 大模型聚合平台](https://wavespeed.ai/?ref=hk)**。呢個綜合平台雲集咗多款熱門大語言模型（包括 GPT 6.3 Astra、Claude Opus 5.6 等系列），亦有齊語音及影片生成模型（如 GPT Image、MiniMax H3、Seedream 等）。而且 WaveSpeed AI 已經直接內置喺 OpenCode 嘅供應商清單入面，設定起上嚟非常簡單。

![](./opencode-wavespeed.jpg)

首先，**[前往 WaveSpeed AI 官網註冊帳戶並 Top up（充值）](https://wavespeed.ai/?ref=hk)**，最低金額只需 5 美元。完成後去到「API 金鑰（API Key）」頁面，建立一組新嘅 Key。

![](./opencode-wavespeed2.jpg)

跟住打開 OpenCode 設定介面，進入「供應商」分頁，按「查看更多供應商」，搜尋並揀選 `wavespeed`，貼上頭先建立好嘅 API Key 就完成。成功連接之後，喺對話視窗下方就可以直接揀選由 WaveSpeed 提供嘅 GPT 6.3 Astra 同 Claude Opus 5.6 模型開始寫 Code。

![](./opencode-wavespeed3.jpg)

![](./opencode-wavespeed4.jpg)
