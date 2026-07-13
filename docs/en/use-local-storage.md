# useLocalStorage

Persists state to `localStorage` and keeps it in sync across browser tabs.

## API

```typescript
function useLocalStorage<T>(key: string, initialValue: T): [T, (value: T) => void]
```

### Parameters

| Parameter      | Type     | Default | Description                          |
|----------------|----------|---------|--------------------------------------|
| `key`          | `string` | —       | The localStorage key                 |
| `initialValue` | `T`      | —       | Fallback value if key does not exist |

### Returns

A tuple `[storedValue, setValue]`, similar to `useState`.

## Example

```javascript
import { useLocalStorage } from 'react-cool-kit';

function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage('app-theme', 'light');

  return (
    <div className={`app ${theme}`}>
      <p>Current theme: {theme}</p>
      <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        Toggle Theme
      </button>
    </div>
  );
}
```

## Notes

- Handles JSON serialization/deserialization automatically.
- Syncs state across browser tabs via the `storage` event.
- Returns `initialValue` if the key doesn't exist or parsing fails.
