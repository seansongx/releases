# releases

奇点工作室软件的安装包备用下载线路。本仓库只存放 Release,不存放代码。

Release 由 `.github/workflows/portal-sync.yml` 自动创建:xiaofany.com 发布新版本后会触发这个 workflow,把安装包同步到这里。

- `{slug}-v{version}`:各版本的安装包
- `{slug}-latest`:滚动 Release,存放 electron-updater 读取的 latest.yml

请勿手动修改或删除 Release。
