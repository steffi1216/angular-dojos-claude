# Angular Dojo: canDeactivate – Unsaved-Changes-Guard
**Datum:** 2026-12-28
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du baust einen wiederverwendbaren, funktionalen `canDeactivate`-Guard, der Nutzer vor dem Verlust ungespeicherter Formular­änderungen warnt – inklusive `beforeunload`-Schutz beim Tab-Schließen.

## Hintergrund & Theorie
`CanDeactivateFn<T>` wird aufgerufen, bevor der Router eine Route verlässt. Der Guard erhält die Component-Instanz, den aktuellen und den nächsten Route-State und darf `boolean | UrlTree | Observable | Promise` zurückgeben. Statt für jede Komponente einen eigenen Guard zu schreiben, definiert man ein kleines Interface (`HasUnsavedChanges`), das Komponenten implementieren. So bleibt der Guard generisch und typsicher.

Wichtig: `canDeactivate` greift nur bei Router-Navigation. Beim Schließen des Tabs, Reload oder Wechsel zu einer externen URL braucht es zusätzlich einen `beforeunload`-Listener. Außerdem sollte der Dialog asynchron sein (z. B. Material Dialog / CDK Dialog), damit der Guard ein `Observable<boolean>` zurückgeben kann. Nach erfolgreichem Speichern darf der Guard nicht mehr blockieren – daher Dirty-State als Signal/Form-Status modellieren.

## Aufgabe
Erstelle eine `ProfileEditComponent` mit Reactive Form. Wenn das Formular dirty ist, soll das Verlassen der Route eine Bestätigung verlangen. Nach dem Speichern darf ohne Nachfrage navigiert werden.

### Schritte
1. Definiere `interface HasUnsavedChanges { hasUnsavedChanges(): boolean; }`.
2. Schreibe `unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges>`, der bei dirty State einen `ConfirmService` (Promise/Observable) befragt.
3. Implementiere das Interface in der Komponente (`form.dirty && !saved()`).
4. Registriere den Guard in der Route via `canDeactivate: [unsavedChangesGuard]`.
5. Füge einen `@HostListener('window:beforeunload')` hinzu, der bei dirty State `event.preventDefault()` aufruft.
6. Nach `save()` den Form-State mit `form.markAsPristine()` zurücksetzen und dann navigieren.

## Hints
<details>
<summary>Hint 1</summary>

Der Guard ist eine Funktion: `(component) => component.hasUnsavedChanges() ? confirm$ : true`. Du kannst `inject()` darin verwenden, da der Guard in einem Injection Context läuft.
</details>
<details>
<summary>Hint 2</summary>

Für `beforeunload` genügt `event.preventDefault()`; ein eigener Text wird von modernen Browsern ignoriert. Registriere den Listener nur, wenn nötig, oder prüfe den Dirty-State im Handler.
</details>

## Beispiellösung
```typescript
import { Component, HostListener, inject, signal, Injectable } from '@angular/core';
import { CanDeactivateFn, Router, Routes } from '@angular/router';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

@Injectable({ providedIn: 'root' })
export class ConfirmService {
  confirm(message: string): Promise<boolean> {
    return Promise.resolve(window.confirm(message)); // ersetzbar durch Dialog
  }
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (component) => {
  if (!component.hasUnsavedChanges()) return true;
  return inject(ConfirmService).confirm(
    'Du hast ungespeicherte Änderungen. Seite wirklich verlassen?'
  );
};

@Component({
  selector: 'app-profile-edit',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="save()">
      <input formControlName="name" placeholder="Name" />
      <button type="submit" [disabled]="form.invalid">Speichern</button>
    </form>
  `,
})
export class ProfileEditComponent implements HasUnsavedChanges {
  private fb = inject(FormBuilder);
  private router = inject(Router);
  saved = signal(false);

  form = this.fb.nonNullable.group({
    name: ['', Validators.required],
  });

  hasUnsavedChanges(): boolean {
    return this.form.dirty && !this.saved();
  }

  @HostListener('window:beforeunload', ['$event'])
  onBeforeUnload(event: BeforeUnloadEvent) {
    if (this.hasUnsavedChanges()) {
      event.preventDefault();
    }
  }

  async save() {
    // await api.save(this.form.getRawValue());
    this.form.markAsPristine();
    this.saved.set(true);
    await this.router.navigate(['/']);
  }
}

export const routes: Routes = [
  {
    path: 'profile/edit',
    component: ProfileEditComponent,
    canDeactivate: [unsavedChangesGuard],
  },
];
```

## Weiterführendes
- Angular Docs: „Route guards" – `CanDeactivateFn`
- Teste den Guard mit `TestBed.runInInjectionContext` und `RouterTestingHarness`.
- Überlege, wie du Browser-Back (popstate) behandelst: Der Router stellt die URL bei abgelehnter Navigation wieder her.
