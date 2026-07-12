# typewords-id-data

本仓库是 **TypeWords 印尼语学习网站** 的远程词库数据源，通过 [jsDelivr](https://www.jsdelivr.com/) 全球 CDN 分发。

## 目录结构

```
typewords-data/
├── list/                 # 词典/文章清单（前端先拉这里）
│   ├── word.json
│   ├── recommend_word.json
│   ├── article.json
│   └── recommend_article.json
└── dicts/
    └── id/
        └── word/
            └── basic.json   # 印尼语基础词库（177 词）
```

## 前端如何加载

`RESOURCE_URL` 指向本仓库的 jsDelivr 地址：

```
https://cdn.jsdelivr.net/gh/<你的GitHub用户名>/typewords-id-data@main/typewords-data/
```

前端启动后先 `fetch('.../list/word.json')` 获取清单，再按需拉取具体词典 JSON。

## 更新词库

1. 改 `typewords-data/` 下的 JSON
2. `git commit && git push`
3. 几分钟后所有站点自动通过 jsDelivr 拿到新词库（全球 CDN 生效）

## 注意

- 本仓库需为 **public**，jsDelivr 只加速公开仓库。
- 词库内容会因此公开（对"学外语单词表"无影响）。
