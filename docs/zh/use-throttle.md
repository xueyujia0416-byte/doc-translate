# useThrottle

将值的更新频率限制为每个指定间隔至多一次。适用于滚动事件处理、按钮点击防重复和频率限制等场景。

## API

```typescript
function useThrottle<T>(value: T, interval?: number): T
```

### 参数

| 参数       | 类型     | 默认值  | 说明                         |
|------------|----------|---------|------------------------------|
| `value`    | `T`      | —       | 需要进行节流处理的值           |
| `interval` | `number` | `300`   | 两次值更新之间的最小间隔（毫秒）|

### 返回值

返回节流后的值。

## 示例

```javascript
import { useThrottle } from 'react-cool-kit';

function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);
  const throttledY = useThrottle(scrollY, 200);

  useEffect(() => {
    const handler = () => setScrollY(window.scrollY);
    window.addEventListener('scroll', handler);
    return () => window.removeEventListener('scroll', handler);
  }, []);

  return <div>节流后的滚动位置: {throttledY}px</div>;
}
```

## 注意事项

- 默认间隔为 300ms。
- 与防抖（debounce）不同，节流保证每个间隔内至少更新一次。
- 组件卸载时自动清理内部定时器。
