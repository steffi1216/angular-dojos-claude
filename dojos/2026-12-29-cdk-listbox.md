# Angular Dojo: CDK Listbox – Barrierefreie Auswahllisten mit `@angular/cdk/listbox`
**Datum:** 2026-12-29
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du baust eine barrierefreie Single-/Multi-Select-Liste mit dem CDK Listbox und bindest sie per `ControlValueAccessor` an Reactive Forms an. Du verstehst, wie Tastaturnavigation, Typeahead und ARIA-Attribute automatisch bereitgestellt werden.

## Hintergrund & Theorie
Das `ListboxModule` des CDK liefert headless Direktiven: `cdkListbox` (Container, `role="listbox"`) und `cdkOption` (Einträge, `role="option"`). Das Styling bleibt komplett bei dir.

Wichtige Features:
- **Keyboard:** Pfeiltasten, Home/End, Typeahead, Space/Enter zum Auswählen, Shift+Pfeil für Bereichsauswahl.
- **Selection:** `cdkListboxMultiple` aktiviert Mehrfachauswahl; `cdkListboxUseActiveDescendant` nutzt `aria-activedescendant` statt Roving Tabindex.
- **Forms:** `CdkListbox` implementiert `ControlValueAccessor`, funktioniert also mit `formControl`/`ngModel`.
- **Werte:** Jede `cdkOption` hat ein `[cdkOption]="value"`; mit `cdkListboxCompareWith` vergleichst du Objekte.
- **Events:** `(cdkListboxValueChange)` liefert `ListboxValueChangeEvent` mit `value`, `option` und `listbox`.
- **Styling:** `aria-selected="true"` und `.cdk-option-active` eignen sich als Selektoren.

Gegenüber `<select multiple>` hast du volle Kontrolle über das Markup (Icons, Gruppen), ohne die A11y zu verlieren.

## Aufgabe
Baue eine `SkillPickerComponent`, in der Nutzer/innen aus einer Liste von Skills (Objekte `{ id, label }`) mehrere auswählen. Die Auswahl hängt an einem `FormControl<Skill[]>`; ein Validator verlangt mindestens 2 und höchstens 4 Einträge.

### Schritte
1. Importiere `CdkListbox` und `CdkOption` in eine Standalone-Komponente.
2. Rendere die Optionen per `@for` mit `[cdkOption]="skill"` und aktiviere `cdkListboxMultiple`.
3. Setze `cdkListboxCompareWith`, damit Objekte per `id` verglichen werden.
4. Binde `[formControl]="control"` an und schreibe einen Validator `selectionSize(min, max)`.
5. Style ausgewählte Optionen via `[aria-selected="true"]` und die aktive Option via `.cdk-option-active`.
6. Zeige Fehlermeldungen und die aktuelle Auswahl per Signal (`toSignal(control.valueChanges)`).

## Hints
<details>
<summary>Hint 1</summary>

`cdkListboxCompareWith` erwartet `(a, b) => boolean`. Definiere es als Klassen-Property (Arrow Function), damit `this` nicht verloren geht.
</details>
<details>
<summary>Hint 2</summary>

Der Validator gibt bei Verstoß z. B. `{ selectionSize: { min, max, actual } }` zurück. Beachte: Initial ist der Wert `[]`, also gilt der Fehler sofort – zeige ihn erst bei `touched`.
</details>

## Beispiellösung
```typescript
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { CdkListbox, CdkOption } from '@angular/cdk/listbox';
import { AbstractControl, FormControl, ReactiveFormsModule, ValidationErrors, ValidatorFn } from '@angular/forms';

interface Skill { id: number; label: string; }

const selectionSize = (min: number, max: number): ValidatorFn =>
  (c: AbstractControl<Skill[] | null>): ValidationErrors | null => {
    const actual = c.value?.length ?? 0;
    return actual < min || actual > max
      ? { selectionSize: { min, max, actual } }
      : null;
  };

@Component({
  selector: 'app-skill-picker',
  imports: [CdkListbox, CdkOption, ReactiveFormsModule],
  template: `
    <label id="skills-label">Skills (2–4)</label>
    <ul
      cdkListbox
      cdkListboxMultiple
      aria-labelledby="skills-label"
      [cdkListboxCompareWith]="compareById"
      [formControl]="control"
      (blur)="control.markAsTouched()"
    >
      @for (skill of skills; track skill.id) {
        <li [cdkOption]="skill">{{ skill.label }}</li>
      }
    </ul>

    @if (control.touched && control.errors?.['selectionSize']; as e) {
      <p class="error" role="alert">
        Wähle {{ e.min }}–{{ e.max }} Skills (aktuell {{ e.actual }}).
      </p>
    }

    <p>Auswahl: {{ labels() }}</p>
  `,
  styles: `
    ul { list-style: none; padding: 0; width: 240px; border: 1px solid #ccc; }
    li { padding: 8px 12px; cursor: pointer; }
    li[aria-selected='true'] { background: #1976d2; color: #fff; }
    li.cdk-option-active { outline: 2px solid #ff9800; outline-offset: -2px; }
    .error { color: #b00020; }
  `,
})
export class SkillPickerComponent {
  readonly skills: Skill[] = [
    { id: 1, label: 'Signals' },
    { id: 2, label: 'RxJS' },
    { id: 3, label: 'NgRx' },
    { id: 4, label: 'CDK' },
    { id: 5, label: 'Testing' },
  ];

  readonly control = new FormControl<Skill[]>([], {
    nonNullable: true,
    validators: [selectionSize(2, 4)],
  });

  readonly compareById = (a: Skill, b: Skill) => a.id === b.id;

  private readonly value = toSignal(this.control.valueChanges, {
    initialValue: this.control.value,
  });

  labels = () => this.value().map(s => s.label).join(', ') || '–';
}
```

## Weiterführendes
- [Angular CDK Listbox Doku](https://material.angular.dev/cdk/listbox/overview)
- Vergleiche mit `ListKeyManager` (Dojo vom 2026-09-19), auf dem Listbox intern aufbaut.
- Übung: Baue mit `CdkListbox` + `CdkConnectedOverlay` ein eigenes Select-Dropdown.
