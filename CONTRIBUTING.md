# No Claude Initiative · Contributing / 参与指南

[English](README.md) · [简体中文](README.zh-CN.md) · [Sign / 联名](SIGNATORIES.md) · [Related projects / 相关项目](RELATED.md)

<a id="scope"></a>

## Signing and withdrawal / 联名和撤回

**Sign.** Read the letter and check the [shared list](SIGNATORIES.md) for duplicates. Choose one method and include one signatory per request. Both public GitHub Issue forms are for new signatures only and require no file edits.

- **[Sign as an individual](https://github.com/hugengyong/no-claude-initiative/issues/new?template=individual.yml)**. Enter your name or handle and tick one box to confirm your support and consent to be listed as an individual.
- **[Sign for an organization](https://github.com/hugengyong/no-claude-initiative/issues/new?template=organization.yml)**. Enter the name and select a type (company, open source project, community, research institution or other organization). Confirm your authority and the organization's support and consent to be listed.
- **[Pull request (PR)](SIGNATORIES.md#pr)**. Edit the file on GitHub, fork if prompted and add one row without a blank line. Preview the table, open a PR against `main` and complete the [checklist](.github/PULL_REQUEST_TEMPLATE.md). Your entry appears after review and merge.

**联名。** 阅读倡议后，先在[联名簿](SIGNATORIES.md)查重。以下方式任选其一，每份申请只填一位联名者。两个公开的 GitHub Issue 表单仅用于新增联名，无需编辑文件。

- **[个人联名](https://github.com/hugengyong/no-claude-initiative/issues/new?template=individual.yml)**。只需填写姓名或网名，勾选一项，确认支持倡议并同意以个人身份公开联名。
- **[企业 / 组织联名](https://github.com/hugengyong/no-claude-initiative/issues/new?template=organization.yml)**。填写组织名称，选择类型（企业、开源项目、社区、研究机构或其他组织）。勾选确认已获授权，且组织支持倡议并同意公开联名。
- **[提交 PR](SIGNATORIES.md#pr)**。在 GitHub 编辑文件，按提示创建副本（Fork），紧接表格末尾添加一行。预览后向 `main` 提交 PR，勾选 [PR 模板](.github/PULL_REQUEST_TEMPLATE.md)中的相应确认项。审核合并后即列入名单。

**Authorization and privacy.** If your organization's official account shows your authority to sign, you can skip the link. Otherwise, link to public confirmation on its official site or repository. The Issue and your GitHub username are public. Never post private documents or contact details.

**授权与隐私。** 代表企业或组织时，若官方账号可核实授权，链接可留空。否则，请附上官网或官方仓库的公开授权说明链接。Issue 和 GitHub 用户名会公开显示，请勿上传私人文件或公开私人联系方式。

**Review.** Maintainers confirm consent, check for duplicates and verify authorization and formatting. They manually add approved signatures from Issues. For individuals, they record the chosen name and “Individual”, leaving the URL as `—` without a GitHub profile link.

**审核。** 维护者会确认联名意愿、查重并核对授权和格式。Issue 审核通过后，维护者会手动录入联名簿。个人表单只登记所填名称和“个人”类型，链接栏保留 `—`，不添加 GitHub 账号链接。

**Update or withdraw.** Use the original account or another verifiably authorized account. Comment on the original Issue or submit a PR to edit or delete your row. No reason is needed. Past Issues, commits, PRs and copies may retain earlier entries. Report impersonation on the original Issue or PR.

**更新或撤回。** 请用原账号或其他可核实授权的账号，在原 Issue 下留言，或提交 PR 修改或删除原行，无需说明理由。历史 Issue、提交、PR 和其他副本仍可能保留旧记录。如遇冒名，请在原 Issue 或 PR 中提出核查请求。

## Scope of the letter / 倡议范围

- **Affiliates** are organizations that directly or indirectly control Anthropic, are controlled by it or share a controlling entity with it. Being a customer, employee, supplier or investor alone does not qualify. Do not target individuals.
- **Choice of action.** Where existing obligations allow, we encourage rights holders to decline requests for new special licenses, private data or dedicated API access. Each signatory acts independently. Do not [coordinate commercial decisions](https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/dealings-competitors/group-boycotts) here.
- **Licensing.** This letter does not change permissions. The [Open Source Definition §5](https://opensource.org/osd) and [Open Definition §2.1.6](https://opendefinition.org/od/2.1/en/) rule out licenses that exclude specific users.

- **关联主体**指直接或间接控制 Anthropic、受其控制或与其受同一主体控制的组织。仅有客户、雇佣、供货或投资关系不在此列。请勿针对个人。
- **自主行动。** 在权限和现有义务允许的范围内，我们倡导权利人拒绝提供新的专项授权、非公开数据或专用接口。联名者各自决定行动，请勿在此[协调商业决策](https://www.ftc.gov/advice-guidance/competition-guidance/guide-antitrust-laws/dealings-competitors/group-boycotts)。
- **许可。** 联名不改变任何既有授权。排除特定使用者的许可不符合[开源定义第 5 条](https://opensource.org/osd)及[开放定义第 2.1.6 条](https://opendefinition.org/od/2.1/en/)。

<a id="translations"></a>

## Translations / 翻译

Use the [English letter](README.md) as the source. Add `README.<language-code>.md` (for example `README.pt.md`) and update the language links in every README and the [shared list](SIGNATORIES.md). Keep a single signatory table. Submit translations separately from signatures. Contributed text follows the [project license](LICENSE).

以[英文版](README.md)为底稿，新增 `README.<语言代码>.md`（如 `README.pt.md`）。请更新各版 README 和[联名簿](SIGNATORIES.md)的语言导航。所有语言共用一份名单。翻译和联名分开提交，文字贡献遵循[项目许可](LICENSE)。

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
