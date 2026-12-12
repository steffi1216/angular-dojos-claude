# Angular Dojo: Reactive Forms + Signals Integration
**Datum:** 2026-12-12
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du Reactive Forms mit Angular Signals verbindest: Formularwerte als Signals lesen, `computed()`-Signale aus Formulardaten ableiten und Formularzustände reaktiv steuern – ohne manuelle Subscriptions.

## Hintergrund & Theorie

Reactive Forms arbeiten mit `Observable`-basierten Streams (`valueChanges`, `statusChanges`). Angular Signals sind synchron und eignen sich hervorragend für UI-Zustände. Beide Welten lassen sich elegant über `toSignal()` aus `@angular/core/rxjs-interop` verbinden.

Das Schlüsselprinzip:

```typescript
const formValue = toSignal(form.valueChanges, { initialValue: form.value });
```

Damit wird das Formular-Observable in ein Signal umgewandelt. Alle nachgelagerten `computed()`-Signale aktualisieren sich automatisch, wenn sich der Formularwert ändert – ohne `subscribe()`, ohne manuelle Teardown-Logik.

**Vorteile gegenüber direktem `valueChanges.subscribe()`:**
- Automatisches Cleanup via `DestroyRef` (kein `takeUntilDestroyed()` nötig)
- Verwendbar in `computed()` und `effect()`
- Template liest den Wert synchron
- Bessere Integration mit `OnPush`-Strategien und zoneless Angular

Seit Angular 18 lassen sich so vollständig signals-getriebene Formulare bauen, die trotzdem die mächtige Reactive-Forms-API (Validierung, `FormArray`, `FormBuilder`) nutzen.

## Aufgabe

Erstelle einen **Passwort-Stärke-Checker** als Standalone-Komponente. Der Nutzer gibt ein Passwort ein, und die Komponente zeigt in Echtzeit an:
- Eine Stärkebewertung (Schwach / Mittel / Stark)
- Welche Kriterien noch fehlen (Großbuchstabe, Zahl, Sonderzeichen, mind. 8 Zeichen)
- Ob Passwort und Bestätigungsfeld übereinstimmen

Die gesamte UI-Logik soll über `computed()`-Signale abgebildet werden – **keine einzige `subscribe()`-Zeile**.

### Schritte

1. Erstelle eine Standalone-Komponente `PasswordCheckerComponent` mit einem `FormGroup` aus zwei Feldern: `password` und `confirmPassword`.

2. Wandle `form.valueChanges` mit `toSignal()` in ein Signal um. Setze `initialValue` auf `form.value`, damit das Signal sofort einen Wert hat.

3. Erstelle ein `computed()`-Signal `criteria`, das aus dem Passwortwert ein Objekt mit den Boole-Flags `hasUpper`, `hasNumber`, `hasSpecial`, `hasLength` ableitet.

4. Erstelle ein `computed()`-Signal `strength`, das anhand der erfüllten Kriterien einen String (`'weak'`, `'medium'` oder `'strong'`) zurückgibt.

5. Erstelle ein `computed()`-Signal `passwordsMatch`, das prüft, ob beide Felder identisch sind.

6. Binde alle Signale im Template an – nutze `@if` und `@for` für die Kriterienliste.

## Hints

<details>
<summary>Hint 1 – toSignal mit initialValue</summary>

`valueChanges` emittiert erst nach der ersten Änderung. Ohne `initialValue` ist das Signal anfangs `undefined`. Übergib daher den aktuellen Wert:

```typescript
const formValue = toSignal(this.form.valueChanges, {
  initialValue: this.form.value
});
```

Alternativ nutze `startWith` aus RxJS:

```typescript
const formValue = toSignal(
  this.form.valueChanges.pipe(startWith(this.form.value))
);
```

</details>

<details>
<summary>Hint 2 – computed() für die Stärkeberechnung</summary>

Lies den Passwortwert aus dem Signal und leite die Stärke ab:

```typescript
readonly strength = computed(() => {
  const met = Object.values(this.criteria()).filter(Boolean).length;
  if (met <= 1) return 'weak';
  if (met <= 3) return 'medium';
  return 'strong';
});
```

Für die Kriterien-Checks:

```typescript
readonly criteria = computed(() => {
  const pwd = this.formValue().password ?? '';
  return {
    hasLength:  pwd.length >= 8,
    hasUpper:   /[A-Z]/.test(pwd),
    hasNumber:  /[0-9]/.test(pwd),
    hasSpecial: /[^A-Za-z0-9]/.test(pwd),
  };
});
```

</details>

## Beispiellösung

```typescript
import { Component, computed, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { toSignal } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-password-checker',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form">
      <label>
        Passwort
        <input formControlName="password" type="password" />
      </label>

      <label>
        Bestätigung
        <input formControlName="confirmPassword" type="password" />
      </label>
    </form>

    <div class="strength" [attr.data-level]="strength()">
      Stärke: {{ strength() }}
    </div>

    <ul class="criteria">
      @for (item of criteriaList(); track item.label) {
        <li [class.met]="item.met">
          {{ item.met ? '✓' : '✗' }} {{ item.label }}
        </li>
      }
    </ul>

    @if (formValue().confirmPassword) {
      <p [class.match]="passwordsMatch()" [class.mismatch]="!passwordsMatch()">
        {{ passwordsMatch() ? 'Passwörter stimmen überein' : 'Passwörter stimmen nicht überein' }}
      </p>
    }
  `,
  styles: [`
    .met    { color: green; }
    .match  { color: green; }
    .mismatch { color: red; }
    [data-level="weak"]   { color: red; }
    [data-level="medium"] { color: orange; }
    [data-level="strong"] { color: green; }
  `]
})
export class PasswordCheckerComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    password:        ['', Validators.required],
    confirmPassword: ['', Validators.required],
  });

  // Formular-Observable → Signal (kein subscribe nötig)
  readonly formValue = toSignal(this.form.valueChanges, {
    initialValue: this.form.value as { password: string; confirmPassword: string },
  });

  readonly criteria = computed(() => {
    const pwd = this.formValue().password ?? '';
    return {
      hasLength:  pwd.length >= 8,
      hasUpper:   /[A-Z]/.test(pwd),
      hasNumber:  /[0-9]/.test(pwd),
      hasSpecial: /[^A-Za-z0-9]/.test(pwd),
    };
  });

  // Für das Template als Array aufbereitet
  readonly criteriaList = computed(() => {
    const c = this.criteria();
    return [
      { label: 'Mind. 8 Zeichen',    met: c.hasLength },
      { label: 'Großbuchstabe',       met: c.hasUpper },
      { label: 'Zahl',                met: c.hasNumber },
      { label: 'Sonderzeichen',       met: c.hasSpecial },
    ];
  });

  readonly strength = computed((): 'weak' | 'medium' | 'strong' => {
    const met = Object.values(this.criteria()).filter(Boolean).length;
    if (met <= 1) return 'weak';
    if (met <= 3) return 'medium';
    return 'strong';
  });

  readonly passwordsMatch = computed(() => {
    const { password, confirmPassword } = this.formValue();
    return !!password && password === confirmPassword;
  });
}
```

## Weiterführendes

- Ergänze einen Cross-Field-Validator auf `FormGroup`-Ebene (`.setValidators()`) der das Match prüft, und lies den `form.statusChanges`-Stream ebenfalls als Signal ein – so kannst du `form.valid` als Signal exponieren.
- Für komplexere Fälle mit `FormArray` (z. B. dynamische E-Mail-Felder) funktioniert dasselbe Muster: `toSignal(formArray.valueChanges, { initialValue: formArray.value })`.
- Offizielle Doku: [https://angular.dev/guide/signals/rxjs-interop](https://angular.dev/guide/signals/rxjs-interop)
