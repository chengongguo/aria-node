# 算力驿站 · 节点笔记本

把一台云端机器（Google Colab / 魔搭 ModelScope / Kaggle）变成算力驿站的**算力节点**。

- 打开 `aria-node.ipynb`，点「全部运行 / Run All」即可，不需要填任何东西；
- 笔记本会用自助接入密钥向驿站注册一台**属于这台机器**的节点，自动装好 Agent 并上线；
- 保持笔记本运行 = 节点在线，关掉 = 自动下线（注册码长期有效，随时可再跑）。

支持一键打开：

- Colab：`https://colab.research.google.com/github/chengongguo/aria-node/blob/main/aria-node.ipynb`
- 魔搭：`https://modelscope.cn/notebook/share/github/chengongguo/aria-node/blob/main/aria-node.ipynb`

笔记本里没有任何站点凭据，只有一把可轮换的自助接入密钥；泄露了在控制台「设置」里轮换即可。
