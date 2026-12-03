# Angular Dojo: Angular Material Bottom Sheet
**Datum:** 2026-12-03
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du mit `MatBottomSheet` dynamische Bottom-Sheet-Overlays öffnest, Daten hinein- und herausleitest und das Schließverhalten sowie die Scroll-Strategie steuerst.

## Hintergrund & Theorie
`MatBottomSheet` ist eine Alternative zum Dialog für mobile-freundliche Aktionsmenüs und kontextsensitive Panels. Im Gegensatz zum `MatDialog` erscheint das Sheet von unten und eignet sich besonders für "Share Sheet"-, Aktionsauswahl- oder Filterpanels.

Wichtige Unterschiede zu `MatDialog`:
- **Daten übergeben** über `MatBottomSheetConfig.data`, abgerufen via `MAT_BOTTOM_SHEET_DATA` (Injection Token)
- **Ergebnis empfangen** über `MatBottomSheetRef.afterDismissed()` – gibt ein `Observable` zurück
- **Schließen mit Rückgabewert**: `bottomSheetRef.dismiss(result)` statt `dialogRef.close(result)`
- **Scroll-Strategie** (`scrollStrategy`) kontrolliert, was passiert, wenn der Hintergrund scrollt: `noop`, `close`, `block` oder `reposition`
- Der `MatBottomSheetRef` erlaubt auch das programmatische Schließen (`dismiss()`) und das Reagieren auf das Schließen (`afterOpened()`, `afterDismissed()`).

Für fortgeschrittene Szenarien kann die `backdropClass` angepasst und das `hasBackdrop` deaktiviert werden, z. B. für persistente Panels.

## Aufgabe
Erstelle ein "Share Options"-Feature: Ein Button öffnet ein Bottom Sheet, das Sharing-Optionen (z. B. "Link kopieren", "Per E-Mail teilen", "Abbrechen") anzeigt. Der gewählte Aktionsname wird nach dem Schließen im aufrufenden Component angezeigt.

### Schritte
1. Erstelle eine neue Standalone-Komponente `ShareBottomSheetComponent` als Bottom-Sheet-Inhalt. Sie empfängt einen Titel via `MAT_BOTTOM_SHEET_DATA` und stellt drei Aktionsbuttons bereit.
2. Beim Klick auf eine Option ruft das Sheet `bottomSheetRef.dismiss(optionName)` auf; beim Klick auf "Abbrechen" ruft es `dismiss(null)` auf.
3. In deinem Haupt-Component (z. B. `AppComponent`) injizierst du `MatBottomSheet` und öffnest das Sheet per `open()`. Die übergebenen Daten enthalten den Titel `'Angular Dojo'`.
4. Subscribiere auf `afterDismissed()` und zeige den gewählten Aktionsnamen in der Template an (z. B. `Gewählt: Link kopieren`). Nutze `takeUntilDestroyed()` zur Subscription-Verwaltung.
5. **Bonus:** Übergib `scrollStrategy: overlay.scrollStrategies.close()` in der Config, damit das Sheet beim Scrollen automatisch geschlossen wird.

## Hints
<details>
<summary>Hint 1 – MAT_BOTTOM_SHEET_DATA injecten</summary>

```typescript
import { MAT_BOTTOM_SHEET_DATA, MatBottomSheetRef } from '@angular/material/bottom-sheet';
import { inject } from '@angular/core';

@Component({ /* ... */ })
export class ShareBottomSheetComponent {
  readonly data = inject<{ title: string }>(MAT_BOTTOM_SHEET_DATA);
  readonly sheetRef = inject(MatBottomSheetRef<ShareBottomSheetComponent>);

  select(option: string | null) {
    this.sheetRef.dismiss(option);
  }
}
```
</details>

<details>
<summary>Hint 2 – Bottom Sheet öffnen und Ergebnis empfangen</summary>

```typescript
import { MatBottomSheet } from '@angular/material/bottom-sheet';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class AppComponent {
  private readonly bottomSheet = inject(MatBottomSheet);
  private readonly destroyRef = inject(DestroyRef);
  selected = signal<string | null>(null);

  openSheet() {
    const ref = this.bottomSheet.open(ShareBottomSheetComponent, {
      data: { title: 'Angular Dojo' },
    });
    ref.afterDismissed()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(result => this.selected.set(result ?? 'Abgebrochen'));
  }
}
```
</details>

<details>
<summary>Hint 3 – Scroll Strategy mit Overlay</summary>

```typescript
import { Overlay } from '@angular/cdk/overlay';

@Component({ /* ... */ })
export class AppComponent {
  private readonly overlay = inject(Overlay);
  private readonly bottomSheet = inject(MatBottomSheet);

  openSheet() {
    this.bottomSheet.open(ShareBottomSheetComponent, {
      data: { title: 'Angular Dojo' },
      scrollStrategy: this.overlay.scrollStrategies.close(),
    });
  }
}
```
</details>

## Beispiellösung

```typescript
// share-bottom-sheet.component.ts
import { Component, inject } from '@angular/core';
import { MatListModule } from '@angular/material/list';
import { MatIconModule } from '@angular/material/icon';
import { MAT_BOTTOM_SHEET_DATA, MatBottomSheetRef } from '@angular/material/bottom-sheet';

interface SheetData { title: string; }

@Component({
  standalone: true,
  imports: [MatListModule, MatIconModule],
  template: `
    <mat-nav-list>
      <h3 matSubheader>{{ data.title }} teilen</h3>
      @for (option of options; track option.label) {
        <a mat-list-item (click)="select(option.value)">
          <mat-icon matListItemIcon>{{ option.icon }}</mat-icon>
          <span matListItemTitle>{{ option.label }}</span>
        </a>
      }
      <a mat-list-item (click)="select(null)">
        <mat-icon matListItemIcon>close</mat-icon>
        <span matListItemTitle>Abbrechen</span>
      </a>
    </mat-nav-list>
  `,
})
export class ShareBottomSheetComponent {
  readonly data = inject<SheetData>(MAT_BOTTOM_SHEET_DATA);
  readonly sheetRef = inject(MatBottomSheetRef<ShareBottomSheetComponent>);

  readonly options = [
    { label: 'Link kopieren', value: 'Link kopieren', icon: 'link' },
    { label: 'Per E-Mail teilen', value: 'Per E-Mail teilen', icon: 'email' },
  ];

  select(option: string | null) {
    this.sheetRef.dismiss(option);
  }
}

// app.component.ts
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { MatBottomSheet } from '@angular/material/bottom-sheet';
import { MatButtonModule } from '@angular/material/button';
import { Overlay } from '@angular/cdk/overlay';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { ShareBottomSheetComponent } from './share-bottom-sheet.component';

@Component({
  standalone: true,
  imports: [MatButtonModule],
  template: `
    <button mat-raised-button color="primary" (click)="openSheet()">
      Teilen
    </button>
    @if (selected()) {
      <p>Gewählt: {{ selected() }}</p>
    }
  `,
})
export class AppComponent {
  private readonly bottomSheet = inject(MatBottomSheet);
  private readonly overlay = inject(Overlay);
  private readonly destroyRef = inject(DestroyRef);

  readonly selected = signal<string | null>(null);

  openSheet() {
    const ref = this.bottomSheet.open(ShareBottomSheetComponent, {
      data: { title: 'Angular Dojo' },
      scrollStrategy: this.overlay.scrollStrategies.close(),
    });

    ref.afterDismissed()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(result => this.selected.set(result ?? 'Abgebrochen'));
  }
}
```

## Weiterführendes
- Für persistente Panels (kein Backdrop, kein Auto-Schließen) `hasBackdrop: false` und `disableClose: true` kombinieren – ideal für mobile Filter-Panels, die den Inhalt gleichzeitig zeigen
- [Angular Material Bottom Sheet Docs](https://material.angular.io/components/bottom-sheet/overview)
- Vertiefe deine Kenntnisse über CDK Overlay Scroll Strategies in der CDK-Dokumentation, um das Verhalten bei komplexen Scroll-Hierarchien zu verstehen
