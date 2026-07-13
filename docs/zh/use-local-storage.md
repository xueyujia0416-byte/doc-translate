# useLocalStorage

将状态持久化到 `localStorage` 中，并在不同浏览器标签页之间保持同步。

## API

```typescript
function useLocalStorage<T>(key: string, initialValue: T): [T, (value: T) => void]
```

### 参数

| 参数           | 类型     | 默认值 | 说明                           |
|----------------|----------|--------|--------------------------------|
| `key`          | `string` | —      | localStorage 中使用的键名        |
| `initialValue` | `T`      | —      | 键名不存在时使用的默认值          |

### 返回值

返回一个元组 `[storedValue, setValue]`，用法与 `useState` 类似。

## 示例

```javascript
import { useLocalStorage } from 'react-cool-kit';

function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage('app-theme', 'light');

  return (
    <div className={`app ${theme}`}>
      <p>当前主题: {theme}</p>
      <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        切换主题
      </button>
    </div>
  );
}
```

## 注意事项

- 自动处理 JSON 的序列化与反序列化。
- 通过浏览器的 `storage` 事件实现跨标签页状态同步。
- 如果键名不存在或解析失败，返回 `initialValue`。
