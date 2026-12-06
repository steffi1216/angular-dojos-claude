# Angular Dojo: Functional Route Resolvers
**Datum:** 2026-12-06
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du Daten vor der Aktivierung einer Route mit funktionalen Resolvern vorladest – ohne Klassen-Boilerplate – und die aufgelösten Daten direkt als Signal-Input in der Komponente empfängst.

## Hintergrund & Theorie
Ein **Route Resolver** löst Daten auf, bevor Angular die Ziel-Komponente aktiviert. Die Seite wird erst gerendert, wenn alle Resolver abgeschlossen haben – das verhindert kurze Ladezustände mit leerem UI. Seit Angular 15/16 können Resolver als einfache Funktionen statt als Klassen mit `Resolve<T>`-Interface implementiert werden. Der Typ `ResolveFn<T>` nimmt `ActivatedRouteSnapshot` und `RouterStateSnapshot` entgegen und gibt einen synchronen Wert, ein `Promise` oder ein `Observable` zurück. Über `inject()` hat der Resolver vollen Zugriff auf den DI-Kontext. Kombiniert mit **Router Input Bindings** (`withComponentInputBinding()`) gelangt das Ergebnis direkt als `input()` in die Komponente – kein Zugriff auf `ActivatedRoute.snapshot.data` nötig. Der Schlüssel im `resolve`-Objekt der Route muss mit dem Namen des Inputs übereinstimmen.

## Aufgabe
Baue eine Produkt-Detailseite, die Produktdaten per Resolver vorlädt. Nutze einen funktionalen Resolver und empfange das Ergebnis direkt als `input.required<Product>()` in der Komponente.

### Schritte
1. Erstelle ein `Product`-Interface und einen `ProductService` mit `getById(id: number): Observable<Product>` (simuliert mit `of({...}).pipe(delay(500))`).
2. Schreibe den funktionalen Resolver `productResolver` als `ResolveFn<Product>`: lese `id` aus `route.params`, rufe den Service auf.
3. Konfiguriere die Route mit `resolve: { product: productResolver }` und aktiviere `withComponentInputBinding()` in `provideRouter`.
4. Erstelle eine Standalone `ProductDetailComponent`, die `product = input.required<Product>()` deklariert und die Produktdaten anzeigt.
5. Baue eine `ProductListComponent`, die mit `RouterLink` auf `/product/:id` navigiert, um den Resolver zu triggern.
6. Bonus: Ergänze `catchError` im Resolver und leite bei unbekannter ID auf `/not-found` um.

## Hints
<details>
<summary>Hint 1 – ResolveFn Signatur</summary>

```typescript
import { ResolveFn } from '@angular/router';
import { inject } from '@angular/core';

export const productResolver: ResolveFn<Product> = (route, _state) => {
  const id = Number(route.params['id']);
  return inject(ProductService).getById(id);
};
```
</details>

<details>
<summary>Hint 2 – Route-Konfiguration und withComponentInputBinding</summary>

```typescript
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding()),
  ],
};

// routes: Schlüssel 'product' muss dem input()-Namen entsprechen
{
  path: 'product/:id',
  component: ProductDetailComponent,
  resolve: { product: productResolver },
}
```
</details>

<details>
<summary>Hint 3 – Fehlerbehandlung im Resolver mit RedirectCommand</summary>

```typescript
import { inject } from '@angular/core';
import { ResolveFn, Router, RedirectCommand } from '@angular/router';
import { catchError, EMPTY } from 'rxjs';

export const productResolver: ResolveFn<Product> = (route) => {
  const router = inject(Router);
  return inject(ProductService).getById(Number(route.params['id'])).pipe(
    catchError(() => {
      router.navigate(['/not-found']);
      return EMPTY;
    })
  );
};
```
</details>

## Beispiellösung
```typescript
// product.service.ts
import { Injectable } from '@angular/core';
import { Observable, of, delay, throwError } from 'rxjs';

export interface Product {
  id: number;
  name: string;
  price: number;
  description: string;
}

@Injectable({ providedIn: 'root' })
export class ProductService {
  private readonly products: Product[] = [
    { id: 1, name: 'Angular Buch', price: 49.99, description: 'Kompendium für fortgeschrittene Entwickler' },
    { id: 2, name: 'RxJS Kurs', price: 79.99, description: 'Reaktive Programmierung meistern' },
    { id: 3, name: 'NgRx Workshop', price: 129.99, description: 'State Management in großen Apps' },
  ];

  getById(id: number): Observable<Product> {
    const product = this.products.find(p => p.id === id);
    if (!product) return throwError(() => new Error(`Produkt ${id} nicht gefunden`));
    return of(product).pipe(delay(500));
  }

  getAll(): Observable<Product[]> {
    return of(this.products).pipe(delay(200));
  }
}

// product.resolver.ts
import { inject } from '@angular/core';
import { ResolveFn, Router } from '@angular/router';
import { catchError, EMPTY } from 'rxjs';
import { Product, ProductService } from './product.service';

export const productResolver: ResolveFn<Product> = (route) => {
  const router = inject(Router);
  return inject(ProductService).getById(Number(route.params['id'])).pipe(
    catchError(() => {
      router.navigate(['/']);
      return EMPTY;
    })
  );
};

// product-detail.component.ts
import { Component, input } from '@angular/core';
import { CurrencyPipe } from '@angular/common';
import { RouterLink } from '@angular/router';
import { Product } from './product.service';

@Component({
  selector: 'app-product-detail',
  standalone: true,
  imports: [CurrencyPipe, RouterLink],
  template: `
    <article>
      <h1>{{ product().name }}</h1>
      <p>{{ product().description }}</p>
      <strong>{{ product().price | currency:'EUR' }}</strong>
      <br /><br />
      <a routerLink="/">← Zurück zur Liste</a>
    </article>
  `,
})
export class ProductDetailComponent {
  product = input.required<Product>();
}

// product-list.component.ts
import { Component, OnInit, signal } from '@angular/core';
import { RouterLink } from '@angular/router';
import { Product, ProductService } from './product.service';
import { CurrencyPipe } from '@angular/common';

@Component({
  selector: 'app-product-list',
  standalone: true,
  imports: [RouterLink, CurrencyPipe],
  template: `
    <h1>Produkte</h1>
    <ul>
      @for (p of products(); track p.id) {
        <li>
          <a [routerLink]="['/product', p.id]">{{ p.name }}</a>
          – {{ p.price | currency:'EUR' }}
        </li>
      }
    </ul>
  `,
})
export class ProductListComponent implements OnInit {
  products = signal<Product[]>([]);

  constructor(private svc: ProductService) {}

  ngOnInit() {
    this.svc.getAll().subscribe(list => this.products.set(list));
  }
}

// app.routes.ts
import { Routes } from '@angular/router';
import { productResolver } from './product.resolver';
import { ProductDetailComponent } from './product-detail.component';
import { ProductListComponent } from './product-list.component';

export const routes: Routes = [
  { path: '', component: ProductListComponent },
  {
    path: 'product/:id',
    component: ProductDetailComponent,
    resolve: { product: productResolver },
  },
];

// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding()),
  ],
};
```

## Weiterführendes
- **`RedirectCommand`** (Angular 17.1+): Ein Resolver kann statt `EMPTY` eine `new RedirectCommand(urlTree)` zurückgeben, was sauberer als ein imperatives `router.navigate()` ist.
- Für komplexere Szenarien (mehrere abhängige Datenquellen) können mehrere Resolver pro Route definiert werden – sie laufen parallel.
- Teste Resolver isoliert mit `TestBed.runInInjectionContext(() => productResolver(mockRoute, mockState))` ohne eine vollständige Router-Konfiguration aufzubauen.
