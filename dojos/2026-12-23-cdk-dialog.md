# Angular Dojo: CDK Dialog – Headless Dialoge mit `@angular/cdk/dialog`
**Datum:** 2026-12-23
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du baust einen eigenen, vollständig stylebaren Confirm-Dialog mit dem `Dialog`-Service des CDK (ohne Angular Material) und lernst, Daten typsicher zu übergeben und Ergebnisse als Observable/Promise zurückzubekommen.

## Hintergrund & Theorie
`@angular/cdk/dialog` ist die "headless" Basis von `MatDialog`: Es liefert Overlay, Backdrop, Focus-Trap, ESC/Backdrop-Close, Scroll-Strategien und ARIA-Attribute, aber **kein Styling**. Damit eignet es sich für eigene Design-Systeme.

Kernkonzepte:
- `Dialog.open(Component, config)` gibt eine `DialogRef<R, C>` zurück. `R` ist der Ergebnistyp, `C` die Komponenteninstanz.
- Daten gelangen per `DIALOG_DATA`-Token in die Komponente (`inject(DIALOG_DATA)`), die `DialogRef` ebenfalls per `inject(DialogRef)`.
- `ref.closed` ist ein Observable, das genau einmal mit dem Ergebnis emittiert (`undefined`, wenn per ESC/Backdrop geschlossen).
- `DialogConfig`: `hasBackdrop`, `disableClose`, `autoFocus`, `restoreFocus`, `panelClass`, `backdropClass`, `ariaLabel`, `role` (`dialog` | `alertdialog`).
- Eigene Provider für den Dialog-Inhalt: `providers` in der Config.
- Mit `ref.overlayRef` kannst du Positionierung nachträglich ändern.

## Aufgabe
Erstelle einen wiederverwendbaren `ConfirmDialogService` auf Basis des CDK `Dialog`, der `confirm({ title, message, danger })` als `Promise<boolean>` bereitstellt und über eine eigene `ConfirmDialogComponent` gerendert wird.

### Schritte
1. Definiere `ConfirmData` (title, message, confirmLabel?, danger?).
2. Erstelle `ConfirmDialogComponent` (standalone, OnPush), die `DIALOG_DATA` und `DialogRef<boolean>` injiziert und zwei Buttons anbietet.
3. Setze `role="alertdialog"` bei `danger`, sowie `ariaLabel`/`ariaDescribedBy`.
4. Baue `ConfirmDialogService.confirm()`, das `dialog.open` aufruft und `ref.closed` mit `firstValueFrom` in ein `Promise<boolean>` mappt (`undefined` → `false`).
5. Style den Dialog über `panelClass` und eigene CSS (Backdrop, Panel, Animation).
6. Verwende den Service in einer Komponente für "Löschen"-Aktionen.

## Hints
<details>
<summary>Hint 1</summary>

Importiere `Dialog`, `DialogRef`, `DIALOG_DATA` aus `@angular/cdk/dialog`. `Dialog` ist `providedIn: 'root'`, du musst nur `inject(Dialog)` aufrufen.
</details>
<details>
<summary>Hint 2</summary>

`dialog.open<boolean, ConfirmData>(ConfirmDialogComponent, { data })` – die Generics sind `<Result, Data, Component>`.
</details>
<details>
<summary>Hint 3</summary>

Das CDK liefert keine Styles für das Panel. Das Overlay-CSS (`@angular/cdk/overlay-prebuilt.css`) musst du einbinden, sonst ist der Backdrop unsichtbar und das Panel falsch positioniert.
</details>

## Beispiellösung
```typescript
import { ChangeDetectionStrategy, Component, inject, Injectable } from '@angular/core';
import { Dialog, DialogRef, DIALOG_DATA } from '@angular/cdk/dialog';
import { firstValueFrom } from 'rxjs';

export interface ConfirmData {
  title: string;
  message: string;
  confirmLabel?: string;
  danger?: boolean;
}

@Component({
  selector: 'app-confirm-dialog',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="confirm" [class.danger]="data.danger">
      <h2 id="confirm-title">{{ data.title }}</h2>
      <p id="confirm-desc">{{ data.message }}</p>
      <div class="actions">
        <button type="button" cdkFocusInitial (click)="ref.close(false)">Abbrechen</button>
        <button type="button" class="primary" (click)="ref.close(true)">
          {{ data.confirmLabel ?? 'OK' }}
        </button>
      </div>
    </div>
  `,
  styles: `
    .confirm { background: #fff; padding: 1.5rem; border-radius: 12px; min-width: 320px; }
    .confirm.danger .primary { background: #c62828; color: #fff; }
    .actions { display: flex; gap: .5rem; justify-content: flex-end; margin-top: 1rem; }
  `,
})
export class ConfirmDialogComponent {
  protected readonly data = inject<ConfirmData>(DIALOG_DATA);
  protected readonly ref = inject<DialogRef<boolean>>(DialogRef);
}

@Injectable({ providedIn: 'root' })
export class ConfirmDialogService {
  private readonly dialog = inject(Dialog);

  async confirm(data: ConfirmData): Promise<boolean> {
    const ref = this.dialog.open<boolean, ConfirmData, ConfirmDialogComponent>(
      ConfirmDialogComponent,
      {
        data,
        role: data.danger ? 'alertdialog' : 'dialog',
        ariaLabelledBy: 'confirm-title',
        ariaDescribedBy: 'confirm-desc',
        hasBackdrop: true,
        disableClose: false,
        panelClass: 'app-dialog-panel',
        backdropClass: 'app-dialog-backdrop',
      },
    );
    return (await firstValueFrom(ref.closed)) ?? false;
  }
}

@Component({
  selector: 'app-user-row',
  template: `<button (click)="remove()">Löschen</button>`,
})
export class UserRowComponent {
  private readonly confirmDialog = inject(ConfirmDialogService);

  async remove() {
    const ok = await this.confirmDialog.confirm({
      title: 'Benutzer löschen?',
      message: 'Diese Aktion kann nicht rückgängig gemacht werden.',
      confirmLabel: 'Löschen',
      danger: true,
    });
    if (ok) { /* delete ... */ }
  }
}
```
```css
/* styles.css */
@import '@angular/cdk/overlay-prebuilt.css';
.app-dialog-backdrop { background: rgb(0 0 0 / .5); backdrop-filter: blur(2px); }
```

## Weiterführendes
- [Angular CDK Dialog Dokumentation](https://material.angular.io/cdk/dialog/overview)
- Vergleiche mit `MatDialog`: Material baut Animationen, Styling und `MatDialogRef` auf dem CDK-Dialog auf.
- Teste den Dialog mit `OverlayContainer` und `TestbedHarnessEnvironment`/`document`-Root-Loader.
