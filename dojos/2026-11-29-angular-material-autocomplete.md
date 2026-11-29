# Angular Dojo: Angular Material Autocomplete mit reaktiver Suche
**Datum:** 2026-11-29
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie `MatAutocomplete` mit einem reaktiven `FormControl` und RxJS-Operatoren kombiniert wird, um eine typeahead-Suche mit asynchronem Backend-Aufruf zu implementieren.

## Hintergrund & Theorie

`MatAutocomplete` ist eine Angular Material Komponente, die ein Text-Input mit einem Dropdown verbindet, das passende Vorschläge anzeigt. Der interessante Teil liegt in der **reaktiven Verbindung**: Jede Tastatureingabe löst (nach einer Verzögerung) eine Suche aus.

Folgende RxJS-Operatoren spielen zusammen:
- **`debounceTime(300)`** – wartet 300 ms nach der letzten Eingabe, bevor die Suche startet (verhindert zu viele Requests)
- **`distinctUntilChanged()`** – sendet keinen neuen Request, wenn sich der Wert nicht geändert hat
- **`switchMap()`** – bricht laufende Requests ab, wenn ein neuer Suchterm eintrifft (wichtig gegen Race Conditions)

Das Pattern `control.valueChanges.pipe(debounceTime, distinctUntilChanged, switchMap)` ist ein Klassiker für Live-Suchen.

Seit Angular 16 kann man `control.valueChanges` auch über `toSignal()` in ein Signal umwandeln und mit `computed()` eine reaktive gefilterte Liste berechnen – eine interessante Alternative für einfachere Fälle ohne Async-Backend.

Die Methode `displayWith` auf `<mat-autocomplete>` steuert, wie ein ausgewähltes Objekt im Input dargestellt wird (z.B. `user.name` statt `[object Object]`).

## Aufgabe

Erstelle eine Standalone-Komponente `UserSearchComponent`, die ein Textfeld mit Autocomplete zeigt. Bei jeder Eingabe werden (simulierte) User-Vorschläge vom Backend geladen und als Dropdown angezeigt. Nach Auswahl wird der vollständige Name im Input angezeigt und das ausgewählte User-Objekt per `@Output` nach außen gegeben.

### Schritte

1. Erstelle ein `UserSearchComponent` als Standalone-Komponente mit `MatAutocomplete`, `MatInput`, `MatFormField` und `ReactiveFormsModule`.
2. Definiere ein `FormControl<string>` für das Suchfeld.
3. Erstelle einen `UserService` mit einer Methode `searchUsers(query: string): Observable<User[]>`, die mit `of([...]).pipe(delay(200))` eine Backend-Suche simuliert.
4. Verbinde `searchControl.valueChanges` mit `debounceTime(300)`, `distinctUntilChanged()`, `filter(v => v.length >= 2)` und `switchMap()` zu einer `filteredUsers$`-Observable.
5. Implementiere die `displayWith`-Funktion, die `user.name` zurückgibt.
6. Füge einen `(optionSelected)`-Listener hinzu, der das ausgewählte `User`-Objekt per `outputRef.emit()` ausgibt.
7. Zeige im Template die Optionen per `@for` (oder `*ngFor`) in `<mat-option>` an, mit Name und E-Mail.

## Hints

<details>
<summary>Hint 1 – Setup des FormControl mit Autocomplete</summary>

```html
<mat-form-field>
  <mat-label>Benutzer suchen</mat-label>
  <input matInput [formControl]="searchControl" [matAutocomplete]="auto" />
  <mat-autocomplete #auto="matAutocomplete" [displayWith]="displayUser">
    @for (user of filteredUsers$ | async; track user.id) {
      <mat-option [value]="user">
        {{ user.name }} <small>({{ user.email }})</small>
      </mat-option>
    }
  </mat-autocomplete>
</mat-form-field>
```

`[value]="user"` speichert das ganze Objekt, `displayWith` sorgt für die korrekte Textanzeige.
</details>

<details>
<summary>Hint 2 – Reaktive Pipeline mit switchMap</summary>

```typescript
filteredUsers$ = this.searchControl.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  filter((value): value is string => typeof value === 'string' && value.length >= 2),
  switchMap(query => this.userService.searchUsers(query)),
);
```

Der Type Guard `(value): value is string` ist wichtig: Wenn eine Option ausgewählt wird, enthält `valueChanges` ein `User`-Objekt – das muss herausgefiltert werden, damit `switchMap` nur bei echten Suchanfragen feuert.
</details>

## Beispiellösung

```typescript
// user.model.ts
export interface User {
  id: number;
  name: string;
  email: string;
}

// user.service.ts
import { Injectable } from '@angular/core';
import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';
import { User } from './user.model';

const MOCK_USERS: User[] = [
  { id: 1, name: 'Alice Müller', email: 'alice@example.com' },
  { id: 2, name: 'Bob Schmidt', email: 'bob@example.com' },
  { id: 3, name: 'Clara Weber', email: 'clara@example.com' },
  { id: 4, name: 'David Bauer', email: 'david@example.com' },
  { id: 5, name: 'Eva Fischer', email: 'eva@example.com' },
];

@Injectable({ providedIn: 'root' })
export class UserService {
  searchUsers(query: string): Observable<User[]> {
    const q = query.toLowerCase();
    const results = MOCK_USERS.filter(
      u => u.name.toLowerCase().includes(q) || u.email.toLowerCase().includes(q),
    );
    return of(results).pipe(delay(200));
  }
}

// user-search.component.ts
import { Component, inject, output } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { MatAutocompleteModule, MatAutocompleteSelectedEvent } from '@angular/material/autocomplete';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { Observable } from 'rxjs';
import { debounceTime, distinctUntilChanged, filter, switchMap } from 'rxjs/operators';
import { AsyncPipe } from '@angular/common';
import { User } from './user.model';
import { UserService } from './user.service';

@Component({
  selector: 'app-user-search',
  standalone: true,
  imports: [
    ReactiveFormsModule,
    MatFormFieldModule,
    MatInputModule,
    MatAutocompleteModule,
    AsyncPipe,
  ],
  template: `
    <mat-form-field appearance="outline">
      <mat-label>Benutzer suchen</mat-label>
      <input
        matInput
        [formControl]="searchControl"
        [matAutocomplete]="auto"
        placeholder="Mindestens 2 Zeichen eingeben…"
      />
      <mat-autocomplete
        #auto="matAutocomplete"
        [displayWith]="displayUser"
        (optionSelected)="onUserSelected($event)"
      >
        @for (user of filteredUsers$ | async; track user.id) {
          <mat-option [value]="user">
            <span>{{ user.name }}</span>
            <small style="color: gray; margin-left: 8px">{{ user.email }}</small>
          </mat-option>
        }
      </mat-autocomplete>
    </mat-form-field>
  `,
})
export class UserSearchComponent {
  private userService = inject(UserService);

  userSelected = output<User>();

  searchControl = new FormControl<string | User>('');

  filteredUsers$: Observable<User[]> = this.searchControl.valueChanges.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    filter((value): value is string => typeof value === 'string' && value.length >= 2),
    switchMap(query => this.userService.searchUsers(query)),
  );

  displayUser = (user: User | string | null): string => {
    if (!user) return '';
    if (typeof user === 'string') return user;
    return user.name;
  };

  onUserSelected(event: MatAutocompleteSelectedEvent): void {
    this.userSelected.emit(event.option.value as User);
  }
}
```

## Weiterführendes

- **Signal-basierte Alternative:** `toSignal(this.searchControl.valueChanges)` + `computed()` eignet sich für synchrone Filter ohne HTTP-Calls, erspart das `async`-Pipe im Template.
- **Highlight-Pipe:** Für bessere UX kann eine `HighlightPipe` den Suchbegriff im Vorschlag fett hervorheben.
- **Virtuelle Liste:** Bei sehr vielen Ergebnissen lässt sich `<cdk-virtual-scroll-viewport>` innerhalb von `<mat-autocomplete>` einsetzen – allerdings erfordert das etwas CSS-Finetuning.
- Offizielle Doku: [Angular Material Autocomplete](https://material.angular.io/components/autocomplete/overview)
