1.创建.eslintrc.js文件

``` javascript
  module.exports = {
    root: true,
    env: {
        node: true
    },
    'extends': [
        'plugin:vue/strongly-recommended',
        '@vue/standard'
    ],
    parserOptions: {
        parser: 'babel-eslint'
    },
    rules: {

        // ? javascript rules
        // 开发模式允许使用console
        'no-console': process.env.NODE_ENV === 'production' ? 'error' : 'off',
        // 开发环境允许使用调试 (生产模式禁用)
        'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off',
        // 允许使用 async-await
        'generator-star-spacing': 'off',
        // 禁止使用 var
        'no-var': 'error',
        // 函数名括号前不需要有空格
        'space-before-function-paren': 'off',
        // 代码块中避免多余留白
        'padded-blocks': 'off',
        // 最多出现3个连续空行
        'no-multiple-empty-lines': ['error', {
            'max': 3,
            'maxBOF': 1
        }],

        // 自定义规则
        "no-eval": 0,
        "eqeqeq": 0,
        "no-unused-vars": [
            "error",
            {
                "argsIgnorePattern": "commit"
            }
        ],
        // 自定义规则

        // ? vue rules
        // html属性必须换行
        'vue/max-attributes-per-line': 'off',
        // 没有内容的元素需要使用闭合标签
        'vue/html-self-closing': 'off'
    },
    // 配置全局变量
    globals: {
        $: true
    }
  }
```

2.vscode配置 eslint + vetur

```javascript
{
    "extensions.ignoreRecommendations": false,
    "files.associations": {
        "*.vue": "vue",
        "*.wxml": "html",
        "*.wxss": "css"
    },
    "[scss]": {},
    "git.autofetch": true,
    "editor.fontSize": 16, //以像素为单位控制字号
    // "editor.fontFamily": "monospace",                            //控制字体系列
    "git.enableSmartCommit": true, //在没有暂存的更改时提交所有更改
    "explorer.confirmDelete": true, //控制资源管理器是否应在删除文件到废纸篓时进行确认
    "editor.wordWrap": "on", //控制折行方式  off-禁用折行  on-根据视区宽度折行
    // "editor.formatOnType": true, //控制编辑器是否应在键入后自动设置行的格式
    // "workbench.colorTheme": "Visual Studio Dark", //指定工作台中使用的颜色主题
    //打开新页面  welcomePage-打开默认页面  none-不打开
    "workbench.startupEditor": "newUntitledFile", 
    //控制在资源管理器内拖放移动文件或文件夹时是否进行确认
    "explorer.confirmDragAndDrop": false, 
    "window.zoomLevel": 0, //调整窗口的缩放级别。原始大小是 0
    // "gitlens.advanced.messages": {
    //     "suppressCommitHasNoPreviousCommitWarning": false,
    //     "suppressCommitNotFoundWarning": false,
    //     "suppressFileNotUnderSourceControlWarning": false,
    //     "suppressGitVersionWarning": false,
    //     "suppressLineUncommittedWarning": false,
    //     "suppressNoRepositoryWarning": false,
    //     "suppressResultsExplorerNotice": false,
    //     "suppressShowKeyBindingsNotice": true
    // },
    "git.confirmSync": false,
    //保存时设置文件的格式。格式化程序必须可用，不能自动保存文件，并且不能关闭编辑器
    // "gitlens.historyExplorer.enabled": true, 
    "vetur.format.defaultFormatterOptions": {
        "js-beautify-html": {
            "wrap_attributes": "force-expand-multiline" //强制展开多行
            // "wrap_attributes": "force-aligned"
        },
        "prettyhtml": {
            "printWidth": 100,
            "singleQuote": true,
            "wrapAttributes": false,
            "sortAttributes": true,
        },
         "prettier": {
            "semi": false, // 去掉自动分号
        }
    },
    "beautify.config": {
        "brace_style": "collapse,preserve-inline" //解决花括号中换行
    },
    "vetur.format.defaultFormatter.js": "vscode-typescript", //格式化js代码
    "vetur.format.defaultFormatter.html": "js-beautify-html", //格式化html代码
    "editor.formatOnSave": true,
    "vetur.format.options.tabSize": 2,
    // "vetur.format.options.useTabs": true, //是否在每一行的末尾添加分号
    "editor.tabSize": 2,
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
    "eslint.autoFixOnSave": true

}
```