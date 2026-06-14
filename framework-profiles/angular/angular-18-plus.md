# Framework Profile — Angular 18+

> Profilo per Angular 18, 19, 20 e versioni successive al ciclo "signal-first".
> Eredita e supera il profilo Angular 17.

---

## Identità del Profilo

```yaml
FRAMEWORK:         Angular
VERSION:           18+
STATUS:            modern / signal-first
```

---

## Differenze chiave rispetto ad Angular 17

### Control Flow — ora stabile
- `@if`, `@for`, `@switch` sono **stabili** da v18: usa sempre questi al posto di `*ngIf`, `*ngFor`, `*ngSwitch`
- `@for` richiede `track`: `@for (item of items(); track item.id)`
- `@defer` stabile da v17.3: usa per lazy rendering di sezioni pesanti

```html
<!-- ✅ v18+ -->
@if (isLoading()) {
  <app-spinner />
} @else {
  @for (item of items(); track item.id) {
    <app-card [data]="item" />
  } @empty {
    <p>{{ 'COMMON.EMPTY_LIST' | translate }}</p>
  }
}
```

### Signal-based Inputs (v17.1+, stabili v18)
- Sostituisce `@Input()` con `input()` e `input.required()`
- Il tipo è inferito automaticamente
- Compatibile con `computed()` e `effect()`

```typescript
// ✅ v18+ — input come signal
readonly userId = input.required<string>();
readonly label = input('default label');   // con valore di default

// Computed che dipende da un input
readonly displayName = computed(() => `User #${this.userId()}`);
```

### Signal-based Outputs (v17.3+)
```typescript
// ✅ v18+
readonly selected = output<ItemDto>();

// Emissione
this.selected.emit(item);
```

### Signal-based Queries (v18)
- `viewChild()`, `viewChildren()`, `contentChild()`, `contentChildren()` come signals

```typescript
readonly searchInput = viewChild.required<ElementRef>('searchInput');
```

### `toSignal` e `toObservable`
- Usa `toSignal()` per convertire Observable → Signal (es. HTTP response)
- Usa `toObservable()` per il percorso inverso

```typescript
readonly items = toSignal(this.service.getAll(), { initialValue: [] });
```

### `resource()` (v19, sperimentale)
- API per data fetching async signal-based (sperimentale in v19, valuta adozione)
- Alternativa a `toSignal(observable)` con gestione loading/error integrata

---

## Pattern Moderno Completo (v18+)

```typescript
@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [/* ... */],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (isLoading()) {
      <app-spinner />
    } @else if (error()) {
      <app-error [message]="error()!" />
    } @else {
      @for (user of users(); track user.id) {
        <app-user-card [user]="user" (selected)="onSelect($event)" />
      } @empty {
        <p>{{ 'USERS.EMPTY' | translate }}</p>
      }
    }
  `
})
export class UserListComponent {
  private readonly service = inject(UserService);

  // Signal-based data fetching
  readonly users = toSignal(this.service.getAll(), { initialValue: [] });
  readonly isLoading = signal(false);
  readonly error = signal<string | null>(null);

  // Signal-based output
  readonly userSelected = output<User>();

  onSelect(user: User): void {
    this.userSelected.emit(user);
  }
}
```

---

## Anti-pattern da evitare in v18+

- ❌ `*ngIf`, `*ngFor`: migra al nuovo control flow
- ❌ `@Input()` / `@Output()` decoratori: preferisci `input()` / `output()` per nuovo codice
- ❌ `@ViewChild` decoratore: usa `viewChild()` signal
- ❌ `subscribe()` senza cleanup: usa `toSignal()` dove possibile
- ❌ `NgModule` di qualsiasi tipo tranne routing

---

## Versioning Tracker

| Feature | Angular 17 | Angular 18 | Angular 19 | Angular 20 |
|---------|-----------|-----------|-----------|-----------|
| Standalone default | ✅ | ✅ | ✅ | ✅ |
| `@if`/`@for` stabili | ⚠️ preview | ✅ | ✅ | ✅ |
| `input()` / `output()` | ✅ v17.1 | ✅ | ✅ | ✅ |
| `viewChild()` signal | ❌ | ✅ | ✅ | ✅ |
| `resource()` | ❌ | ❌ | ⚠️ sperimentale | ✅ stabile (v20) |
| `linkedSignal()` | ❌ | ❌ | ✅ | ✅ |
| Zoneless (experimental) | ❌ | ⚠️ | ⚠️ | ✅ stabile (v20) |

> Aggiorna questa tabella al rilascio di nuove versioni.
