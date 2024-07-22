Welcome to the my-app wiki!
使用 Create React App (CRA) 和 Electron 构建一个桌面应用是一种流行的方式，既能享受到 React 的开发体验，又能利用 Electron 实现跨平台的桌面应用。

以下是一个简要指南，展示如何使用 Create React App 配合 Electron 创建一个简单的桌面应用。

### 步骤 1：创建 React 应用

首先，使用 Create React App 创建一个新的 React 应用：

```bash
npx create-react-app my-electron-app
cd my-electron-app
```

### 步骤 2：安装 Electron 及相关依赖

接下来，在现有的 React 项目中安装 Electron 及其他相关依赖：

```bash
npm install electron electron-builder wait-on concurrently --save-dev
```

依赖说明：
- `electron`：核心的 Electron 包。
- `electron-builder`：打包 Electron 应用的工具。
- `wait-on`：用于等待某个资源可用（例如，等待 React 应用完成编译）。
- `concurrently`：并行运行多个命令。

### 步骤 3：创建 Electron 主进程文件

在项目根目录下创建一个 `public/electron.js` 文件，这是 Electron 主进程的入口文件：

**public/electron.js**：

```javascript
const { app, BrowserWindow } = require('electron');
const path = require('path');
const isDev = require('electron-is-dev');

function createWindow() {
  const mainWindow = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      nodeIntegration: true
    },
  });

  mainWindow.loadURL(
    isDev
      ? 'http://localhost:3000'
      : `file://${path.join(__dirname, '../build/index.html')}`
  );

  if (isDev) {
    mainWindow.webContents.openDevTools();
  }
}

app.on('ready', createWindow);

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow();
  }
});
```

### 步骤 4：更新 package.json 脚本

更新 `package.json` 文件，添加用于启动和打包 Electron 应用的脚本：

**package.json**：

```json
{
  "name": "my-electron-app",
  "version": "1.0.0",
  "private": true,
  "main": "public/electron.js",
  "dependencies": {
    "react": "^17.0.2",
    "react-dom": "^17.0.2",
    "react-scripts": "4.0.3"
  },
  "devDependencies": {
    "concurrently": "^6.0.2",
    "electron": "^13.0.0",
    "electron-builder": "^22.10.5",
    "wait-on": "^5.3.0"
  },
  "scripts": {
    "start": "concurrently \"react-scripts start\" \"wait-on http://localhost:3000 && electron .\"",
    "build": "react-scripts build",
    "electron-build": "electron-builder",
    "preelectron-pack": "npm run build",
    "electron-pack": "npm run electron-build"
  },
  "homepage": "./",
  "build": {
    "appId": "com.example.app",
    "productName": "MyElectronApp",
    "files": [
      "build/**/*",
      "public/electron.js"
    ],
    "mac": {
      "category": "public.app-category.utilities"
    },
    "win": {
      "target": "nsis",
      "publisherName": "My Company"
    },
    "linux": {
      "target": "AppImage",
      "maintainer": "My Company",
      "vendor": "My Company"
    }
  }
}
```

### 步骤 5：运行开发环境

现在你可以通过以下命令启动开发环境：

```bash
npm start
```

该命令会并行运行 React 开发服务器和 Electron，等待 React 应用启动后，Electron 会自动加载应用。

### 步骤 6：打包应用

使用 Electron Builder 打包你的应用：

```bash
npm run electron-pack
```

这会构建 React 应用，并使用 Electron Builder 打包成可执行的桌面应用。

### 结论

通过这些简单的步骤，就可以使用 Create React App 和 Electron 创建一个跨平台的桌面应用。这个架构让你可以充分利用 React 和 Web 技术的优势，同时还能够构建具有原生功能的桌面应用。