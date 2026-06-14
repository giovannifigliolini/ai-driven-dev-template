# Folder Structure & Naming Conventions

> Struttura di riferimento. Personalizza i path in `core/project.config.md`.
> Gli agenti usano i valori di `SRC_ROOT`, `PAGES_DIR`, ecc. — non i path hardcoded qui.

---

## Struttura Standard (Frontend SPA)

```
{{SRC_ROOT}}/
├── pages/                  # Smart components (container) — gestiscono stato e logica
│   ├── feature-a/
│   │   ├── feature-a.page.ts
│   │   ├── feature-a.page.html
│   │   ├── feature-a.page.scss
│   │   └── feature-a.page.spec.ts
│   └── feature-b/
│       └── ...
│
├── components/             # Presentational components (dumb) — solo @Input/@Output
│   ├── shared/             # Usati da più feature
│   │   ├── nome-component/
│   │   │   ├── nome-component.component.ts
│   │   │   ├── nome-component.component.html
│   │   │   ├── nome-component.component.scss
│   │   │   └── nome-component.component.spec.ts
│   └── feature-a/         # Specifici di una feature (se non riutilizzabili)
│
├── models/                 # Tipi, interfacce, DTO, enum — nessuna logica
│   ├── dto/
│   │   └── nome.dto.ts
│   ├── interfaces/
│   │   └── nome.model.ts
│   └── enums/
│       └── nome.enum.ts
│
├── services/               # Logica di business e chiamate HTTP
│   ├── api/                # Service che chiamano API esterne
│   │   ├── nome.service.ts
│   │   └── nome.service.mock.ts
│   └── core/               # Service interni (auth, logger, storage, etc.)
│       └── auth.service.ts
│
├── pipes/                  # Custom pipe
│   └── nome.pipe.ts
│
├── directives/             # Custom directive
│   └── nome.directive.ts
│
└── guards/                 # Route guards
    └── auth.guard.ts
```

---

## Naming Conventions

### File

| Tipo | Pattern | Esempio |
|------|---------|---------|
| Page (smart) | `nome.page.ts` | `user-list.page.ts` |
| Component (presentational) | `nome.component.ts` | `user-card.component.ts` |
| Service API | `nome.service.ts` | `user.service.ts` |
| Mock Service | `nome.service.mock.ts` | `user.service.mock.ts` |
| DTO | `nome.dto.ts` | `user.dto.ts` |
| Interface/Model | `nome.model.ts` | `user.model.ts` |
| Enum | `nome.enum.ts` | `user-role.enum.ts` |
| Pipe | `nome.pipe.ts` | `date-format.pipe.ts` |
| Directive | `nome.directive.ts` | `highlight.directive.ts` |
| Guard | `nome.guard.ts` | `auth.guard.ts` |
| Test | `*.spec.ts` | `user-card.component.spec.ts` |

### Classi e Interfacce TypeScript

| Tipo | Convenzione | Esempio |
|------|------------|---------|
| Component | PascalCase + suffisso | `UserCardComponent` |
| Service | PascalCase + `Service` | `UserService` |
| Mock Service | PascalCase + `ServiceMock` | `UserServiceMock` |
| DTO | PascalCase + `Dto` | `UserDto` |
| Interface | PascalCase (no `I` prefix) | `UserModel` |
| Enum | PascalCase | `UserRole` |
| Enum values | SCREAMING_SNAKE_CASE | `UserRole.ADMIN` |

### Selector Angular

- Componenti page: `app-nome-pagina` → `<app-user-list>`
- Componenti shared: `app-nome-componente` → `<app-user-card>`
- Pipe: camelCase → `{{ value | dateFormat }}`
- Directive: camelCase → `appHighlight`

### Chiavi i18n

```
SEZIONE.SOTTO_SEZIONE.CHIAVE
```

Esempi:
```json
{
  "USER_LIST": {
    "TITLE": "Lista Utenti",
    "EMPTY": "Nessun utente trovato",
    "ADD_BUTTON": "Aggiungi utente"
  },
  "COMMON": {
    "SAVE": "Salva",
    "CANCEL": "Annulla",
    "LOADING": "Caricamento..."
  },
  "ERRORS": {
    "REQUIRED": "Campo obbligatorio",
    "NETWORK": "Errore di rete. Riprova più tardi."
  }
}
```

---

## Struttura Feature-Based (configurazione attiva del progetto)

Il progetto **ai-first** usa una struttura per feature verticali anziché per tipo:

```
src/app/
├── core/                        # Singleton: guards, interceptors, auth service
│   ├── guards/
│   └── interceptors/
│
├── shared/                      # Componenti e pipe riusabili tra feature
│   ├── components/
│   └── pipes/
│
└── features/
    ├── users/                   # Feature "users" (esempio)
    │   ├── pages/
    │   │   ├── users-list/
    │   │   │   ├── users-list.page.ts
    │   │   │   ├── users-list.page.html
    │   │   │   └── users-list.page.spec.ts
    │   │   └── user-detail/
    │   │       └── ...
    │   ├── components/
    │   │   └── user-card/
    │   │       ├── user-card.component.ts
    │   │       ├── user-card.component.html
    │   │       └── user-card.component.spec.ts
    │   ├── services/
    │   │   ├── users.service.ts
    │   │   └── users.service.mock.ts
    │   ├── models/
    │   │   └── user.model.ts
    │   └── users.routes.ts
    │
    └── orders/                  # Feature "orders" (esempio)
        └── ...
```

**Regola per gli agenti**: quando `PAGES_DIR` / `COMPONENTS_DIR` / `MODELS_DIR` / `SERVICES_DIR`
contengono il placeholder `<feature>`, sostituiscilo con il nome della feature corrente
(es. `users`, `orders`, `products`) prima di creare o cercare file.

---

## Regole di Posizionamento

1. **Un file = una responsabilità**: un componente per file, un service per file
2. **Profondità massima 3 livelli** sotto `{{SRC_ROOT}}/pages/` o `{{SRC_ROOT}}/components/`
3. **Barrel files** (`index.ts`) opzionali: solo per librerie riutilizzabili, non per feature interne
4. **Assets statici**: `src/assets/` (immagini, font, i18n, mock data per sviluppo)
5. **Environments**: `src/environments/` — mai committare valori segreti reali
