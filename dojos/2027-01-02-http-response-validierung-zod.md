# Angular Dojo: Runtime-Validierung von HTTP-Responses mit Zod
**Datum:** 2027-01-02
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du baust einen wiederverwendbaren RxJS-Operator `validate(schema)`, der HTTP-Responses zur Laufzeit gegen ein Zod-Schema prüft, und leitest die TypeScript-Typen direkt aus dem Schema ab.

## Hintergrund & Theorie
`HttpClient.get<User>()` ist nur eine Typ-Behauptung: TypeScript prüft zur Laufzeit nichts. Ändert das Backend ein Feld, entstehen Fehler erst tief in Templates oder Services. Mit Schema-Bibliotheken wie Zod definierst du das Schema einmal und erhältst zwei Dinge:

- **Runtime-Validierung** (`schema.safeParse(data)`)
- **Statische Typen** (`z.infer<typeof schema>`), also eine Single Source of Truth

Zod kann außerdem transformieren (z. B. ISO-Strings zu `Date`) und Defaults setzen. Ein eigener RxJS-Operator hält die Validierung aus den Komponenten heraus und erlaubt zentrales Error-Handling: Eine `ValidationError`-Klasse trägt die Zod-Issues und kann von einem globalen `ErrorHandler` geloggt werden.

## Aufgabe
Implementiere einen `validate`-Operator und nutze ihn in einem `UserService`. Die Komponente soll Validierungsfehler von normalen HTTP-Fehlern unterscheiden.

### Schritte
1. Installiere `zod` und definiere `UserSchema` (`id: number`, `name: string`, `email: string` als E-Mail, `createdAt` als String, der zu `Date` transformiert wird). Leite `type User` per `z.infer` ab.
2. Erstelle `class ValidationError extends Error` mit dem Feld `issues: z.ZodIssue[]`.
3. Schreibe `validate<T>(schema: z.ZodType<T>)` als `OperatorFunction<unknown, T>` mit `map` und `safeParse`. Bei Fehler wirf `ValidationError`.
4. Nutze `http.get('/api/users').pipe(validate(z.array(UserSchema)))` im Service und stelle das Ergebnis per `toSignal` bereit.
5. Unterscheide in der Komponente `HttpErrorResponse` und `ValidationError` und zeige passende Meldungen.

## Hints
<details>
<summary>Hint 1</summary>

`z.infer` liefert den Output-Typ (nach Transform). Für den Input-Typ gibt es `z.input<typeof schema>`. Deshalb ist der Operator mit `z.ZodType<Output, z.ZodTypeDef, Input>` zu typisieren (in Zod 4: `z.ZodType<Output>`).
</details>
<details>
<summary>Hint 2</summary>

Fehler in `map` werden von RxJS automatisch als Error-Notification weitergereicht, du musst also nur `throw` nutzen. Mit `catchError` im Service oder in der Komponente kannst du mit `instanceof` unterscheiden.
</details>

## Beispiellösung
```typescript
import { inject, Injectable } from '@angular/core';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { toSignal } from '@angular/core/rxjs-interop';
import { catchError, map, of, OperatorFunction } from 'rxjs';
import { z } from 'zod';

export const UserSchema = z.object({
  id: z.number(),
  name: z.string().min(1),
  email: z.string().email(),
  createdAt: z.string().datetime().transform((s) => new Date(s)),
});
export type User = z.infer<typeof UserSchema>;

export class ValidationError extends Error {
  constructor(public readonly issues: z.ZodIssue[]) {
    super(`Response validation failed: ${issues.length} issue(s)`);
    this.name = 'ValidationError';
  }
}

export function validate<T>(schema: z.ZodType<T, any, any>): OperatorFunction<unknown, T> {
  return map((data) => {
    const result = schema.safeParse(data);
    if (!result.success) throw new ValidationError(result.error.issues);
    return result.data;
  });
}

type State =
  | { status: 'ok'; users: User[] }
  | { status: 'http-error'; message: string }
  | { status: 'invalid'; issues: string[] };

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);

  users$ = this.http.get('/api/users').pipe(
    validate(z.array(UserSchema)),
    map((users): State => ({ status: 'ok', users })),
    catchError((err): ReturnType<typeof of<State>> => {
      if (err instanceof ValidationError) {
        return of({ status: 'invalid', issues: err.issues.map((i) => `${i.path.join('.')}: ${i.message}`) });
      }
      const message = err instanceof HttpErrorResponse ? err.message : 'Unknown error';
      return of({ status: 'http-error', message });
    }),
  );

  state = toSignal(this.users$, { initialValue: null });
}
```

## Weiterführendes
- Zod-Dokumentation: `safeParse`, `transform`, `z.input` vs. `z.infer`
- Alternativen: Valibot (kleineres Bundle), ArkType
- Idee: Den Operator als `HttpInterceptor` mit `HttpContextToken<z.ZodType>` pro Request konfigurierbar machen
