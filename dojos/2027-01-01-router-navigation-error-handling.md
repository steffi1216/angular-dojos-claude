# Angular Dojo: Router Navigation Error Handling (withNavigationErrorHandler & RedirectCommand)
**Datum:** 2027-01-01
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, Fehler während der Navigation (Resolver, lazy Routes, Guards) zentral mit `withNavigationErrorHandler` abzufangen und den Nutzer per `RedirectCommand` auf eine Fehlerseite umzuleiten, statt dass die Navigation stillschweigend scheitert.

## Hintergrund & Theorie
Wirft ein Resolver, ein Guard oder ein `loadComponent()`-Import (z. B. Chunk-Ladefehler) einen Fehler, emittiert der Router ein `NavigationError`-Event. Ohne Handler wird der Fehler geworfen, die Navigation bricht ab und der Nutzer bleibt auf der alten Seite.

Mit `provideRouter(routes, withNavigationErrorHandler(handler))` registrierst du einen zentralen Handler. Er läuft im Injection Context (du kannst also `inject()` nutzen) und bekommt ein `NavigationError` (`error`, `url`, `target`). Seit Angular 19 darf der Handler einen `RedirectCommand` zurückgeben – der Router navigiert dann dorthin, statt den Fehler zu werfen. Gibst du nichts zurück, wird der Fehler weitergereicht (bzw. ein Promise-Reject).

Typische Muster:
- Chunk-Load-Fehler (`ChunkLoadError`) → Seite neu laden oder Hinweis zeigen
- `HttpErrorResponse` 404 im Resolver → Redirect auf `/not-found`
- 401/403 → Redirect auf `/login`
- Logging/Monitoring zentral an einer Stelle

Wichtig: Resolver-Fehler, die du lokal per `catchError` behandelst, erreichen den globalen Handler nie.

## Aufgabe
Baue eine kleine App mit einem `user/:id`-Route, deren Resolver bei unbekannten IDs einen HTTP-404 wirft. Ein zentraler Error Handler soll je nach Fehlerart umleiten und den Fehlergrund dem Ziel mitgeben.

### Schritte
1. Erstelle `UserService.get(id)`, der für `id === '0'` einen `HttpErrorResponse` (404) und für `id === '500'` einen 500er wirft.
2. Schreibe einen funktionalen Resolver `userResolver`, der den Service aufruft (ohne `catchError`).
3. Implementiere `navigationErrorHandler(error: NavigationError)` mit `inject(Router)`: 404 → `/not-found`, 401/403 → `/login`, alles andere → `/error`. Gib jeweils einen `RedirectCommand` zurück.
4. Übergib den Grund via `NavigationBehaviorOptions` (`state`), und logge den Fehler über einen `LoggerService`.
5. Registriere den Handler in `app.config.ts` mit `withNavigationErrorHandler`.
6. Lies den Grund in der Fehlerseite über `router.getCurrentNavigation()?.extras.state` bzw. `history.state` aus.

## Hints
<details>
<summary>Hint 1</summary>

`RedirectCommand` nimmt einen `UrlTree` und optional `NavigationBehaviorOptions`: `new RedirectCommand(router.parseUrl('/not-found'), { state: { reason: '...' } })`.
</details>
<details>
<summary>Hint 2</summary>

Prüfe `error.error instanceof HttpErrorResponse` und dann `.status`. Für Chunk-Fehler: `error.error?.name === 'ChunkLoadError'` bzw. Message enthält `Failed to fetch dynamically imported module`.
</details>

## Beispiellösung
```typescript
// user.service.ts
@Injectable({ providedIn: 'root' })
export class UserService {
  get(id: string): Observable<{ id: string; name: string }> {
    if (id === '0') {
      return throwError(() => new HttpErrorResponse({ status: 404, url: `/api/users/${id}` }));
    }
    if (id === '500') {
      return throwError(() => new HttpErrorResponse({ status: 500 }));
    }
    return of({ id, name: `User ${id}` });
  }
}

// user.resolver.ts
export const userResolver: ResolveFn<{ id: string; name: string }> = (route) =>
  inject(UserService).get(route.paramMap.get('id')!);

// navigation-error.handler.ts
export function navigationErrorHandler(navError: NavigationError): RedirectCommand | void {
  const router = inject(Router);
  const logger = inject(LoggerService);
  const err = navError.error;

  logger.error('Navigation failed', { url: navError.url, err });

  if (err instanceof HttpErrorResponse) {
    if (err.status === 404) {
      return new RedirectCommand(router.parseUrl('/not-found'), {
        state: { reason: `Ressource nicht gefunden: ${navError.url}` },
      });
    }
    if (err.status === 401 || err.status === 403) {
      return new RedirectCommand(
        router.createUrlTree(['/login'], { queryParams: { returnUrl: navError.url } }),
      );
    }
  }

  if (String(err?.message).includes('dynamically imported module')) {
    // Chunk nach neuem Deployment nicht mehr vorhanden -> harter Reload
    window.location.assign(navError.url);
    return;
  }

  return new RedirectCommand(router.parseUrl('/error'), {
    state: { reason: 'Unerwarteter Fehler' },
  });
}

// app.routes.ts
export const routes: Routes = [
  { path: 'user/:id', resolve: { user: userResolver }, loadComponent: () => import('./user.component').then(m => m.UserComponent) },
  { path: 'not-found', loadComponent: () => import('./not-found.component').then(m => m.NotFoundComponent) },
  { path: 'error', loadComponent: () => import('./error.component').then(m => m.ErrorComponent) },
  { path: 'login', loadComponent: () => import('./login.component').then(m => m.LoginComponent) },
];

// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withNavigationErrorHandler(navigationErrorHandler)),
    provideHttpClient(),
  ],
};

// not-found.component.ts
@Component({
  standalone: true,
  template: `<h1>404</h1><p>{{ reason }}</p>`,
})
export class NotFoundComponent {
  reason = inject(Router).getCurrentNavigation()?.extras.state?.['reason'] ?? 'Unbekannt';
}
```

## Weiterführendes
- Angular Docs: `withNavigationErrorHandler`, `RedirectCommand`, `NavigationError`
- Kombiniere den Handler mit dem globalen `ErrorHandler` und Monitoring (Sentry) für Chunk-Fehler nach Deployments.
- Teste den Handler mit `RouterTestingHarness` und einem fehlschlagenden Resolver.
