# Framework Profile — React 18

> Profilo per React 18 con functional components e hooks.
> Presuppone TypeScript e un bundler moderno (Vite o Create React App).

---

## Identità del Profilo

```yaml
FRAMEWORK:         React
VERSION:           18
STATUS:            modern / hooks-first
```

---

## Pattern Obbligatori

### Struttura Componente

```tsx
import { FC, useEffect, useState } from 'react';
import { useTranslation } from 'react-i18next';

interface UserListProps {
  title?: string;
  onSelect?: (user: User) => void;
}

const UserList: FC<UserListProps> = ({ title, onSelect }) => {
  const { t } = useTranslation();
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(false);

  useEffect(() => {
    let cancelled = false;
    setIsLoading(true);
    userService.getAll().then(data => {
      if (!cancelled) { setUsers(data); setIsLoading(false); }
    });
    return () => { cancelled = true; };
  }, []);

  if (isLoading) return <Spinner />;

  return (
    <ul aria-label={t('USER_LIST.TITLE')}>
      {users.map(user => (
        <UserCard key={user.id} user={user} onSelect={onSelect} />
      ))}
      {users.length === 0 && <li>{t('USER_LIST.EMPTY')}</li>}
    </ul>
  );
};

export default UserList;
```

### Hooks di stato

```tsx
// useState per stato locale
const [count, setCount] = useState(0);

// useReducer per stato complesso
const [state, dispatch] = useReducer(reducer, initialState);

// useContext per stato globale
const theme = useContext(ThemeContext);
```

### Cleanup nei side-effect

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch('/api/data', { signal: controller.signal })
    .then(res => res.json())
    .then(setData)
    .catch(err => { if (err.name !== 'AbortError') setError(err); });
  return () => controller.abort();
}, []);
```

### Custom Hook per logica riusabile

```tsx
function useUsers() {
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    let cancelled = false;
    setIsLoading(true);
    userService.getAll()
      .then(data => { if (!cancelled) setUsers(data); })
      .catch(err => { if (!cancelled) setError(err); })
      .finally(() => { if (!cancelled) setIsLoading(false); });
    return () => { cancelled = true; };
  }, []);

  return { users, isLoading, error };
}
```

### Memoization

```tsx
// useMemo per calcoli costosi
const sortedUsers = useMemo(() => [...users].sort(...), [users]);

// useCallback per handler passati come prop
const handleSelect = useCallback((user: User) => {
  onSelect?.(user);
}, [onSelect]);

// React.memo per componenti puri
const UserCard = React.memo(({ user, onSelect }: UserCardProps) => { ... });
```

---

## i18n (react-i18next)

```tsx
import { useTranslation } from 'react-i18next';

const { t } = useTranslation();

// Template
<p>{t('USER_LIST.TITLE')}</p>

// Attributi
<button aria-label={t('COMMON.CLOSE')}>X</button>
```

---

## Mock Strategy

```tsx
// service/user.service.ts
export const userService = {
  getAll: () => fetch('/api/users').then(r => r.json())
};

// service/user.service.mock.ts
export const userServiceMock = {
  getAll: () => Promise.resolve(MOCK_USERS)
};

// Selezione via env
import { userService } from './user.service';
import { userServiceMock } from './user.service.mock';

export const activeUserService =
  import.meta.env.VITE_USE_MOCK === 'true' ? userServiceMock : userService;
```

---

## Accessibilità (ARIA)

```tsx
// Attributi ARIA diretti in JSX (non binding come Angular)
<button
  aria-label={t('COMMON.CLOSE')}
  aria-expanded={isOpen}
  onClick={handleClose}
>
  X
</button>

// role su elementi custom interattivi
<div role="button" tabIndex={0} onKeyDown={handleKeyDown} onClick={handleClick}>
  ...
</div>
```

---

## Anti-pattern da evitare in React 18

- ❌ Class components: usa functional components
- ❌ `useEffect` senza cleanup su fetch/subscribe
- ❌ Mutazione diretta dello stato: `state.items.push(x)` → usa spread/immer
- ❌ Key prop con index per liste dinamiche
- ❌ Stringhe hardcoded fuori da `t()` (se i18n abilitato)
- ❌ `any` in TypeScript senza giustificazione
