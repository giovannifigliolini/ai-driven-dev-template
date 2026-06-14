# UI Kit Profile — Angular Material

> Profilo per `@angular/material` con pattern standalone (v17+).
> Da Angular 17 i singoli componenti si importano direttamente, non più i `MatXModule`.

---

## Identità della Libreria

```yaml
LIBRARY_NAME:          "@angular/material"
LIBRARY_DISPLAY_NAME:  "Angular Material"
LIBRARY_VERSION:       "18+"
DOCS_PATH:             "none"
STORYBOOK_URL:         "none"
```

---

## Regole d'Uso (RIGIDE)

### ✅ Obbligatorio
- Importa ogni componente Material direttamente dall'entry point specifico
- Pattern standalone: aggiungi ogni componente all'array `imports` del componente
- Usa sempre `MatFormFieldModule` + `MatInputModule` insieme per i campi form
- Per i dialog: usa `inject(MatDialog)` — non il costruttore

### ❌ Vietato
- Nessun CSS / SCSS / stile inline custom non legato a Angular Material tokens
- Non usare `MatButtonModule`, `MatInputModule` (i vecchi NgModule) — usa i componenti standalone
- Non sostituire componenti Material con HTML nativo (es. `<button>` invece di `MatButton`)

### ⚠️ Componenti Mancanti
Se un elemento UI richiesto non esiste in Angular Material:
1. Inserisci un placeholder nel template:
   ```html
   <!-- TODO: componente [NomeComponente] non disponibile in Angular Material -->
   ```
2. Notifica l'utente nella chat specificando cosa manca

---

## Catalogo Componenti — Import Pattern Standalone

```typescript
// Form
import { MatFormFieldModule }   from '@angular/material/form-field';
import { MatInputModule }       from '@angular/material/input';
import { MatSelectModule }      from '@angular/material/select';
import { MatCheckboxModule }    from '@angular/material/checkbox';
import { MatRadioModule }       from '@angular/material/radio';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';
import { MatDatepickerModule }  from '@angular/material/datepicker';
import { MatAutocompleteModule }from '@angular/material/autocomplete';

// Buttons & Actions
import { MatButtonModule }      from '@angular/material/button';
import { MatIconButtonModule }  from '@angular/material/button'; // usa <button mat-icon-button>
import { MatFabModule }         from '@angular/material/button'; // usa <button mat-fab>
import { MatIconModule }        from '@angular/material/icon';
import { MatMenuModule }        from '@angular/material/menu';

// Layout & Navigation
import { MatToolbarModule }     from '@angular/material/toolbar';
import { MatSidenavModule }     from '@angular/material/sidenav';
import { MatTabsModule }        from '@angular/material/tabs';
import { MatStepperModule }     from '@angular/material/stepper';
import { MatExpansionModule }   from '@angular/material/expansion';

// Data Display
import { MatTableModule }       from '@angular/material/table';
import { MatPaginatorModule }   from '@angular/material/paginator';
import { MatSortModule }        from '@angular/material/sort';
import { MatListModule }        from '@angular/material/list';
import { MatGridListModule }    from '@angular/material/grid-list';
import { MatCardModule }        from '@angular/material/card';
import { MatChipsModule }       from '@angular/material/chips';
import { MatBadgeModule }       from '@angular/material/badge';
import { MatDividerModule }     from '@angular/material/divider';

// Feedback & Overlays
import { MatDialogModule }      from '@angular/material/dialog';
import { MatSnackBarModule }    from '@angular/material/snack-bar';
import { MatTooltipModule }     from '@angular/material/tooltip';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { MatBottomSheetModule } from '@angular/material/bottom-sheet';
```

---

## Import nei Componenti Standalone

**@ngx-translate v18**: importa `TranslatePipe` direttamente (non più `TranslateModule`).

```typescript
import { TranslatePipe } from '@ngx-translate/core';

@Component({
  standalone: true,
  imports: [MatButtonModule, TranslatePipe],
  template: `<button mat-button>{{ 'KEY' | translate }}</button>`
})
```

---

## Pattern di Uso Comuni

### Bottone

```html
<button mat-raised-button color="primary" (click)="onSave()">
  {{ 'COMMON.SAVE' | translate }}
</button>

<button mat-icon-button [attr.aria-label]="'COMMON.CLOSE' | translate" (click)="onClose()">
  <mat-icon>close</mat-icon>
</button>
```

### Campo Form con Validazione

```html
<mat-form-field appearance="outline">
  <mat-label>{{ 'USER.NAME_LABEL' | translate }}</mat-label>
  <input matInput [formControl]="nameControl" />
  @if (nameControl.hasError('required')) {
    <mat-error>{{ 'ERRORS.REQUIRED' | translate }}</mat-error>
  }
</mat-form-field>
```

### Tabella con Sorting e Paginazione

> Per le specifiche comportamentali complete (selezione, espansione, filtri, drag & drop, gestione colonne)
> leggi `component-specs/smart-table.md` prima di iniziare l'implementazione.

```html
<mat-table [dataSource]="dataSource" matSort>
  <ng-container matColumnDef="name">
    <mat-header-cell *matHeaderCellDef mat-sort-header>
      {{ 'USER.NAME_LABEL' | translate }}
    </mat-header-cell>
    <mat-cell *matCellDef="let row">{{ row.name }}</mat-cell>
  </ng-container>

  <mat-header-row *matHeaderRowDef="displayedColumns"></mat-header-row>
  <mat-row *matRowDef="let row; columns: displayedColumns;"></mat-row>

  <tr class="mat-row" *matNoDataRow>
    <td class="mat-cell" [attr.colspan]="displayedColumns.length">
      {{ 'COMMON.EMPTY_LIST' | translate }}
    </td>
  </tr>
</mat-table>

<mat-paginator [pageSizeOptions]="[10, 25, 50]" showFirstLastButtons />
```

### Dialog Modale

```typescript
// Apertura dialog (nel componente chiamante)
private readonly dialog = inject(MatDialog);

openDialog(): void {
  const ref = this.dialog.open(MyDialogComponent, {
    width: '600px',
    data: { userId: this.selectedId() }
  });

  ref.afterClosed().subscribe(result => {
    if (result) this.reload();
  });
}
```

```typescript
// Componente dialog
@Component({
  standalone: true,
  imports: [MatDialogModule, MatButtonModule, ReactiveFormsModule],
  template: `
    <h2 mat-dialog-title>{{ 'DIALOG.TITLE' | translate }}</h2>
    <mat-dialog-content>...</mat-dialog-content>
    <mat-dialog-actions align="end">
      <button mat-button mat-dialog-close>{{ 'COMMON.CANCEL' | translate }}</button>
      <button mat-raised-button color="primary" [mat-dialog-close]="result">
        {{ 'COMMON.CONFIRM' | translate }}
      </button>
    </mat-dialog-actions>
  `
})
export class MyDialogComponent {
  readonly data = inject<MyDialogData>(MAT_DIALOG_DATA);
}
```

### Snackbar / Notifiche

```typescript
private readonly snackBar = inject(MatSnackBar);

showSuccess(messageKey: string): void {
  this.snackBar.open(
    this.translate.instant(messageKey),
    this.translate.instant('COMMON.CLOSE'),
    { duration: 3000, panelClass: 'snack-success' }
  );
}
```

---

## Accessibilità — Note Specifiche Material

```yaml
supported_aria_bindings:
  - "[attr.aria-label]"         # su mat-icon-button, mat-fab
  - "[attr.aria-labelledby]"    # per associare label esterne
  - "matTooltip"                # alternativa a title per elementi Material
  - "cdkFocusTrap"              # usato internamente dai dialog — non sovrascrivere

unsupported_aria_bindings:
  - "[aria-label]"              # property binding — usa [attr.aria-label]
  - "aria-label='testo'"        # valore statico — usa [attr.aria-label] con pipe translate
```

**Regole specifiche:**
- I `mat-icon` decorativi vanno sempre wrappati con `aria-hidden="true"` se non hanno testo alternativo
- I `mat-icon-button` richiedono sempre `[attr.aria-label]` con chiave i18n
- `MatDialog` gestisce il focus trap automaticamente — non aggiungere `cdkFocusTrap` manualmente

---

## Integrazione con Reactive Forms

```yaml
USES_VALUE_ACCESSOR: "true"
FORM_INTEGRATION_NOTES: >
  Tutti i componenti Material (MatInput, MatSelect, MatCheckbox, ecc.)
  implementano ControlValueAccessor — usa [formControl] o formControlName direttamente.
  Non serve wrapper.
```

---

## Design Tokens e Theming

Angular Material usa CSS custom properties (v17+):

```scss
// Nel tema del progetto (styles.scss o theme.scss)
// Personalizza via CSS vars — non modificare classi .mat-* direttamente

:root {
  // Override colori se necessario
  // --mat-toolbar-container-background-color: ...
  // --mdc-filled-text-field-container-color: ...
}
```

> Non usare `.mat-button`, `.mat-input-element` ecc. nei CSS del progetto:
> usa sempre le CSS custom properties o `::ng-deep` con estrema parsimonia.
