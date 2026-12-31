# Angular Dojo: Router Navigation State (`state`, `history.state`, `Navigation.extras`)
**Datum:** 2026-12-31
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du flüchtige Daten (z. B. ein bereits geladenes Objekt oder eine Rücksprung-Info) typsicher per Router-`state` zwischen Routen übergibst – ohne sie in die URL zu schreiben – und welche Fallstricke (Reload, Deep-Link, SSR) du beachten musst.

## Hintergrund & Theorie
`router.navigate(['/detail', id], { state: { item } })` legt Daten im `history.state` des Browsers ab. Sie sind **nicht** Teil der URL, überleben einen Reload und Back/Forward im selben Tab (structured clone), gehen aber bei einem Deep-Link, einem neuen Tab oder SSR verloren.

Lesen kannst du den State auf zwei Wegen:
- `router.getCurrentNavigation()?.extras.state` – nur **während** der Navigation (Constructor, Guard, Resolver). Danach `null`.
- `history.state` bzw. `Location.getState()` – dauerhaft, enthält zusätzlich `navigationId`.

Typische Anwendungsfälle: Master-Detail ohne zweiten Request (als Optimierung, nie als einzige Quelle), `returnTo`-Informationen, Flash-Messages nach Redirect. Wichtig: State muss serialisierbar sein (keine Funktionen, Klasseninstanzen verlieren ihren Prototyp) und sollte klein bleiben. Darum gilt: **State ist ein Cache-Hint, kein Vertrag** – immer einen Fallback (Fetch via ID) vorsehen. Seit Angular 16+ funktioniert zudem `withComponentInputBinding` nicht für `state`; du brauchst einen Resolver oder liest ihn selbst.

## Aufgabe
Baue eine Master-Detail-Navigation, bei der die Detailseite ein per `state` übergebenes `Product` sofort anzeigt, bei Reload/Deep-Link aber automatisch per HTTP nachlädt.

### Schritte
1. Erstelle ein `Product`-Interface und einen `ProductService` mit `getById(id): Observable<Product>` (mit `delay` simuliert).
2. In der Listenkomponente: Navigiere mit `router.navigate(['/products', p.id], { state: { product: p } })`.
3. Schreibe einen Resolver `productResolver`, der `router.getCurrentNavigation()?.extras.state?.['product']` nutzt und nur bei Fehlen (oder ID-Mismatch) `getById` aufruft.
4. Zeige in der Detailkomponente das Produkt über `input()` (via `withComponentInputBinding` und `resolve: { product }`).
5. Ergänze einen Type Guard `isProduct(x): x is Product`, damit manipulierter `history.state` nicht blind vertraut wird.
6. Teste: Klick aus der Liste (kein Request), danach F5 (Request erfolgt).

## Hints
<details>
<summary>Hint 1</summary>

`getCurrentNavigation()` liefert nur innerhalb von Guards/Resolvern/Konstruktoren der Zielkomponente Werte – nicht in `ngOnInit` nach abgeschlossener Navigation. Ein Resolver ist der sauberste Ort.
</details>
<details>
<summary>Hint 2</summary>

Vergleiche `state.product.id` mit dem Route-Param `route.paramMap.get('id')`. Bei Back/Forward kann ein veralteter State zu einer anderen ID gehören.
</details>
<details>
<summary>Hint 3</summary>

Resolver sind Funktionen im Injection Context – nutze `inject(Router)` und `inject(ProductService)` direkt.
</details>

## Beispiellösung
```typescript
// product.model.ts
export interface Product { id: string; name: string; price: number; }

export const isProduct = (x: unknown): x is Product =>
  typeof x === 'object' && x !== null &&
  typeof (x as Product).id === 'string' &&
  typeof (x as Product).name === 'string' &&
  typeof (x as Product).price === 'number';

// product.service.ts
@Injectable({ providedIn: 'root' })
export class ProductService {
  getById(id: string): Observable<Product> {
    return of({ id, name: `Produkt ${id}`, price: 9.99 }).pipe(delay(500));
  }
}

// product.resolver.ts
export const productResolver: ResolveFn<Product> = (route) => {
  const router = inject(Router);
  const service = inject(ProductService);
  const id = route.paramMap.get('id')!;
  const state = router.getCurrentNavigation()?.extras.state?.['product'];

  return isProduct(state) && state.id === id
    ? of(state)               // kein HTTP-Request
    : service.getById(id);    // Reload / Deep-Link
};

// app.routes.ts
export const routes: Routes = [
  { path: 'products', component: ProductListComponent },
  {
    path: 'products/:id',
    component: ProductDetailComponent,
    resolve: { product: productResolver },
  },
];
// app.config.ts: provideRouter(routes, withComponentInputBinding())

// product-list.component.ts
@Component({
  standalone: true,
  selector: 'app-product-list',
  template: `
    @for (p of products; track p.id) {
      <button (click)="open(p)">{{ p.name }}</button>
    }
  `,
})
export class ProductListComponent {
  private router = inject(Router);
  products: Product[] = [
    { id: '1', name: 'Kaffee', price: 7.5 },
    { id: '2', name: 'Tee', price: 4.2 },
  ];
  open(product: Product) {
    this.router.navigate(['/products', product.id], { state: { product } });
  }
}

// product-detail.component.ts
@Component({
  standalone: true,
  selector: 'app-product-detail',
  template: `<h2>{{ product().name }}</h2><p>{{ product().price | currency:'EUR' }}</p>`,
  imports: [CurrencyPipe],
})
export class ProductDetailComponent {
  product = input.required<Product>();
}
```

## Weiterführendes
- Angular Docs: `NavigationExtras.state` und `Router.getCurrentNavigation()`
- MDN: `History.state` und Structured Clone Algorithm (welche Typen sind erlaubt?)
- Experiment: Nutze `Location.getState()` für eine `returnTo`-Logik nach einem Login-Redirect.
