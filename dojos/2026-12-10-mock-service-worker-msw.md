# Angular Dojo: Mock Service Worker (MSW) für realistische API-Mocks in Tests
**Datum:** 2026-12-10
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du mit Mock Service Worker (MSW) HTTP-Anfragen auf Netzwerkebene abfängst und in Angular-Unit- sowie Integrationstests realistische API-Mocks erstellst – ohne `HttpTestingController` oder `HttpClientTestingModule`.

## Hintergrund & Theorie
Mock Service Worker (MSW) ist eine Mocking-Bibliothek, die Service Worker nutzt, um HTTP-Anfragen im Browser abzufangen, und in Node.js (für Tests) den `@mswjs/interceptors`-Mechanismus verwendet. Anders als Angulars `HttpTestingController`, das auf der Angular-eigenen HTTP-Schicht operiert, greift MSW tiefer an und mockt das eigentliche Netzwerk.

**Vorteile gegenüber `HttpTestingController`:**
- Mocks können unabhängig von Angular zwischen Unit-Tests, Integrationstests und dem Browser (Storybook, Dev-Server) geteilt werden.
- Tests spiegeln reales Verhalten besser wider: Interceptors, Serialisierung und HTTP-Fehlerbehandlung werden vollständig durchlaufen.
- Weniger boilerplate: Kein manuelles `expectOne()` / `flush()`.

**Typische Architektur:**
```
src/
  mocks/
    handlers.ts      // request handlers (gemeinsam für alle Umgebungen)
    server.ts        // Node-Server für Jest/Vitest
    browser.ts       // Service Worker für Browser (optional)
```

MSW 2.x verwendet die `http`-Helfer-API mit `HttpResponse` anstelle der alten `rest`-API.

## Aufgabe
Du hast eine `UserService`-Klasse, die `GET /api/users` und `GET /api/users/:id` aufruft. Schreibe MSW-Handler und aussagekräftige Integrationstests für eine `UserListComponent`, die diese Daten lädt und anzeigt.

### Schritte
1. Installiere MSW und erstelle die Handler-Datei `src/mocks/handlers.ts` mit zwei Request-Handlern für die `UserService`-Endpoints.
2. Richte den MSW-Node-Server in `src/mocks/server.ts` ein und konfiguriere ihn für Jest (Setup-/Teardown-Lifecycle in `jest.setup.ts` oder direkt im Test).
3. Schreibe in `user-list.component.spec.ts` einen Integrationstest, der die `UserListComponent` mit `TestBed` rendert. Der Test soll sicherstellen, dass Benutzer korrekt angezeigt werden (Happy Path) und dass ein Fehlerzustand bei `500 Internal Server Error` angezeigt wird. Überschreibe den Standard-Handler in einem Test mit `server.use(...)`.
4. Stelle sicher, dass die Interceptors nach jedem Test zurückgesetzt werden (`server.resetHandlers()`).

## Hints
<details>
<summary>Hint 1 – Handler-Syntax in MSW 2.x</summary>

```typescript
// src/mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' },
    ]);
  }),

  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params['id'], name: 'Alice' });
  }),
];
```

</details>
<details>
<summary>Hint 2 – Server-Setup und Lifecycle in Tests</summary>

```typescript
// src/mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

```typescript
// jest.setup.ts (oder im beforeAll/afterEach des Tests)
import { server } from './src/mocks/server';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

</details>
<details>
<summary>Hint 3 – Fehlerfall im Test überschreiben</summary>

```typescript
import { http, HttpResponse } from 'msw';
import { server } from '../mocks/server';

it('zeigt Fehlermeldung bei Server-Fehler', async () => {
  server.use(
    http.get('/api/users', () =>
      HttpResponse.json({ message: 'Internal Error' }, { status: 500 })
    )
  );
  // ... TestBed render + fixture.detectChanges() + Assertion
});
```

</details>

## Beispiellösung
```typescript
// src/mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export interface User { id: number; name: string; }

export const handlers = [
  http.get('/api/users', () =>
    HttpResponse.json<User[]>([
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' },
    ])
  ),
  http.get('/api/users/:id', ({ params }) =>
    HttpResponse.json<User>({ id: Number(params['id']), name: 'Alice' })
  ),
];
```

```typescript
// src/mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';
export const server = setupServer(...handlers);
```

```typescript
// src/app/user-list/user-list.component.ts
import { Component, OnInit, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { CommonModule } from '@angular/common';
import { User } from '../../mocks/handlers';

@Component({
  standalone: true,
  imports: [CommonModule],
  template: `
    @if (error()) {
      <p class="error">{{ error() }}</p>
    } @else {
      <ul>
        @for (user of users(); track user.id) {
          <li>{{ user.name }}</li>
        }
      </ul>
    }
  `,
})
export class UserListComponent implements OnInit {
  private http = inject(HttpClient);
  users = signal<User[]>([]);
  error = signal<string | null>(null);

  ngOnInit() {
    this.http.get<User[]>('/api/users').subscribe({
      next: (data) => this.users.set(data),
      error: () => this.error.set('Fehler beim Laden der Benutzer.'),
    });
  }
}
```

```typescript
// src/app/user-list/user-list.component.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { http, HttpResponse } from 'msw';
import { server } from '../../mocks/server';
import { UserListComponent } from './user-list.component';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

async function renderComponent() {
  await TestBed.configureTestingModule({
    imports: [UserListComponent],
    providers: [provideHttpClient()],
  }).compileComponents();

  const fixture = TestBed.createComponent(UserListComponent);
  fixture.detectChanges();
  // Warten bis HTTP-Anfragen abgeschlossen sind
  await fixture.whenStable();
  fixture.detectChanges();
  return fixture;
}

it('zeigt die Liste der Benutzer', async () => {
  const fixture = await renderComponent();
  const items = fixture.nativeElement.querySelectorAll('li');
  expect(items.length).toBe(2);
  expect(items[0].textContent).toContain('Alice');
  expect(items[1].textContent).toContain('Bob');
});

it('zeigt Fehlermeldung bei Server-Fehler', async () => {
  server.use(
    http.get('/api/users', () =>
      HttpResponse.json({ message: 'Internal Error' }, { status: 500 })
    )
  );
  const fixture = await renderComponent();
  const error = fixture.nativeElement.querySelector('.error');
  expect(error.textContent).toContain('Fehler beim Laden der Benutzer.');
});
```

## Weiterführendes
- MSW kann auch im Browser (Storybook, dev:serve) mit `browser.ts` + `setupWorker()` eingesetzt werden – so teilst du dieselben Handler zwischen Tests und Dev-Umgebung.
- Mit `server.use(http.get(...))` und `{ once: true }` als Option lassen sich One-Shot-Override-Handler erstellen, die sich nach dem ersten Treffer automatisch entfernen.
- Offizielle Docs: https://mswjs.io/docs/integrations/node
