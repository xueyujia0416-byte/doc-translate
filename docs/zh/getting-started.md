# react-cool-kit 快速开始

一套实用的 React Hooks 和工具函数集合，用于日常开发。

## 安装

```bash
npm install react-cool-kit
# 或
yarn add react-cool-kit
```

## 基本用法

```javascript
import { useDebounce, useThrottle, useLocalStorage } from 'react-cool-kit';

function SearchComponent() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    // 仅在用户停止输入 300ms 后才发起请求
    fetchResults(debouncedQuery);
  }, [debouncedQuery]);

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

## 环境要求

- React 16.8+（需要 Hooks 支持）
- Node.js 14+
