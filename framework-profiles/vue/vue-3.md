# Framework Profile — Vue 3

> Profilo per Vue 3 con Composition API e `<script setup>`.
> Presuppone TypeScript e Vite come bundler.

---

## Identità del Profilo

```yaml
FRAMEWORK:         Vue
VERSION:           3
STATUS:            modern / composition-api
```

---

## Pattern Obbligatori

### Struttura Componente (Composition API + `<script setup>`)

```vue
<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useI18n } from 'vue-i18n';
import type { User } from '@/models/user.model';
import { userService } from '@/services/user.service';

interface Props {
  title?: string;
}
interface Emits {
  (e: 'select', user: User): void;
}

const props = withDefaults(defineProps<Props>(), { title: '' });
const emit = defineEmits<Emits>();
const { t } = useI18n();

const users = ref<User[]>([]);
const isLoading = ref(false);
const error = ref<string | null>(null);

let controller: AbortController | null = null;

onMounted(async () => {
  controller = new AbortController();
  isLoading.value = true;
  try {
    users.value = await userService.getAll({ signal: controller.signal });
  } catch (e) {
    if ((e as Error).name !== 'AbortError') error.value = t('ERRORS.NETWORK');
  } finally {
    isLoading.value = false;
  }
});

onUnmounted(() => controller?.abort());

const onSelect = (user: User) => emit('select', user);
</script>

<template>
  <div>
    <div v-if="isLoading" role="status" :aria-label="t('COMMON.LOADING')">
      <AppSpinner />
    </div>
    <template v-else-if="users.length">
      <UserCard
        v-for="user in users"
        :key="user.id"
        :user="user"
        @select="onSelect"
      />
    </template>
    <p v-else>{{ t('USER_LIST.EMPTY') }}</p>
  </div>
</template>
```

### Reactivity

```typescript
// ref per valori primitivi e oggetti
const count = ref(0);
const user = ref<User | null>(null);

// reactive per oggetti complessi
const form = reactive({ name: '', email: '' });

// computed per valori derivati
const fullName = computed(() => `${form.name} ${form.surname}`);

// watch per side-effect su cambio dati
watch(userId, async (newId) => {
  user.value = await userService.getById(newId);
});

// watchEffect per side-effect reattivi
watchEffect(() => {
  document.title = `${appName} — ${currentPage.value}`;
});
```

### Composable (hook riusabili)

```typescript
// composables/useUsers.ts
export function useUsers() {
  const users = ref<User[]>([]);
  const isLoading = ref(false);
  const error = ref<string | null>(null);

  const loadUsers = async () => {
    isLoading.value = true;
    try {
      users.value = await userService.getAll();
    } catch {
      error.value = 'Errore nel caricamento';
    } finally {
      isLoading.value = false;
    }
  };

  onMounted(loadUsers);

  return { users, isLoading, error, reload: loadUsers };
}
```

---

## i18n (vue-i18n)

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n';
const { t } = useI18n();
</script>

<template>
  <!-- Testo -->
  <p>{{ t('USER_LIST.TITLE') }}</p>

  <!-- Attributi -->
  <button :aria-label="t('COMMON.CLOSE')">X</button>
</template>
```

---

## Mock Strategy

```typescript
// services/user.service.ts
export const userService = {
  getAll: () => fetch('/api/users').then(r => r.json())
};

// services/user.service.mock.ts
export const userServiceMock = {
  getAll: () => Promise.resolve(MOCK_USERS)
};

// Selezione via env
export const activeUserService =
  import.meta.env.VITE_USE_MOCK === 'true' ? userServiceMock : userService;
```

---

## Accessibilità (ARIA)

```vue
<template>
  <!-- Binding ARIA diretto (Vue usa :attr per binding) -->
  <button
    :aria-label="t('COMMON.CLOSE')"
    :aria-expanded="isOpen"
    @click="handleClose"
  >
    X
  </button>

  <!-- Elementi interattivi custom -->
  <div
    role="button"
    tabindex="0"
    @click="handleClick"
    @keydown.enter="handleClick"
    @keydown.space.prevent="handleClick"
  >
    ...
  </div>
</template>
```

---

## Anti-pattern da evitare in Vue 3

- ❌ Options API: usa sempre `<script setup>` + Composition API
- ❌ `v-for` senza `:key`
- ❌ Mutazione diretta di props: emetti eventi invece
- ❌ Logica nei template oltre a operatori ternari semplici: sposta in computed
- ❌ `any` in TypeScript senza giustificazione
- ❌ Stringhe hardcoded fuori da `t()` (se i18n abilitato)
- ❌ Watch senza cleanup su chiamate async
