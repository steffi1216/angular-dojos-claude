# Angular Dojo: `toSignal()` im Detail – Migration von `async` Pipe zu Signals
**Datum:** 2026-12-09
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du verstehst alle Optionen von `toSignal()` und kannst `async`-Pipe-Muster systematisch zu signalbasierten Lösungen migrieren – inklusive Loading-, Error- und Edge-Case-Handling.

## Hintergrund & Theorie

`toSignal()` aus `@angular/core/rxjs-interop` ist die Brücke zwischen RxJS-Observables und Angulars neuem Signalsystem. Im Vergleich zur `async`-Pipe bietet `toSignal()` folgende Vorteile:
- Synchroner Zugriff im Template (kein `| async`, kein `$ `-Namenskonvention-Chaos)
- Einmaliges Subscriben, kein Re-Subscribe bei `*ngIf`-Strukturänderungen
- Nutzbar in `computed()` und `effect()`

Die wichtigsten Optionen:

| Option | Beschreibung |
|--------|-------------|
| `initialValue` | Startwert bevor das Observable emittet |
| `requireSync` | Observable muss synchron emittieren (z. B. `BehaviorSubject`), kein `undefined` |
| `manualCleanup` | Kein automatisches Unsubscribe beim Destroy des Injection-Kontexts |
| `rejectErrors` | Fehler im Observable propagieren als Signal-Fehler (default: `false`) |

Ohne `initialValue` oder `requireSync` ist der Rückgabetyp `Signal<T | undefined>`, was explizites Null-Handling erzwingt.

## Aufgabe

Migriere eine bestehende Komponente, die `async`-Pipe-Muster intensiv nutzt, vollständig zu `toSignal()`. Implementiere dabei loading- und error-states ohne `async`-Pipe.

### Schritte

1. **Ausgangslage verstehen**: Erstelle eine Komponente `ProductListComponent` mit einem `ProductService`, der Produkte via HTTP lädt. Nutze zunächst die klassische `async`-Pipe mit BehaviorSubject für Loading/Error-State.

2. **Migration mit `initialValue`**: Migriere `products$` zu `toSignal()` mit `initialValue: []`. Ersetze `*ngIf="products$ | async as products"` durch direkten Signalzugriff `products()`.

3. **Loading-State mit `toSignal`**: Erstelle ein `loading`-Signal via `toSignal()` aus einem eigenen Observable, das `true`/`false` emittiert (nutze `startWith(true)` und `map(() => false)`). Verwende `requireSync: true`, da `startWith` synchron emittiert.

4. **Error-Handling**: Baue ein separates `error`-Signal mit einem `Subject<string | null>` und `toSignal(this.errorSubject$, { requireSync: true })`. Im `catchError`-Operator soll der Fehler in das Subject geschrieben werden.

5. **Kombinierten State mit `computed()`**: Erstelle ein `vm`-Signal (ViewModel) mit `computed()`, das `{ products, loading, error }` zusammenführt – analog zum `combineLatest`-Pattern, aber rein mit Signals.

6. **Template aktualisieren**: Aktualisiere das Template, sodass es ausschließlich auf Signals zugreift (`@if`, `@for` aus Angular 17+).

## Hints

<details>
<summary>Hint 1: `requireSync` und BehaviorSubject</summary>

`BehaviorSubject` und `startWith()` emittieren synchron beim Subscribe. Nutze `requireSync: true`, um den Typ `T` statt `T | undefined` zu erhalten:

```typescript
// Mit BehaviorSubject:
private loadingSubject = new BehaviorSubject<boolean>(false);
loading = toSignal(this.loadingSubject, { requireSync: true });
// Typ: Signal<boolean> (nicht Signal<boolean | undefined>)
```

</details>

<details>
<summary>Hint 2: Fehler abfangen und in Signal überführen</summary>

```typescript
private errorSubject = new BehaviorSubject<string | null>(null);
error = toSignal(this.errorSubject, { requireSync: true });

products = toSignal(
  this.productService.getProducts().pipe(
    tap(() => this.errorSubject.next(null)),
    catchError((err) => {
      this.errorSubject.next(err.message);
      return of([]);
    })
  ),
  { initialValue: [] }
);
```

</details>

<details>
<summary>Hint 3: ViewModel-Signal mit `computed()`</summary>

```typescript
vm = computed(() => ({
  products: this.products(),
  loading: this.loading(),
  error: this.error(),
  isEmpty: this.products().length === 0 && !this.loading(),
}));
```

Im Template dann: `@let v = vm(); {{ v.products.length }}` oder direkt `vm().products`.

</details>

## Beispiellösung

```typescript
// product.service.ts
@Injectable({ providedIn: 'root' })
export class ProductService {
  private http = inject(HttpClient);

  getProducts(): Observable<Product[]> {
    return this.http.get<Product[]>('/api/products').pipe(delay(500));
  }
}

// product-list.component.ts
@Component({
  selector: 'app-product-list',
  standalone: true,
  imports: [NgIf, NgFor],
  template: `
    @let v = vm();
    @if (v.loading) {
      <p>Laden...</p>
    } @else if (v.error) {
      <p class="error">Fehler: {{ v.error }}</p>
    } @else if (v.isEmpty) {
      <p>Keine Produkte gefunden.</p>
    } @else {
      <ul>
        @for (product of v.products; track product.id) {
          <li>{{ product.name }} – {{ product.price | currency }}</li>
        }
      </ul>
    }
    <button (click)="reload()">Neu laden</button>
  `,
})
export class ProductListComponent {
  private productService = inject(ProductService);

  private reloadTrigger = new BehaviorSubject<void>(undefined);
  private errorSubject = new BehaviorSubject<string | null>(null);

  private products$ = this.reloadTrigger.pipe(
    switchMap(() =>
      this.productService.getProducts().pipe(
        tap(() => this.errorSubject.next(null)),
        catchError((err) => {
          this.errorSubject.next(err.message ?? 'Unbekannter Fehler');
          return of([] as Product[]);
        })
      )
    )
  );

  private loading$ = this.reloadTrigger.pipe(
    switchMap(() =>
      this.productService.getProducts().pipe(
        map(() => false),
        startWith(true),
        catchError(() => of(false))
      )
    ),
    startWith(false)
  );

  products = toSignal(this.products$, { initialValue: [] as Product[] });
  loading = toSignal(this.loading$, { requireSync: true });
  error = toSignal(this.errorSubject, { requireSync: true });

  vm = computed(() => ({
    products: this.products(),
    loading: this.loading(),
    error: this.error(),
    isEmpty: this.products().length === 0 && !this.loading() && !this.error(),
  }));

  reload(): void {
    this.reloadTrigger.next();
  }
}
```

**Hinweis:** In einem realen Szenario würde man `loading$` und `products$` als ein kombiniertes Observable implementieren (z. B. mit `startWith`), um doppelte HTTP-Anfragen zu vermeiden. Hier zur Verdeutlichung getrennt.

## Weiterführendes

- **`manualCleanup: true`** verwenden, wenn `toSignal()` außerhalb eines Injection-Kontexts genutzt wird (z. B. in einer Klasse ohne `OnDestroy`-Hook). Dann manuell mit `DestroyRef.onDestroy()` aufräumen.
- Offizielle Doku: [RxJS Interop – Angular](https://angular.dev/guide/signals/rxjs-interop)
- Für komplexe asynchrone Zustände (Loading, Error, Success, Idle) lohnt sich ein generisches `RemoteData<T>`-Pattern analog zu Elm/Haskell `RemoteData`.
