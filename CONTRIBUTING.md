# 参与 No Claude / Contributing to No Claude

[简体中文](README.md) · [English](README.en.md) · [联名簿 / Signatories](SIGNATORIES.md)

## 提交联名

1. 阅读[倡议书](README.md)，先在[联名簿](SIGNATORIES.md)搜索你的公开名称，避免重复。
2. 在 GitHub 打开联名簿，点铅笔图标编辑。按提示创建自己的副本（Fork），在表格最后一行下方直接追加一行，中间不要留空行。填写名称、类型（例如企业、基金会、项目、社区、个人）以及可选的公开链接。没有链接时保留 `—`。
3. 预览表格，确认只改了自己的一行。提交修改并向原仓库的 `main` 分支发起 Pull Request（PR）。标题可用 `联名 — 公开名称`。填写[PR 模板](.github/PULL_REQUEST_TEMPLATE.md)中的联名部分。

**代表团体联名**时，请使用可核实身份的维护者账号，或在 PR 说明中提供官网、官方仓库等公开渠道的授权声明。维护者会核对授权、重复项和表格格式，合并后名单生效。无法确认授权时，可以改用个人身份联名。请勿上传身份证件、私人联系方式、内部文件或商业安排。

**更名、更新或撤回**时，请用原账号或同样可核实授权的账号修改或删除原行，提交 PR 并注明操作。撤回无需说明理由。历史提交、PR 和其他人的副本仍可能保留旧记录。发现冒名联名，可以在相应 PR 中指出并请求核查。

## Sign the statement

1. Read the [statement](README.en.md) and search the [signatories](SIGNATORIES.md) for your public name to avoid duplicates.
2. Open the list on GitHub and click the pencil icon. Fork the repository if prompted. Append one row directly below the table without a blank line. Enter a name, a type (company, foundation, project, community, individual, etc.) and an optional public link. Keep `—` if you omit the link.
3. Preview the table and check that only your row changed. Commit the edit and open a pull request (PR) against the original repository's `main` branch. A suggested title is `Sign — Public name`. Fill out the signatures section of the [PR template](.github/PULL_REQUEST_TEMPLATE.md).

**Signing for a group** requires authorization. Use a verifiable maintainer account or link to public confirmation on an official website or repository in your PR. Maintainers check authorization, duplicates and formatting before merging the entry into the list. If you cannot show authorization, you can sign as an individual. Keep identity documents, private contact details, internal records and commercial arrangements out of the PR.

**To rename, update or withdraw**, use the original account or another verifiably authorized account. Edit or delete the row and open a PR indicating the action. No reason is needed for withdrawal. Past commits, PRs and copies may retain the old entry. Report impersonation by requesting a review on the relevant PR.

<a id="translations"></a>

## 翻译 / Translations

以 [中文](README.md) 或 [英文](README.en.md) 版为基础，在根目录新增 `README.<语言代码>.md`，例如 `README.es.md`。更新各版本顶部的语言导航，所有版本共用一份联名簿。翻译与联名请分开提交。贡献文字即表示你有权按[项目许可](LICENSE)分享这些文字。

Translate the [Chinese](README.md) or [English](README.en.md) text into a new root file such as `README.es.md`. Update the language links in each README and use the same signatory list for every language. Submit translations separately from signatures. By contributing text you confirm that you can share it under the [project license](LICENSE).

<a id="robots"></a>

## 网站抓取设置 / Website crawling preferences

[示例文件 / Sample file](examples/robots.txt) · [Anthropic 爬虫说明 / Anthropic's crawler guide](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) · [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html)

| 爬虫 / Agent | 拒绝的抓取用途 / What the rule asks the bot to skip |
| --- | --- |
| `ClaudeBot` | 为模型训练收集网页 / Collecting web content for possible model training |
| `Claude-SearchBot` | 为搜索结果建立索引 / Indexing pages for search |
| `Claude-User` | 按用户请求读取网页 / Retrieving pages at a user's request |

在你管理的每个域名和子域名上，将需要的规则合并到站点根目录的 `/robots.txt`。保留其他爬虫的规则，检查同名爬虫是否已有冲突的允许规则。发布后访问该路径，确认返回的是更新后的纯文本。只把文件放进普通代码仓库不会改变托管平台的设置。

Merge the groups you want into the existing `/robots.txt` at the root of each domain or subdomain you control. Preserve unrelated rules and check for conflicting allowances for the same bots. After publishing, open that path and verify the updated plain text. Adding a file to a regular code repository alone won't change the hosting platform's settings.

这些规则向遵守协议的爬虫表达今后的抓取偏好，无法删除已有副本，也无法保护非公开数据。敏感内容应使用身份验证和访问控制。

These rules express preferences for future requests by compliant bots. They cannot remove existing copies or protect private data. Use authentication and access controls for sensitive content.
