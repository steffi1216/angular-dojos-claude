# Angular Dojo: CDK SelectionModel
**Datum:** 2026-12-13
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst `SelectionModel` aus `@angular/cdk/collections` kennen und baust damit eine interaktive Tabelle mit Einzel- und Mehrfachauswahl, „Alle auswählen"-Logik und Signal-Integration.

## Hintergrund & Theorie
`SelectionModel` ist ein oft übersehenes CDK-Utility, das Auswahl-State (z. B. für Checkboxen in Tabellen) sauber kapselt. Es löst ein klassisches Problem: Ohne zentrales Modell muss man selected-State manuell in einem `Set` oder `boolean[]` pflegen – fehleranfällig und schwer zu kompositionieren.

**Kernkonzepte:**
- `new SelectionModel<T>(multiple, initialSelection)` – `multiple: true` erlaubt Mehrfachauswahl
- `model.select(item)` / `model.deselect(item)` / `model.toggle(item)`
- `model.isSelected(item)` – prüft Auswahl eines Items
- `model.selected` – Array aller aktuell gewählten Items
- `model.changed` – RxJS `Observable<SelectionChange<T>>` für reaktive Updates
- `model.hasValue()` – true wenn mindestens ein Item gewählt ist
- `model.isAllSelected(total)` – Hilfsmethode für „Alle"-Checkbox: true wenn `selected.length === total`
- `model.clear()` – Auswahl aufheben

Ab Angular 18 lässt sich `model.changed` einfach mit `toSignal()` in das Signal-System integrieren, sodass die UI automatisch reagiert.

```typescript
import { SelectionModel } from '@angular/cdk/collections';
```

## Aufgabe
Baue eine standalone Komponente `UserTableComponent`, die eine Liste von Nutzern mit Checkboxen anzeigt. Die Tabelle soll:

1. Mehrfachauswahl per Checkbox in jeder Zeile
2. Eine „Alle auswählen / abwählen"-Checkbox im Header
3. Ein berechnetes Label, das die Anzahl der gewählten Nutzer anzeigt
4. Einen „Löschen"-Button, der nur aktiv ist, wenn mindestens ein Nutzer gewählt ist

### Schritte
1. Interface `User` mit `id: number` und `name: string` definieren; ein Array mit 5 Beispiel-Nutzern anlegen.
2. `SelectionModel<User>` mit `multiple: true` initialisieren.
3. Die Header-Checkbox soll: gecheckt sein wenn alle ausgewählt sind, indeterminate sein wenn nur manche ausgewählt sind, und mit einem Click togglen (alle an / alle aus).
4. `model.changed` mit `toSignal()` verbinden und daraus ein `computed()` Signal für das Anzahl-Label ableiten.
5. Den „Löschen"-Button per `model.hasValue()` aktivieren/deaktivieren und im Click-Handler `model.clear()` aufrufen.
6. Template: Nutze native `<input type="checkbox">` oder `MatCheckbox` – beides funktioniert.

```html
<!-- Erwartetes UI-Skelett -->
<table>
  <thead>
    <tr>
      <th><input type="checkbox" [checked]="isAllSelected()" [indeterminate]="isIndeterminate()" (change)="toggleAll()"></th>
      <th>Name</th>
    </tr>
  </thead>
  <tbody>
    @for (user of users; track user.id) {
      <tr>
        <td><input type="checkbox" [checked]="selection.isSelected(user)" (change)="selection.toggle(user)"></td>
        <td>{{ user.name }}</td>
      </tr>
    }
  </tbody>
</table>
<p>{{ selectionLabel() }}</p>
<button [disabled]="!selection.hasValue()" (click)="deleteSelected()">Löschen</button>
```

## Hints

<details>
<summary>Hint 1 – SelectionModel initialisieren & changed als Signal</summary>

```typescript
import { SelectionModel } from '@angular/cdk/collections';
import { toSignal } from '@angular/core/rxjs-interop';

readonly selection = new SelectionModel<User>(true /* multiple */);

// changed emittiert SelectionChange<User> bei jeder Änderung
private readonly selectionChange = toSignal(this.selection.changed, {
  initialValue: null,
});

readonly selectionLabel = computed(() => {
  this.selectionChange(); // Abhängigkeit registrieren
  const count = this.selection.selected.length;
  return count === 0 ? 'Nichts ausgewählt' : `${count} Nutzer gewählt`;
});
```

</details>

<details>
<summary>Hint 2 – isAllSelected & isIndeterminate & toggleAll</summary>

```typescript
isAllSelected(): boolean {
  return this.selection.selected.length === this.users.length;
}

isIndeterminate(): boolean {
  return this.selection.hasValue() && !this.isAllSelected();
}

toggleAll(): void {
  if (this.isAllSelected()) {
    this.selection.clear();
  } else {
    this.selection.select(...this.users);
  }
}
```

Beachte: `select()` akzeptiert Rest-Parameter (`...items`), also alle Nutzer auf einmal übergeben.

</details>

## Beispiellösung

```typescript
import { Component, computed } from '@angular/core';
import { SelectionModel } from '@angular/cdk/collections';
import { toSignal } from '@angular/core/rxjs-interop';

interface User {
  id: number;
  name: string;
}

@Component({
  selector: 'app-user-table',
  standalone: true,
  template: `
    <table>
      <thead>
        <tr>
          <th>
            <input
              type="checkbox"
              [checked]="isAllSelected()"
              [indeterminate]="isIndeterminate()"
              (change)="toggleAll()"
            />
          </th>
          <th>Name</th>
        </tr>
      </thead>
      <tbody>
        @for (user of users; track user.id) {
          <tr [class.selected]="selection.isSelected(user)">
            <td>
              <input
                type="checkbox"
                [checked]="selection.isSelected(user)"
                (change)="selection.toggle(user)"
              />
            </td>
            <td>{{ user.name }}</td>
          </tr>
        }
      </tbody>
    </table>

    <p>{{ selectionLabel() }}</p>
    <button [disabled]="!selection.hasValue()" (click)="deleteSelected()">
      Löschen
    </button>
  `,
  styles: [`
    tr.selected td { background: #e3f2fd; }
    button:disabled { opacity: 0.4; cursor: not-allowed; }
  `],
})
export class UserTableComponent {
  readonly users: User[] = [
    { id: 1, name: 'Alice' },
    { id: 2, name: 'Bob' },
    { id: 3, name: 'Charlie' },
    { id: 4, name: 'Diana' },
    { id: 5, name: 'Eve' },
  ];

  readonly selection = new SelectionModel<User>(true);

  private readonly selectionChange = toSignal(this.selection.changed, {
    initialValue: null,
  });

  readonly selectionLabel = computed(() => {
    this.selectionChange(); // reaktive Abhängigkeit
    const count = this.selection.selected.length;
    return count === 0 ? 'Nichts ausgewählt' : `${count} Nutzer ausgewählt`;
  });

  isAllSelected(): boolean {
    return this.selection.selected.length === this.users.length;
  }

  isIndeterminate(): boolean {
    return this.selection.hasValue() && !this.isAllSelected();
  }

  toggleAll(): void {
    if (this.isAllSelected()) {
      this.selection.clear();
    } else {
      this.selection.select(...this.users);
    }
  }

  deleteSelected(): void {
    console.log('Zu löschen:', this.selection.selected);
    this.selection.clear();
  }
}
```

**Warum `toSignal(selection.changed)`?**
`SelectionModel` ist kein Signal-natives Objekt – es nutzt intern RxJS. Der Trick mit `this.selectionChange()` im `computed()` registriert eine reaktive Abhängigkeit: Jedes Mal, wenn sich die Auswahl ändert, wird `selectionLabel` neu berechnet.

**Bonus:** Für eine Einzel-Auswahl (Radio-Button-Semantik) einfach `new SelectionModel<User>(false)` verwenden.

## Weiterführendes
- Kombiniere `SelectionModel` mit `MatTable` und `MatCheckbox` aus Angular Material – die `<mat-table>` Docs zeigen dieses Pattern offiziell: [Selection column](https://material.angular.io/components/table/overview#selection)
- Mit NgRx: Auswahl-State in den Store heben und über eine Selector-Funktion als Signal ableiten, damit die Auswahl bei Navigation erhalten bleibt.
- `SelectionModel` unterstützt eine custom `compareWith`-Funktion (4. Konstruktor-Parameter) für Objekte, die per ID statt Referenz verglichen werden sollen – wichtig bei Daten aus HTTP-Requests.
