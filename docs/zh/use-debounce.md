# useDebounce

将值的更新延迟到自上次变化以来经过指定时间后才执行。适用于搜索输入框和窗口大小调整等场景。

## API

```typescript
function useDebounce<T>(value: T, delay?: number): T
```

### 参数

| 参数    | 类型     | 默认值  | 说明                       |
|---------|----------|---------|----------------------------|
| `value` | `T`      | —       | 需要进行防抖处理的值         |
| `delay` | `number` | `300`   | 延迟时间（毫秒），之后才更新  |

### 返回值

返回防抖后的值，仅在无新变化的 `delay` 毫秒后才会更新。

## 示例

```javascript
import { useDebounce } from 'react-cool-kit';

function SearchBox() {
  const [input, setInput] = useState('');
  const debouncedInput = useDebounce(input, 500);

  useEffect(() => {
    if (debouncedInput) {
      fetch(`/api/search?q=${debouncedInput}`)
        .then(res => res.json())
        .then(setResults);
    }
  }, [debouncedInput]);

  return (
    <div>
      <input
        value={input}
        onChange={e => setInput(e.target.value)}
        placeholder="输入关键词搜索..."
      />
      <p>正在搜索: {debouncedInput}</p>
    </div>
  );
}
```

## 注意事项

- 如未指定延迟时间，默认使用 300ms。
- 内部使用 `setTimeout` 实现，组件卸载时自动清理定时器。
- 对于变化非常频繁的值，建议使用更短的延迟时间。
