# Angular Dojo: Angular Material Chips (MatChipGrid mit Reactive Forms)
**Datum:** 2026-12-01
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie `MatChipGrid` und `MatChipRow` mit Reactive Forms integriert werden, um ein fortgeschrittenes Tag-Input-Feld mit Autocomplete, Validierung und dynamischem Hinzufügen/Entfernen von Chips zu bauen.

## Hintergrund & Theorie

Angular Material bietet zwei Chip-Varianten:

- **`MatChipListbox`** – für einfache Auswahl (read-only oder single/multi-select)
- **`MatChipGrid`** / **`MatChipRow`** – für editierbare Chip-Eingabe, designt für Formulare

`MatChipGrid` implementiert das `ControlValueAccessor`-Interface und kann direkt an einen `FormControl` gebunden werden. Kombiniert mit `MatAutocomplete` entsteht ein mächtiges Tag-Input-Feld.

**Wichtige Bausteine:**

```
MatChipGrid        → Container, verbunden mit FormControl
MatChipRow         → Einzelner Chip (entfernbar via remove-Button)
MatChipInput       → Input-Element innerhalb des Chip-Grids
MatAutocompleteModule → Optionale Vervollständigung
```

Das `[matChipInputFor]` Directive verbindet ein `<input>` mit dem `MatChipGrid`. Über das Event `(matChipInputTokenEnd)` wird ein Chip hinzugefügt, wenn der User `Enter` drückt oder ein Trennzeichen (`,`, `Space`) tippt.

Seit Angular 17+ ist `MatChipsModule` Teil des Standalone-API und kann direkt importiert werden.

## Aufgabe

Baue eine **Skills-Eingabe-Komponente** für ein Entwicklerprofil. Der User kann:

1. Skill-Tags per Tastatur eingeben und mit `Enter` oder `,` bestätigen
2. Existierende Skills aus einer Autocomplete-Liste auswählen
3. Chips durch Klick auf `×` wieder entfernen
4. Das Formular validieren (mindestens 1, maximal 10 Skills)

### Schritte

1. **Standalone-Komponente anlegen** mit Imports von `MatChipsModule`, `MatFormFieldModule`, `MatAutocompleteModule`, `ReactiveFormsModule` und `MatIconModule`.

2. **FormControl definieren** für das aktuelle Input-Feld und ein `skillsControl` als `FormControl<string[]>` mit einem Custom Validator (`minLength`, `maxLength` auf Array-Ebene).

3. **Template aufbauen:**
   ```html
   <mat-form-field>
     <mat-label>Skills</mat-label>
     <mat-chip-grid #chipGrid [formControl]="skillsControl">
       <mat-chip-row *ngFor="let skill of skillsControl.value"
                     (removed)="removeSkill(skill)">
         {{ skill }}
         <button matChipRemove><mat-icon>cancel</mat-icon></button>
       </mat-chip-row>
     </mat-chip-grid>
     <input [matChipInputFor]="chipGrid"
            [matAutocomplete]="auto"
            [formControl]="inputControl"
            (matChipInputTokenEnd)="addSkill($event)" />
     <mat-autocomplete #auto (optionSelected)="selectSkill($event)">
       <mat-option *ngFor="let opt of filteredOptions$ | async" [value]="opt">
         {{ opt }}
       </mat-option>
     </mat-autocomplete>
   </mat-form-field>
   ```

4. **Logik implementieren:**
   - `addSkill(event: MatChipInputEvent)` – fügt Chip hinzu, leert Input
   - `removeSkill(skill: string)` – entfernt Chip aus dem Array
   - `selectSkill(event: MatAutocompleteSelectedEvent)` – übernimmt Auswahl aus Dropdown
   - `filteredOptions$` – `Observable<string[]>` aus `inputControl.valueChanges` mit `startWith('')` und `map()` zum Filtern der Optionen (Duplikate und bereits gewählte Skills ausschließen)

5. **Fehleranzeige** unter dem Feld: Zeige Fehlermeldungen für `minRequired` und `maxExceeded`.

## Hints

<details>
<summary>Hint 1 – Custom Validator für Arrays</summary>

Ein Custom Validator für `FormControl<string[]>` prüft `value.length`:

```typescript
function skillsValidator(min: number, max: number): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const arr = (control.value as string[]) ?? [];
    if (arr.length < min) return { minRequired: { required: min, actual: arr.length } };
    if (arr.length > max) return { maxExceeded: { max, actual: arr.length } };
    return null;
  };
}
```

</details>

<details>
<summary>Hint 2 – Chip hinzufügen und Input leeren</summary>

```typescript
addSkill(event: MatChipInputEvent): void {
  const value = (event.value || '').trim();
  if (value && !this.skillsControl.value.includes(value)) {
    this.skillsControl.setValue([...this.skillsControl.value, value]);
  }
  event.chipInput!.clear();
  this.inputControl.setValue('');
}
```

</details>

<details>
<summary>Hint 3 – Autocomplete-Optionen filtern</summary>

```typescript
filteredOptions$ = this.inputControl.valueChanges.pipe(
  startWith(''),
  map(input => {
    const term = (input ?? '').toLowerCase();
    return this.allSkills.filter(s =>
      s.toLowerCase().includes(term) &&
      !this.skillsControl.value.includes(s)
    );
  })
);
```

</details>

## Beispiellösung

```typescript
import { Component, signal } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormControl, ReactiveFormsModule, AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';
import { MatChipsModule, MatChipInputEvent } from '@angular/material/chips';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatAutocompleteModule, MatAutocompleteSelectedEvent } from '@angular/material/autocomplete';
import { MatIconModule } from '@angular/material/icon';
import { COMMA, ENTER } from '@angular/cdk/keycodes';
import { startWith, map } from 'rxjs/operators';

function skillsValidator(min: number, max: number): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const arr = (control.value as string[]) ?? [];
    if (arr.length < min) return { minRequired: { required: min, actual: arr.length } };
    if (arr.length > max) return { maxExceeded: { max, actual: arr.length } };
    return null;
  };
}

@Component({
  selector: 'app-skills-input',
  standalone: true,
  imports: [
    CommonModule,
    ReactiveFormsModule,
    MatChipsModule,
    MatFormFieldModule,
    MatAutocompleteModule,
    MatIconModule,
  ],
  template: `
    <form>
      <mat-form-field appearance="outline" style="width: 100%">
        <mat-label>Skills (min. 1, max. 10)</mat-label>

        <mat-chip-grid #chipGrid [formControl]="skillsControl">
          @for (skill of skillsControl.value; track skill) {
            <mat-chip-row (removed)="removeSkill(skill)">
              {{ skill }}
              <button matChipRemove aria-label="Entfernen"><mat-icon>cancel</mat-icon></button>
            </mat-chip-row>
          }
        </mat-chip-grid>

        <input
          placeholder="Skill eingeben…"
          [matChipInputFor]="chipGrid"
          [matChipInputSeparatorKeyCodes]="separatorKeys"
          [matAutocomplete]="auto"
          [formControl]="inputControl"
          (matChipInputTokenEnd)="addSkill($event)"
        />

        <mat-autocomplete #auto (optionSelected)="selectSkill($event)">
          @for (opt of filteredOptions$ | async; track opt) {
            <mat-option [value]="opt">{{ opt }}</mat-option>
          }
        </mat-autocomplete>

        @if (skillsControl.hasError('minRequired')) {
          <mat-error>Mindestens {{ skillsControl.getError('minRequired').required }} Skill erforderlich.</mat-error>
        }
        @if (skillsControl.hasError('maxExceeded')) {
          <mat-error>Maximal {{ skillsControl.getError('maxExceeded').max }} Skills erlaubt.</mat-error>
        }
      </mat-form-field>

      <p>Ausgewählt: {{ skillsControl.value | json }}</p>
      <p>Formular-Status: {{ skillsControl.status }}</p>
    </form>
  `,
})
export class SkillsInputComponent {
  readonly separatorKeys = [ENTER, COMMA] as const;

  readonly allSkills = [
    'Angular', 'React', 'Vue', 'TypeScript', 'RxJS', 'NgRx',
    'Node.js', 'GraphQL', 'REST', 'Docker', 'Kubernetes', 'CI/CD',
  ];

  skillsControl = new FormControl<string[]>([], {
    nonNullable: true,
    validators: [skillsValidator(1, 10)],
  });

  inputControl = new FormControl('');

  filteredOptions$ = this.inputControl.valueChanges.pipe(
    startWith(''),
    map(input => {
      const term = (input ?? '').toLowerCase();
      return this.allSkills.filter(
        s => s.toLowerCase().includes(term) && !this.skillsControl.value.includes(s)
      );
    })
  );

  addSkill(event: MatChipInputEvent): void {
    const value = (event.value || '').trim();
    if (value && !this.skillsControl.value.includes(value)) {
      this.skillsControl.setValue([...this.skillsControl.value, value]);
      this.skillsControl.markAsTouched();
    }
    event.chipInput!.clear();
    this.inputControl.setValue('');
  }

  removeSkill(skill: string): void {
    const updated = this.skillsControl.value.filter(s => s !== skill);
    this.skillsControl.setValue(updated);
    this.skillsControl.markAsTouched();
  }

  selectSkill(event: MatAutocompleteSelectedEvent): void {
    const skill = event.option.value as string;
    if (!this.skillsControl.value.includes(skill)) {
      this.skillsControl.setValue([...this.skillsControl.value, skill]);
      this.skillsControl.markAsTouched();
    }
    this.inputControl.setValue('');
  }
}
```

## Weiterführendes

- **Chip-Sortierung per Drag & Drop:** Kombiniere `MatChipGrid` mit `CdkDragDrop` aus `@angular/cdk/drag-drop`, um die Chips umsortierbar zu machen.
- **Storybook-Tests:** Schreibe eine Storybook-Story für die `SkillsInputComponent` mit verschiedenen Validierungszuständen (leer, gültig, zu viele Chips).
- [Offizielle Doku: Angular Material Chips](https://material.angular.io/components/chips/overview)
