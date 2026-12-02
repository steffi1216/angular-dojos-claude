# Angular Dojo: Angular Material Snackbar – Custom Components & Actions
**Datum:** 2026-12-02
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du `MatSnackBar` nicht nur für einfache Text-Nachrichten nutzt, sondern eigene Komponenten darin darstellst – inklusive Datenweitergabe, Benutzeraktionen und typsicherem Ergebnis-Handling.

## Hintergrund & Theorie

`MatSnackBar` ist Angulars eingebauter Benachrichtigungsmechanismus für kurze, nicht-aufdringliche Meldungen. Die meisten Entwickler nutzen nur die einfache `open(message, action)`-Variante. Die fortgeschrittene Methode `openFromComponent(component, config)` erlaubt es, beliebige Komponenten im Snackbar anzuzeigen.

**Kernkonzepte:**
- `MatSnackBar.openFromComponent<T, D>(component, config)` – öffnet eine Snackbar mit eigener Komponente
- `MAT_SNACK_BAR_DATA` – `InjectionToken` zum Übergeben von Daten an die Snackbar-Komponente
- `MatSnackBarRef<T>` – Referenz auf die aktive Snackbar; erlaubt programmatisches Schließen und das Liefern eines Rückgabewerts
- `afterDismissed()` – Observable, das nach dem Schließen feuert und optional `dismissedWithAction: true` liefert
- `afterOpened()` – Observable, das nach dem Öffnen feuert
- `config.duration` – automatisches Schließen nach n Millisekunden (0 = kein Auto-Close)

Custom Snackbars eignen sich ideal für undo-Aktionen (z. B. „Element gelöscht – Rückgängig"), mehrstufige Statusmeldungen oder farbige Feedback-Banner mit Icons.

## Aufgabe

Implementiere eine wiederverwendbare `NotificationService`-Wrapper-Klasse, die einen typsicheren `SnackbarNotification`-Typ kennt und über `openFromComponent` eine custom `SnackbarComponent` anzeigt. Die Komponente soll:

1. Eine Nachricht und einen optionalen `type` (`'success' | 'error' | 'info' | 'warning'`) darstellen
2. Ein Icon passend zum Typ anzeigen
3. Einen optionalen „Rückgängig"-Button besitzen, der einen Rückgabewert (`{ action: 'undo' }`) liefert
4. Den Rückgabewert im `NotificationService` als `Observable` exponieren, damit Aufrufer darauf reagieren können

### Schritte

1. **Custom Snackbar-Komponente anlegen**
   - Erstelle `snackbar-notification.component.ts` als Standalone-Komponente
   - Injiziere `MAT_SNACK_BAR_DATA` und `MatSnackBarRef`
   - Zeige Icon (z. B. `check_circle`, `error`, `info`, `warning`) anhand des `type`-Felds an
   - Klick auf „Rückgängig" ruft `snackBarRef.dismissWithAction()` auf

2. **Datentyp definieren**
   ```typescript
   export interface SnackbarData {
     message: string;
     type: 'success' | 'error' | 'info' | 'warning';
     undoable?: boolean;
   }
   ```

3. **`NotificationService` implementieren**
   - Methode `show(data: SnackbarData): Observable<boolean>` – gibt zurück, ob der User „Rückgängig" geklickt hat
   - Nutze `snackBarRef.afterDismissed()` und mappe `dismissedWithAction` auf `boolean`
   - Setze sinnvolle `duration`-Defaults (z. B. 4000 ms für Success, 0 für Error)

4. **Service in einer Demo-Komponente nutzen**
   - Zeige 4 Buttons (Success, Error, Info, Warning + Undo)
   - Abonniere das `Observable` und logge bzw. zeige an, ob „Rückgängig" geklickt wurde

## Hints

<details>
<summary>Hint 1 – MAT_SNACK_BAR_DATA injizieren</summary>

```typescript
import { MAT_SNACK_BAR_DATA } from '@angular/material/snack-bar';

@Component({ ... })
export class SnackbarNotificationComponent {
  data = inject<SnackbarData>(MAT_SNACK_BAR_DATA);
  snackBarRef = inject(MatSnackBarRef);
}
```

</details>

<details>
<summary>Hint 2 – afterDismissed() auswerten</summary>

```typescript
show(data: SnackbarData): Observable<boolean> {
  const ref = this.snackBar.openFromComponent(SnackbarNotificationComponent, {
    data,
    duration: data.type === 'error' ? 0 : 4000,
    panelClass: [`snack-${data.type}`],
  });
  return ref.afterDismissed().pipe(
    map(result => result.dismissedWithAction)
  );
}
```

</details>

## Beispiellösung

```typescript
// snackbar-notification.component.ts
import { Component, inject } from '@angular/core';
import { MatIconModule } from '@angular/material/icon';
import { MatButtonModule } from '@angular/material/button';
import {
  MAT_SNACK_BAR_DATA,
  MatSnackBarRef,
} from '@angular/material/snack-bar';

export interface SnackbarData {
  message: string;
  type: 'success' | 'error' | 'info' | 'warning';
  undoable?: boolean;
}

@Component({
  selector: 'app-snackbar-notification',
  standalone: true,
  imports: [MatIconModule, MatButtonModule],
  template: `
    <div class="snack-content">
      <mat-icon>{{ iconMap[data.type] }}</mat-icon>
      <span>{{ data.message }}</span>
      @if (data.undoable) {
        <button mat-button (click)="undo()">Rückgängig</button>
      }
    </div>
  `,
  styles: [`
    .snack-content { display: flex; align-items: center; gap: 8px; }
  `],
})
export class SnackbarNotificationComponent {
  data = inject<SnackbarData>(MAT_SNACK_BAR_DATA);
  snackBarRef = inject(MatSnackBarRef);

  iconMap: Record<SnackbarData['type'], string> = {
    success: 'check_circle',
    error: 'error',
    info: 'info',
    warning: 'warning',
  };

  undo(): void {
    this.snackBarRef.dismissWithAction();
  }
}

// notification.service.ts
import { Injectable, inject } from '@angular/core';
import { MatSnackBar } from '@angular/material/snack-bar';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';
import { SnackbarNotificationComponent, SnackbarData } from './snackbar-notification.component';

@Injectable({ providedIn: 'root' })
export class NotificationService {
  private snackBar = inject(MatSnackBar);

  show(data: SnackbarData): Observable<boolean> {
    const ref = this.snackBar.openFromComponent(SnackbarNotificationComponent, {
      data,
      duration: data.type === 'error' ? 0 : 4000,
      panelClass: [`snack-${data.type}`],
      horizontalPosition: 'end',
      verticalPosition: 'bottom',
    });

    return ref.afterDismissed().pipe(
      map(result => result.dismissedWithAction)
    );
  }
}

// demo.component.ts
import { Component, inject } from '@angular/core';
import { MatButtonModule } from '@angular/material/button';
import { NotificationService } from './notification.service';

@Component({
  selector: 'app-demo',
  standalone: true,
  imports: [MatButtonModule],
  template: `
    <button mat-raised-button color="primary" (click)="showSuccess()">Success</button>
    <button mat-raised-button color="warn" (click)="showError()">Error (kein Auto-Close)</button>
    <button mat-raised-button (click)="showInfo()">Info</button>
    <button mat-raised-button color="accent" (click)="showWithUndo()">Warning + Undo</button>
    @if (undoTriggered) {
      <p>Aktion wurde rückgängig gemacht!</p>
    }
  `,
})
export class DemoComponent {
  private notifications = inject(NotificationService);
  undoTriggered = false;

  showSuccess(): void {
    this.notifications.show({ message: 'Gespeichert!', type: 'success' }).subscribe();
  }

  showError(): void {
    this.notifications.show({ message: 'Fehler beim Laden.', type: 'error' }).subscribe();
  }

  showInfo(): void {
    this.notifications.show({ message: 'Neue Updates verfügbar.', type: 'info' }).subscribe();
  }

  showWithUndo(): void {
    this.notifications
      .show({ message: 'Element gelöscht.', type: 'warning', undoable: true })
      .subscribe(wasUndo => {
        this.undoTriggered = wasUndo;
      });
  }
}
```

## Weiterführendes

- Kombiniere `NotificationService` mit NgRx-Effects: Dispatche eine `undoAction`, wenn `wasUndo === true` zurückkommt – so erhältst du einen vollständigen Undo-Mechanismus im Store ohne zusätzliche Zustandsvariablen in Komponenten.
- Angular Docs – [MatSnackBar API](https://material.angular.io/components/snack-bar/api)
