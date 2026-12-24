# Angular Dojo: RedirectCommand & funktionales `redirectTo`
**Datum:** 2026-12-24
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, Redirects im Router dynamisch zu steuern: mit einer `redirectTo`-Funktion in der Route-Konfiguration und mit `RedirectCommand` als Rückgabewert von Guards und Resolvern (inkl. `NavigationExtras`).

## Hintergrund & Theorie
Klassisch war `redirectTo` ein statischer String. Seit Angular 18 darf `redirectTo` eine Funktion sein, die im Injection Context läuft und `ActivatedRouteSnapshot`-Informationen (`params`, `queryParams`, `data`, `url`) erhält. So kann ein Redirect z. B. von Query-Parametern, Feature Flags oder dem Login-Status abhängen.

Guards (`CanActivateFn`, `CanMatchFn`) und Resolver durften bisher nur `boolean` bzw. einen `UrlTree` liefern. `RedirectCommand` (Angular 18.2+) kapselt einen `UrlTree` plus `NavigationBehaviorOptions` (z. B. `replaceUrl`, `state`, `skipLocationChange`). Damit steuerst du, *wie* die Umleitung ausgeführt wird, statt nur *wohin*. Auch Resolver dürfen `RedirectCommand` zurückgeben – z. B. bei einem 404 vom Backend. In `withNavigationErrorHandler` kann ein Fehler ebenfalls in ein `RedirectCommand` übersetzt werden (Fehlerseite statt leerer Navigation).

Wichtig: Eine `redirectTo`-Funktion muss synchron sein (kein Observable/Promise) und darf nur Strings oder `UrlTree` liefern; asynchrone Entscheidungen gehören in Guards.

## Aufgabe
Baue eine kleine Router-Konfiguration für eine Shop-App:

1. `/old-product/:id?ref=...` leitet per `redirectTo`-Funktion auf `/products/:id` weiter und behält den `ref`-Query-Parameter bei.
2. Ein `authGuard` leitet nicht eingeloggte User per `RedirectCommand` auf `/login` um – mit `replaceUrl: true` und `state: { returnUrl }`.
3. Ein `productResolver` leitet bei unbekannter Produkt-ID per `RedirectCommand` auf `/not-found` um (ohne die URL in der Historie zu behalten).

### Schritte
1. Lege `AuthService` mit `isLoggedIn = signal(false)` und `ProductService` mit `getById(id): Observable<Product | undefined>` an.
2. Definiere die Route `old-product/:id` mit `redirectTo` als Funktion; nutze `inject(Router).createUrlTree`.
3. Schreibe `authGuard: CanActivateFn`, der ein `RedirectCommand` zurückgibt.
4. Schreibe `productResolver: ResolveFn<Product | RedirectCommand>`.
5. Registriere alles in `app.routes.ts` und teste im Browser bzw. mit `RouterTestingHarness`.

## Hints
<details>
<summary>Hint 1</summary>

Die `redirectTo`-Funktion bekommt ein Objekt mit `params`, `queryParams`, `url`, `data` etc. (`Omit<ActivatedRouteSnapshot, 'routeConfig' | 'component' | ...>`). Nutze `inject()` direkt im Funktionskörper.
</details>
<details>
<summary>Hint 2</summary>

`new RedirectCommand(urlTree, { replaceUrl: true, state: { returnUrl } })` – den `returnUrl` bekommst du im Guard über das zweite Argument `state.url` (`RouterStateSnapshot`).
</details>
<details>
<summary>Hint 3</summary>

Im Resolver: `map(p => p ?? new RedirectCommand(router.parseUrl('/not-found'), { skipLocationChange: true }))`.
</details>

## Beispiellösung
```typescript
// app.routes.ts
import { inject } from '@angular/core';
import {
  CanActivateFn, RedirectCommand, ResolveFn, Router, Routes,
} from '@angular/router';
import { map } from 'rxjs';

export interface Product { id: string; name: string }

export const authGuard: CanActivateFn = (_route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);
  if (auth.isLoggedIn()) return true;

  return new RedirectCommand(router.parseUrl('/login'), {
    replaceUrl: true,
    state: { returnUrl: state.url },
  });
};

export const productResolver: ResolveFn<Product | RedirectCommand> = (route) => {
  const router = inject(Router);
  return inject(ProductService)
    .getById(route.paramMap.get('id')!)
    .pipe(
      map(product =>
        product ?? new RedirectCommand(router.parseUrl('/not-found'), {
          skipLocationChange: true,
        }),
      ),
    );
};

export const routes: Routes = [
  {
    path: 'old-product/:id',
    redirectTo: ({ params, queryParams }) => {
      const router = inject(Router);
      const ref = queryParams['ref'];
      return router.createUrlTree(['/products', params['id']], {
        queryParams: ref ? { ref } : {},
      });
    },
  },
  {
    path: 'products/:id',
    canActivate: [authGuard],
    resolve: { product: productResolver },
    loadComponent: () =>
      import('./product-detail.component').then(m => m.ProductDetailComponent),
  },
  { path: 'login', loadComponent: () => import('./login.component').then(m => m.LoginComponent) },
  { path: 'not-found', loadComponent: () => import('./not-found.component').then(m => m.NotFoundComponent) },
];

// Optional: globaler Fehlerhandler
// provideRouter(routes, withNavigationErrorHandler(() =>
//   new RedirectCommand(inject(Router).parseUrl('/error'))));
```

## Weiterführendes
- Angular Docs: „Redirecting routes" und `RedirectCommand` API-Referenz
- `withNavigationErrorHandler` kombinieren mit Logging aus dem Router-Events-Dojo
- Test mit `RouterTestingHarness`: `await harness.navigateByUrl('/old-product/42?ref=x')` und `router.url` prüfen
