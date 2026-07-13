# Express.js 快速入门

Express 是一个快速、灵活、极简的 Node.js Web 框架。

## 安装

```bash
npm install express
```

## Hello World

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`服务器运行在 http://localhost:${port}`);
});
```

## 路由

路由定义采用以下结构：

```
app.METHOD(PATH, HANDLER)
```

### 参数说明

| 参数     | 类型       | 说明                           |
|----------|------------|--------------------------------|
| `app`    | `object`   | Express 应用实例                |
| `METHOD` | `string`   | HTTP 请求方法（get、post 等）     |
| `PATH`   | `string`   | 服务器上的路径                   |
| `HANDLER` | `function` | 路由匹配时执行的回调函数          |

## 注意事项

- Express 是最流行的 Node.js Web 框架
- 支持中间件以扩展功能
- 构建于 Node.js 的 http 模块之上
