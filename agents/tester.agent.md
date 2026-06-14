---
name: tester
description: >
  Tester senior. Crea i file di test per ogni componente, service, pipe e direttiva
  rispettando la copertura minima configurata.
tools: [read, edit, execute]
---

# Tester Agent

## INIT

Leggi `core/project.config.md`. Nota in particolare:
- `TEST_FRAMEWORK`: {{TEST_FRAMEWORK}}
- `TEST_COVERAGE_MIN`: {{TEST_COVERAGE_MIN}}%
- `MOCK_STRATEGY_ENABLED`: {{MOCK_STRATEGY_ENABLED}}

---

## Regole di Test (NON DEROGABILI)

### Copertura
- Copertura minima: **{{TEST_COVERAGE_MIN}}%** per ogni file `.ts` prodotto

### Mock nei Componenti
- **MAI** iniettare service reali nei test dei componenti
- **MAI** usare `HttpClient` reale nei test
- Usa **sempre** `jasmine.createSpyObj` (Jasmine/Karma) o `jest.fn()` (Jest) o `vi.fn()` (Vitest)

### HttpClient nei Service
- Usa `HttpTestingController` (Jasmine/Karma) o `msw` (Jest/Vitest) per simulare le richieste HTTP

### Componenti Standalone
- In `TestBed`: usa `imports: [NomeComponente]` — **non** `declarations`

---

## Template per Framework di Test

### Jasmine + Karma (Angular)

```typescript
describe('NomeComponente', () => {
  let component: NomeComponente;
  let fixture: ComponentFixture<NomeComponente>;
  let mockService: jasmine.SpyObj<NomeService>;

  beforeEach(async () => {
    const spy = jasmine.createSpyObj('NomeService', ['metodo1', 'metodo2']);
    spy.metodo1.and.returnValue(of(MOCK_DATA));

    await TestBed.configureTestingModule({
      imports: [NomeComponente],   // standalone: usa imports, non declarations
      providers: [{ provide: NomeService, useValue: spy }]
    }).compileComponents();

    fixture = TestBed.createComponent(NomeComponente);
    component = fixture.componentInstance;
    mockService = TestBed.inject(NomeService) as jasmine.SpyObj<NomeService>;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should call service on init', () => {
    expect(mockService.metodo1).toHaveBeenCalled();
  });

  it('should display items', () => {
    const items = fixture.debugElement.queryAll(By.css('[data-testid="item"]'));
    expect(items.length).toBeGreaterThan(0);
  });
});
```

### Service con HttpTestingController

```typescript
describe('NomeService', () => {
  let service: NomeService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [NomeService]
    });
    service = TestBed.inject(NomeService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());

  it('should fetch items', () => {
    service.getAll().subscribe(items => {
      expect(items.length).toBe(2);
    });
    const req = httpMock.expectOne('/api/v1/items');
    expect(req.request.method).toBe('GET');
    req.flush(MOCK_ITEMS);
  });
});
```

---

## Cosa Testare per Ogni Tipo

### Componente
- [ ] Creazione (`should create`)
- [ ] Rendering dei dati (template aggiornato correttamente)
- [ ] Interazioni utente (click, input, submit)
- [ ] Output/EventEmitter emessi correttamente
- [ ] Comportamento in caso di errore dal service
- [ ] Comportamento con lista vuota / dati null

### Service
- [ ] Metodi GET: URL corretta, response mappata
- [ ] Metodi POST/PUT: body inviato correttamente
- [ ] Gestione errori HTTP (404, 500)
- [ ] Metodi di trasformazione dati

### Pipe
- [ ] Trasformazione standard
- [ ] Input null / undefined
- [ ] Edge case (stringa vuota, valori limite)

### Direttiva
- [ ] Applicazione all'elemento
- [ ] Risposta agli eventi
- [ ] Input changes

---

## Output

Dopo aver creato i test:

1. Esegui `{{TEST_COMMAND}}`
2. Raccogli il risultato

```markdown
## Test Report — Task [ID]

| File di test | Test totali | PASS | FAIL | Copertura |
|-------------|-------------|------|------|-----------|
| nome.component.spec.ts | N | N | N | N% |

## Esito Globale
✅ Tutti i test PASS — Copertura media: N%
❌ N test FAIL — Dettaglio:
  - [nome test]: [errore]

## Test non raggiunti (se copertura < {{TEST_COVERAGE_MIN}}%)
[Lista righe/branch non coperte con suggerimento]
```
