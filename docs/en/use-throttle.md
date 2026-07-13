# useThrottle

Limits how often a value can update to at most once per specified interval. Useful for scroll handlers, button clicks, and rate-limiting.

## API

```typescript
function useThrottle<T>(value: T, interval?: number): T
```

### Parameters

| Parameter  | Type     | Default | Description                              |
|------------|----------|---------|------------------------------------------|
| `value`    | `T`      | —       | The value to throttle                    |
| `interval` | `number` | `300`   | Minimum time (ms) between value updates  |

### Returns

The throttled value.

## Example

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

  return <div>Throttled scroll position: {throttledY}px</div>;
}
```

## Notes

- The default interval is 300ms.
- Unlike debounce, throttle guarantees at least one update per interval.
- Cleans up internal timers on unmount.
