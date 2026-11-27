# dsh-github-studio-test

用于验证 **dsh-github-studio** 插件发布链路的最小测试仓库。

## 测试目的

按插件的完整链路跑一遍：连接 GitHub 账号 → 创建仓库 → 提交文件 → 创建 Release → 上传发布附件。

## 目录结构

```text
dsh-github-studio-test/
├── README.md      # 本文件：仓库说明
└── notes.txt      # 附件示例：作为 Release 的发布附件上传
```

## 验证点

1. `github_account` 能读到已连接账号。
2. `github_create_repository` 能在「设置 → GitHub → 待确认操作」中生成可确认的建仓预览。
3. `github_commit_files` 能基于 `github_read` 返回的 `commit_sha` 准备提交。
4. `github_create_release` 能生成带标签的 Release 预览。
5. `github_upload_release_asset` 能把已暂存附件挂到 Release 上。

## 说明

本仓库仅用于功能测试，内容不代表任何真实产品功能或性能结论。
