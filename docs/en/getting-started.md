# Getting Started with react-cool-kit

A collection of useful React hooks and utilities for everyday development.

## Installation

```bash
npm install react-cool-kit
# or
yarn add react-cool-kit
```

## Basic Usage

```javascript
import { useDebounce, useThrottle, useLocalStorage } from 'react-cool-kit';

function SearchComponent() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    // API call only fires 300ms after user stops typing
    fetchResults(debouncedQuery);
  }, [debouncedQuery]);

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

## Requirements

- React 16.8+ (Hooks support required)
- Node.js 14+
