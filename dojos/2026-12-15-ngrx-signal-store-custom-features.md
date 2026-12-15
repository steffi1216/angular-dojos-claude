# Angular Dojo: NgRx Signal Store – Custom Features mit `signalStoreFeature`
**Datum:** 2026-12-15
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie man wiederverwendbare, typsichere **Custom Features** für den NgRx Signal Store mit `signalStoreFeature()` erstellt und so querschnittliche Logik (z.B. Pagination, Undo/Redo, Loading-State) einmal definiert und in mehreren Stores wiederverwendet.

## Hintergrund & Theorie

Der NgRx Signal Store ist modular aufgebaut: Jede `withState()`, `withComputed()`, `withMethods()`- und `withHooks()`-Funktion ist intern ein **Feature**. Dasselbe Muster kannst du für eigene wiederverwendbare Features nutzen:

```typescript
export function withMyFeature() {
  return signalStoreFeature(
    withState({ ... }),
    withComputed(store => ({ ... })),
    withMethods(store => ({ ... })),
  );
}
```

`signalStoreFeature` nimmt eine beliebige Kombination eingebauter Feature-Factories und bündelt sie zu einem wiederverwendbaren Baustein. TypeScript leitet dabei alle Typen automatisch her – der Store, der das Feature einbindet, hat sofortigen Zugriff auf alle States, Computed Signals und Methoden.

**Besonders nützlich** sind Custom Features für:
- **Loading / Error State** – einheitliches Handling in allen Stores
- **Pagination** – aktuelle Seite, Seitengröße, Gesamtanzahl
- **Undo / Redo** – History-Stack für beliebige State-Slices
- **Persistierung** – automatisches Schreiben in `localStorage`

Seit NgRx 18 kann `signalStoreFeature` auch **Typconstraints** per `type<{ ... }>()` Generics bekommen, um sicherzustellen, dass ein Feature nur in Stores eingebunden wird, die bestimmte State-Properties bereits besitzen.

## Aufgabe

Erstelle ein wiederverwendbares `withLoadingState()`-Feature und ein `withPagination()`-Feature und binde beide in einen `ProductStore` ein.

### Schritte

1. **Projekt vorbereiten** – Lege eine neue Datei `store-features.ts` an und importiere `signalStoreFeature`, `withState`, `withComputed`, `withMethods` aus `@ngrx/signals`.

2. **`withLoadingState()` erstellen** – Das Feature soll folgende State-Properties hinzufügen: `isLoading: boolean` und `error: string | null`. Füge eine Computed-Property `hasError` hinzu und Methoden `setLoading()`, `setError(msg: string)` und `clearError()`.

3. **`withPagination()` erstellen** – State-Properties: `currentPage: number`, `pageSize: number`, `totalItems: number`. Computed: `totalPages`, `hasPreviousPage`, `hasNextPage`. Methoden: `nextPage()`, `previousPage()`, `setPage(page: number)`, `setTotalItems(total: number)`.

4. **`ProductStore` aufbauen** – Erstelle einen Signal Store, der beide Custom Features einbindet:
   ```typescript
   export const ProductStore = signalStore(
     withState({ products: [] as Product[] }),
     withLoadingState(),
     withPagination(),
     withMethods(store => ({
       async loadProducts() { ... }
     }))
   );
   ```

5. **Komponente verdrahten** – Injiziere den `ProductStore` in eine Komponente und zeige `products()`, einen Loading-Spinner wenn `isLoading()` true ist, und Pagination-Buttons, die `nextPage()` / `previousPage()` aufrufen.

## Hints

<details>
<summary>Hint 1 – Grundstruktur von signalStoreFeature</summary>

```typescript
import { signalStoreFeature, withState, withComputed, withMethods } from '@ngrx/signals';
import { computed } from '@angular/core';

export function withLoadingState() {
  return signalStoreFeature(
    withState({
      isLoading: false,
      error: null as string | null,
    }),
    withComputed(({ error }) => ({
      hasError: computed(() => error() !== null),
    })),
    withMethods(store => ({
      setLoading(loading: boolean) {
        patchState(store, { isLoading: loading });
      },
      setError(msg: string) {
        patchState(store, { error: msg, isLoading: false });
      },
      clearError() {
        patchState(store, { error: null });
      },
    })),
  );
}
```

Vergiss nicht, `patchState` aus `@ngrx/signals` zu importieren.
</details>

<details>
<summary>Hint 2 – Pagination Computed Properties</summary>

```typescript
export function withPagination() {
  return signalStoreFeature(
    withState({
      currentPage: 1,
      pageSize: 10,
      totalItems: 0,
    }),
    withComputed(({ currentPage, pageSize, totalItems }) => ({
      totalPages: computed(() => Math.ceil(totalItems() / pageSize())),
      hasPreviousPage: computed(() => currentPage() > 1),
      hasNextPage: computed(() => currentPage() < Math.ceil(totalItems() / pageSize())),
    })),
    withMethods(store => ({
      nextPage() {
        if (store.hasNextPage()) {
          patchState(store, { currentPage: store.currentPage() + 1 });
        }
      },
      previousPage() {
        if (store.hasPreviousPage()) {
          patchState(store, { currentPage: store.currentPage() - 1 });
        }
      },
      setPage(page: number) {
        patchState(store, { currentPage: page });
      },
      setTotalItems(total: number) {
        patchState(store, { totalItems: total });
      },
    })),
  );
}
```
</details>

## Beispiellösung

```typescript
// store-features.ts
import { computed } from '@angular/core';
import { patchState, signalStoreFeature, withComputed, withMethods, withState } from '@ngrx/signals';

export function withLoadingState() {
  return signalStoreFeature(
    withState({ isLoading: false, error: null as string | null }),
    withComputed(({ error }) => ({
      hasError: computed(() => error() !== null),
    })),
    withMethods(store => ({
      setLoading: (loading: boolean) => patchState(store, { isLoading: loading }),
      setError: (msg: string) => patchState(store, { error: msg, isLoading: false }),
      clearError: () => patchState(store, { error: null }),
    })),
  );
}

export function withPagination() {
  return signalStoreFeature(
    withState({ currentPage: 1, pageSize: 10, totalItems: 0 }),
    withComputed(({ currentPage, pageSize, totalItems }) => ({
      totalPages: computed(() => Math.ceil(totalItems() / pageSize())),
      hasPreviousPage: computed(() => currentPage() > 1),
      hasNextPage: computed(() => currentPage() < Math.ceil(totalItems() / pageSize())),
    })),
    withMethods(store => ({
      nextPage: () => store.hasNextPage() && patchState(store, { currentPage: store.currentPage() + 1 }),
      previousPage: () => store.hasPreviousPage() && patchState(store, { currentPage: store.currentPage() - 1 }),
      setPage: (page: number) => patchState(store, { currentPage: page }),
      setTotalItems: (total: number) => patchState(store, { totalItems: total }),
    })),
  );
}

// product.store.ts
import { inject } from '@angular/core';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import { ProductService } from './product.service';
import { withLoadingState, withPagination } from './store-features';

export interface Product {
  id: number;
  name: string;
  price: number;
}

export const ProductStore = signalStore(
  { providedIn: 'root' },
  withState({ products: [] as Product[] }),
  withLoadingState(),
  withPagination(),
  withMethods((store, productService = inject(ProductService)) => ({
    async loadProducts() {
      store.setLoading(true);
      try {
        const { items, total } = await productService.getProducts({
          page: store.currentPage(),
          pageSize: store.pageSize(),
        });
        patchState(store, { products: items, isLoading: false });
        store.setTotalItems(total);
      } catch (err) {
        store.setError('Produkte konnten nicht geladen werden.');
      }
    },
  })),
);

// product-list.component.ts
import { Component, inject, effect } from '@angular/core';
import { ProductStore } from './product.store';

@Component({
  selector: 'app-product-list',
  standalone: true,
  template: `
    @if (store.isLoading()) {
      <p>Lade Produkte...</p>
    }
    @if (store.hasError()) {
      <p class="error">{{ store.error() }}</p>
    }
    <ul>
      @for (product of store.products(); track product.id) {
        <li>{{ product.name }} – {{ product.price | currency }}</li>
      }
    </ul>
    <div class="pagination">
      <button [disabled]="!store.hasPreviousPage()" (click)="store.previousPage(); store.loadProducts()">
        &laquo; Zurück
      </button>
      <span>Seite {{ store.currentPage() }} / {{ store.totalPages() }}</span>
      <button [disabled]="!store.hasNextPage()" (click)="store.nextPage(); store.loadProducts()">
        Weiter &raquo;
      </button>
    </div>
  `,
})
export class ProductListComponent {
  store = inject(ProductStore);

  constructor() {
    effect(() => {
      this.store.loadProducts();
    });
  }
}
```

## Weiterführendes

- **Typ-Constraints mit Generics**: Für Features, die andere Features voraussetzen, bietet `@ngrx/signals` ab v19 die Möglichkeit, mit TypeScript Generics und `type<{ ... }>()` sicherzustellen, dass ein Feature nur in kompatiblen Stores eingebunden werden kann – ideal für z.B. ein `withSorting()`-Feature, das `withPagination()` voraussetzt.
- Offiziell Docs: [NgRx Signal Store – Custom Features](https://ngrx.io/guide/signals/signal-store/custom-store-features)
