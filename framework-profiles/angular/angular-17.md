# Framework Profile — Angular 17

> Profilo per Angular 17. Introduce standalone di default, il nuovo control flow
> (`@if`/`@for` in developer preview) e i signal-based inputs (v17.1+).
> Per Angular 18 e successivi usa `framework-profiles/angular/angular-18-plus.md`.

---

## Identità del Profilo

```yaml
FRAMEWORK:         Angular
VERSION:           17
STATUS:            transitional / standalone-default
```

---

## Novità rispetto a v16

### Standalone di default

Da v17 i componenti generati con CLI sono standalone per default:

```typescript
@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [CommonModule, MatTableModule, TranslateModule],
  templateUrl: './user-list.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserListComponent {}
```

### Nuovo Control Flow (developer preview in v17, stabile in v18)

```html
<!-- ✅ v17 — usa @if e @for ma sono ancora in preview -->
@if (isLoading()) {
  <app-spinner />
} @else {
  @for (user of users(); track user.id) {
    <app-user-card [user]="user" />
  } @empty {
    <p>{{ 'USERS.EMPTY' | translate }}</p>
  }
}
```

> **Nota**: in v17 il nuovo control flow è stabile ma non ancora default nel CLI.
> In v18 diventa stabile e raccomandato. Puoi usarlo in v17 ma valuta la migrazione a v18+.

### Signal-based Inputs (v17.1+)

```typescript
// Disponibile da v17.1
readonly userId = input.required<string>();
readonly label = input('valore default');
```

### Signal-based Outputs (v17.3+)

```typescript
// Disponibile da v17.3
readonly selected = output<User>();
```

### `takeUntilDestroyed` (v16.1+, stabile v17)

Sostituisce il pattern `takeUntil(destroy$)`:

```typescript
export class UserListComponent {
  private destroyRef = inject(DestroyRef);

  ngOnInit(): void {
    this.service.getAll()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(users => this.items = users);
  }
}
```

---

## Pattern Completo v17

```typescript
@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [MatTableModule, TranslateModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (isLoading) {
      <mat-spinner />
    } @else {
      @for (user of users; track user.id) {
        <app-user-card [user]="user" (selected)="onSelect($event)" />
      }
    }
  `
})
export class UserListComponent implements OnInit {
  private destroyRef = inject(DestroyRef);
  private service = inject(UserService);

  users: User[] = [];
  isLoading = false;

  ngOnInit(): void {
    this.isLoading = true;
    this.service.getAll()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe({
        next: users => { this.users = users; this.isLoading = false; },
        error: () => { this.isLoading = false; }
      });
  }

  onSelect(user: User): void { /* ... */ }
}
```

---

## Anti-pattern da evitare in v17

- ❌ `NgModule` (eccetto routing): usa standalone
- ❌ `subscribe()` senza cleanup: usa `takeUntilDestroyed` o `async pipe`
- ❌ `*ngFor` senza `trackBy`: usa `@for` con `track` o aggiungi `trackBy`
- ❌ Logica nel costruttore: usa `inject()` + `ngOnInit`

---

## Differenze chiave rispetto a Angular 18+

| Aspetto | v17 | v18+ |
|---------|-----|------|
| `@if`/`@for` | developer preview | stabile e raccomandato |
| `input()` / `output()` | disponibili da 17.1/17.3 | stabile |
| `viewChild()` signal | non disponibile | stabile |
| `resource()` | non disponibile | sperimentale (v19), stabile (v20) |
| Zoneless | non disponibile | sperimentale (v18), stabile (v20) |
