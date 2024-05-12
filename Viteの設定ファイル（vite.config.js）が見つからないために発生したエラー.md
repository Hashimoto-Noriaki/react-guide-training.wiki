# アプリ起動時のエラー
Viteの設定ファイル（vite.config.js）が見つからないために発生。
```
hashimotonoriaki@MacBook-Pro-3 start % npm start

> react-app-template@0.0.0 start
> vite

failed to load config from /Users/hashimotonoriaki/git/react-guide-material/05_state_and_event/vite.config.js
error when starting dev server:
Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'vite' imported from /Users/hashimotonoriaki/git/react-guide-material/05_state_and_event/vite.config.js.timestamp-1715519798191-b464985fee90f.mjs
    at new NodeError (node:internal/errors:393:5)
    at packageResolve (node:internal/modules/esm/resolve:860:9)
    at moduleResolve (node:internal/modules/esm/resolve:909:20)
    at defaultResolve (node:internal/modules/esm/resolve:1124:11)
    at nextResolve (node:internal/modules/esm/loader:163:28)
    at ESMLoader.resolve (node:internal/modules/esm/loader:841:30)
    at ESMLoader.getModuleJob (node:internal/modules/esm/loader:424:18)
    at ModuleWrap.<anonymous> (node:internal/modules/esm/module_job:76:40)
    at link (node:internal/modules/esm/module_job:75:36)
```

# 解決コマンド

```
 npm install vite --save-dev
```

