# useDebounce

Delays updating a value until a specified time has passed since the last change. Useful for search inputs and resize handlers.

## API

```typescript
function useDebounce<T>(value: T, delay?: number): T
```

### Parameters

| Parameter | Type   | Default | Description                            |
|-----------|--------|---------|----------------------------------------|
| `value`   | `T`    | —       | The value to debounce                  |
| `delay`   | `number` | `300` | Delay in milliseconds before updating |

### Returns

The debounced value, updated only after `delay` ms of inactivity.

## Example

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
        placeholder="Type to search..."
      />
      <p>Searching for: {debouncedInput}</p>
    </div>
  );
}
```

## Notes

- The default delay is 300ms if not specified.
- The hook uses `setTimeout` internally and cleans up on unmount.
- For very fast-changing values, consider a shorter delay.
