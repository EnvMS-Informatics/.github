# EnvMS-Informatics 网页创建说明

## 创建仓库和粘贴 README

下方的创建链接会预填仓库名、所属组织、简介和可见性。提交前确认 **Owner** 是 `EnvMS-Informatics`，**Visibility** 是 **Private**。 [GitHub 新建仓库说明](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)

| 创建入口 | 本地 Markdown | GitHub 文件路径 |
| --- | --- | --- |
| [创建组织主页仓库](https://github.com/new?owner=EnvMS-Informatics&name=.github-private&visibility=private&description=Member-only+profile+for+EnvMS-Informatics) | [组织主页 README](.github-private/profile/README.md) | `.github-private` 仓库中的 `profile/README.md` |
| [创建 MassSpec-Tools](https://github.com/new?owner=EnvMS-Informatics&name=MassSpec-Tools&visibility=private&description=Shared+code+and+workflows+for+environmental+mass+spectrometry) | [MassSpec-Tools README](MassSpec-Tools/README.md) | `MassSpec-Tools` 仓库根目录中的 `README.md` |
| [创建 Lab-Protocols](https://github.com/new?owner=EnvMS-Informatics&name=Lab-Protocols&visibility=private&description=Shared+laboratory+and+analysis+protocols+for+environmental+mass+spectrometry) | [Lab-Protocols README](Lab-Protocols/README.md) | `Lab-Protocols` 仓库根目录中的 `README.md` |

1. 创建每个仓库时打开 **Add README**，让 GitHub 初始化默认分支。
2. 在 `.github-private` 中选择 **Add file → Create new file**，文件名填 `profile/README.md`。粘贴组织主页 Markdown 的原文，然后提交。组织成员可以在组织首页的 **Overview** 中查看。 [GitHub 成员专用组织主页说明](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile#adding-a-member-only-organization-profile-readme)
3. 在 `MassSpec-Tools` 和 `Lab-Protocols` 中分别打开已有的 `README.md`，点铅笔图标，用对应 Markdown 的原文替换并提交。

## 给全组成员开放读取权限

进入 [组织主页](https://github.com/EnvMS-Informatics)，在组织的 **Settings → Member privileges → Base permissions** 中选择 **Read**。这会给组织成员授予该组织仓库的基础读取权限，也会应用到之后创建的仓库。需要提交代码或修改协议的成员，可以在对应仓库单独授予 **Write**。 [GitHub 组织默认权限说明](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization)
