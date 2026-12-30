# Angular Dojo: runGuardsAndResolvers & onSameUrlNavigation
**Datum:** 2026-12-30
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du steuerst, wann Guards und Resolver erneut laufen (`runGuardsAndResolvers`), und lernst, mit `onSameUrlNavigation: 'reload'` eine Route gezielt neu zu laden – z. B. für einen "Refresh"-Button.

## Hintergrund & Theorie
Standardmäßig führt der Router Guards und Resolver nur aus, wenn sich die **Path-Parameter** einer Route ändern (`paramsChange`). Änderungen an Query-Parametern, Fragment oder eine Navigation auf dieselbe URL lösen nichts aus.

`runGuardsAndResolvers` pro Route:
- `'paramsChange'` (Default)
- `'paramsOrQueryParamsChange'` – auch Query-Params
- `'pathParamsChange'` – nur Path-Params (Matrix-Params ignoriert)
- `'pathParamsOrQueryParamsChange'`
- `'always'` – bei jeder Navigation
- Funktion `(from: ActivatedRouteSnapshot, to: ActivatedRouteSnapshot) => boolean` für volle Kontrolle

`onSameUrlNavigation` (Router-Feature `withRouterConfig({ onSameUrlNavigation: 'reload' })`, ab v15 auch pro Navigation via `NavigationBehaviorOptions`) legt fest, ob eine Navigation zur aktuellen URL ignoriert (`'ignore'`, Default) oder verarbeitet wird (`'reload'`). Wichtig: `'reload'` triggert **nur Router-Events**; Guards/Resolver laufen trotzdem nur, wenn `runGuardsAndResolvers` es erlaubt – also meist `'always'`. Die Komponenteninstanz wird dabei wiederverwendet (nur Resolver-Daten ändern sich).

## Aufgabe
Baue eine Produktliste `/products?page=1&sort=name` mit einem Resolver, der Daten lädt. Der Resolver soll bei Änderung von `page`/`sort` **und** beim Klick auf "Aktualisieren" neu laufen, nicht aber bei Fragment-Änderungen.

### Schritte
1. Erstelle einen funktionalen Resolver `productsResolver`, der `page` und `sort` aus `route.queryParamMap` liest und eine (simulierte) Liste liefert.
2. Registriere die Route mit `resolve` und einer `runGuardsAndResolvers`-Funktion, die bei Änderung von `page`/`sort` `true` liefert, Fragment-Änderungen ignoriert.
3. Aktiviere `onSameUrlNavigation: 'reload'` via `withRouterConfig`.
4. Lies die Resolver-Daten in der Komponente per `input()` (mit `withComponentInputBinding`).
5. Implementiere einen "Aktualisieren"-Button, der auf dieselbe URL navigiert und dafür einen Reload-Trigger nutzt.

## Hints
<details>
<summary>Hint 1</summary>

Die Funktion von `runGuardsAndResolvers` bekommt `from` und `to` Snapshots. Vergleiche `from.queryParamMap.get('page')` mit `to...`. Für den Refresh-Button brauchst du einen zusätzlichen Marker, z. B. `state: { refresh: Date.now() }` – `history.state` ist am `Router.getCurrentNavigation()` lesbar, aber nicht im Snapshot. Nutze daher besser einen Query-Param `_r`, den du ignorierst/entfernst, oder `'always'`.
</details>
<details>
<summary>Hint 2</summary>

Mit `router.navigate([], { queryParamsHandling: 'preserve', onSameUrlNavigation: 'reload' })` setzt du das Verhalten pro Navigation, ohne globale Konfiguration.
</details>

## Beispiellösung
```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter, withComponentInputBinding, withRouterConfig } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(
      routes,
      withComponentInputBinding(),
      withRouterConfig({ onSameUrlNavigation: 'reload' }),
    ),
  ],
};

// products.resolver.ts
import { ResolveFn } from '@angular/router';
import { inject } from '@angular/core';
import { delay, of } from 'rxjs';

export interface Product { id: number; name: string }

export const productsResolver: ResolveFn<Product[]> = (route) => {
  const page = Number(route.queryParamMap.get('page') ?? 1);
  const sort = route.queryParamMap.get('sort') ?? 'name';
  console.log('resolver runs', { page, sort });
  const items = Array.from({ length: 5 }, (_, i) => ({
    id: (page - 1) * 5 + i + 1,
    name: `Product ${(page - 1) * 5 + i + 1}`,
  }));
  if (sort === 'desc') items.reverse();
  return of(items).pipe(delay(300));
};

// app.routes.ts
import { Routes } from '@angular/router';
import { productsResolver } from './products.resolver';

export const routes: Routes = [
  {
    path: 'products',
    loadComponent: () => import('./products.component').then(m => m.ProductsComponent),
    resolve: { products: productsResolver },
    runGuardsAndResolvers: (from, to) =>
      from.queryParamMap.get('page') !== to.queryParamMap.get('page') ||
      from.queryParamMap.get('sort') !== to.queryParamMap.get('sort') ||
      // Refresh-Marker: wird nur als Query-Param übergeben
      from.queryParamMap.get('_r') !== to.queryParamMap.get('_r'),
  },
];

// products.component.ts
import { Component, inject, input } from '@angular/core';
import { Router, RouterLink } from '@angular/router';
import { Product } from './products.resolver';

@Component({
  selector: 'app-products',
  imports: [RouterLink],
  template: `
    <button (click)="refresh()">Aktualisieren</button>
    <a [routerLink]="[]" [queryParams]="{ page: 2 }" queryParamsHandling="merge">Seite 2</a>
    <a [routerLink]="[]" fragment="top">Fragment (kein Reload)</a>
    <ul>
      @for (p of products(); track p.id) { <li>{{ p.name }}</li> }
    </ul>
  `,
})
export class ProductsComponent {
  private router = inject(Router);
  products = input.required<Product[]>(); // Resolver-Key "products"

  refresh() {
    this.router.navigate([], {
      queryParams: { _r: Date.now() },
      queryParamsHandling: 'merge',
      onSameUrlNavigation: 'reload',
    });
  }
}
```

## Weiterführendes
- Angular Docs: "Router – Resolve" und `RunGuardsAndResolvers` API-Referenz
- Prüfe via `provideRouter(routes, withDebugTracing())`, welche Navigation-Events beim Refresh feuern
- Alternative ohne Marker-Param: `runGuardsAndResolvers: 'always'` plus `onSameUrlNavigation: 'reload'`
