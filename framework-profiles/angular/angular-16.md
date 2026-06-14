# Framework Profile — Angular 16

> Profilo per Angular 16. Usa NgModule, `*ngIf`/`*ngFor` e decoratori `@Input`/`@Output`.
> Se il progetto è su Angular 18+, usa `framework-profiles/angular/angular-18-plus.md`.

---

## Identità del Profilo

```yaml
FRAMEWORK:         Angular
VERSION:           16
STATUS:            legacy / ngmodule-based
```

---

## Pattern Obbligatori

### Struttura Componente

```typescript
@Component({
  selector: 'app-user-list',
  templateUrl: './user-list.component.html',
  styleUrls: ['./user-list.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserListComponent implements OnInit, OnDestroy {
  @Input() title: string = '';
  @Output() selected = new EventEmitter<User>();

  items: User[] = [];
  private destroy$ = new Subject<void>();

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.userService.getAll()
      .pipe(takeUntil(this.destroy$))
      .subscribe(users => this.items = users);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### NgModule obbligatorio

Ogni feature deve avere il proprio `NgModule`:

```typescript
@NgModule({
  declarations: [UserListComponent, UserCardComponent],
  imports: [CommonModule, MaterialModule, RouterModule],
  exports: [UserListComponent]
})
export class UsersModule {}
```

### Template — Control Flow

Usa le direttive strutturali classiche:

```html
<!-- ✅ v16 -->
<ng-container *ngIf="isLoading; else content">
  <app-spinner></app-spinner>
</ng-container>

<ng-template #content>
  <app-user-card
    *ngFor="let user of items; trackBy: trackById"
    [user]="user"
    (selected)="onSelect($event)">
  </app-user-card>
</ng-template>
```

### trackBy obbligatorio

```typescript
trackById(index: number, item: { id: string }): string {
  return item.id;
}
```

### Gestione Subscription

Usa sempre `takeUntil` con `Subject` per evitare memory leak:

```typescript
private destroy$ = new Subject<void>();

ngOnDestroy(): void {
  this.destroy$.next();
  this.destroy$.complete();
}
```

---

## Anti-pattern da evitare in v16

- ❌ `subscribe()` senza cleanup (memory leak)
- ❌ `*ngFor` senza `trackBy`
- ❌ Logic nel costruttore: usa `ngOnInit`
- ❌ Componenti standalone (non supportati in v16 per default)
- ❌ `@if`, `@for` (disponibili solo da v17+)
- ❌ `input()` / `output()` signal-based (solo v17.1+)

---

## Differenze chiave rispetto a Angular 18+

| Aspetto | v16 | v18+ |
|---------|-----|------|
| Struttura | NgModule obbligatorio | Standalone default |
| Control Flow | `*ngIf`, `*ngFor` | `@if`, `@for` |
| Input/Output | `@Input()`, `@Output()` decoratori | `input()`, `output()` signals |
| Cleanup subscription | `takeUntil` / `async pipe` | `toSignal()` / `takeUntilDestroyed` |
| Signals | Non disponibili | API stabile |
