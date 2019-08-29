Welcome to the vue-cli3 wiki!

#### eslint的格式自动保存的配置
1. package.json的配置
   ``` json
     { 
       "eslintConfig": { 
           "rules": {
                "no-console": "off",
                 "no-unused-vars": ["error", {
                     "argsIgnorePattern": "commit" //commit不提示为定义
                 }],
                "prettier/prettier": [
                 "error",
                {
                   "singleQuote": true,
                    "trailingComma": "none",
                    "bracketSpacing": true,
                    "jsxBracketSameLine": true
                 }
             ]
          },
       }
     }
    ```

2. vscode编辑器的配置
   * 首先下载插件
    * vetur + eslint 格式化vue文件以及规范vue的格式
    * beautify 用于格式化css文件以及scss,less文件
     
3. 配置VScode 的setting.json
         
   ```javascript
       {
           "extensions.ignoreRecommendations": false,
           "files.associations": {
                "*.vue": "vue"
            },
            "[scss]": {},
            "git.autofetch": true,
            "editor.fontSize": 16, //以像素为单位控制字号
            // "editor.fontFamily": "monospace", //控制字体系列
            "git.enableSmartCommit": true, //在没有暂存的更改时提交所有更改
            "explorer.confirmDelete": true, //控制资源管理器是否应在删除文件到废纸篓时进行确认
            "editor.wordWrap": "on", //控制折行方式  off-禁用折行  on-根据视区宽度折行
            "editor.formatOnType": true, //控制编辑器是否应在键入后自动设置行的格式
            "vetur.format.defaultFormatter.js": "vscode-typescript", //格式化js代码
            "vetur.format.defaultFormatter.html": "js-beautify-html", //格式化html代码
            // "workbench.colorTheme": "Visual Studio Dark", //指定工作台中使用的颜色主题
            "workbench.startupEditor": "newUntitledFile", //打开新页面  welcomePage-打开默认页面  none-不打开
            "explorer.confirmDragAndDrop": false, //控制在资源管理器内拖放移动文件或文件夹时是否进行确认
            "window.zoomLevel": 0, //调整窗口的缩放级别。原始大小是 0
            "gitlens.advanced.messages": {
                 "suppressCommitHasNoPreviousCommitWarning": false,
                 "suppressCommitNotFoundWarning": false,
                 "suppressFileNotUnderSourceControlWarning": false,
                 "suppressGitVersionWarning": false,
                 "suppressLineUncommittedWarning": false,
                 "suppressNoRepositoryWarning": false,
                 "suppressResultsExplorerNotice": false,
                 "suppressShowKeyBindingsNotice": true
           },
           "git.confirmSync": false,
           "gitlens.historyExplorer.enabled": true, //保存时设置文件的格式。格式化程序必须可用，不能自动保存文件，并且不能关闭编辑器
           "vetur.format.defaultFormatterOptions": {
                "js-beautify-html": {
                     "wrap_attributes": "auto"
                     // "wrap_attributes": "force-aligned"
                 },
                 "prettyhtml": {
                     "printWidth": 100,
                     "singleQuote": true,
                     "wrapAttributes": false,
                     "sortAttributes": false
                  }
             },
             "vetur.format.options.tabSize": 2,
             "vetur.format.options.useTabs": true,
             "editor.tabSize": 2,
             "eslint.autoFixOnSave": true,
             "eslint.validate": [
                 "javascript",
                 "javascriptreact",
                 {
                    "language": "html",
                    "autoFix": true
                 },
                 {
                    "language": "vue",
                    "autoFix": true
                }
           ],
           "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue" // 设置花括号不换行
       }
     }

 ```










