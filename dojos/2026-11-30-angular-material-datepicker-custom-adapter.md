# Angular Dojo: Angular Material DatePicker mit Custom DateAdapter
**Datum:** 2026-11-30
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du den Angular Material DatePicker mit einem eigenen `DateAdapter` und benutzerdefinierten `MAT_DATE_FORMATS` konfigurierst, um ein eigenes Datumsformat (z. B. `DD.MM.YYYY`) und ein benutzerdefiniertes Kalender-Locale zu unterstützen.

## Hintergrund & Theorie

Der Angular Material DatePicker basiert auf dem abstrakten `DateAdapter<D>`-Mechanismus. Angular Material liefert drei eingebaute Adapter:

| Adapter | Token | Paket |
|---|---|---|
| `NativeDateAdapter` | `NativeDateModule` | `@angular/material/core` |
| `LuxonDateAdapter` | `LuxonDateModule` | `@angular/material-luxon-adapter` |
| `MomentDateAdapter` | `MomentDateModule` | `@angular/material-moment-adapter` |

Über Dependency Injection kannst du per `MAT_DATE_LOCALE` das Locale steuern und mit `MAT_DATE_FORMATS` ein benutzerdefiniertes Anzeigeformat definieren. Für maximale Kontrolle – z. B. wenn du Luxon oder Day.js nutzt – kannst du `DateAdapter<D>` vollständig selbst implementieren.

Die zentralen DI-Tokens sind:
- `MAT_DATE_LOCALE` – steuert Sprache/Region (z. B. `'de-DE'`)
- `MAT_DATE_FORMATS` – definiert Display- und Parse-Formate
- `DateAdapter` – abstrakte Klasse, die Datums-Logik kapselt

Das Muster ist ein gutes Beispiel für Angular's **strategybasiertes DI-System**: Verhalten wird über Tokens injiziert und kann applikationsweit oder komponentenspezifisch überschrieben werden.

## Aufgabe

Erstelle einen DatePicker-Wrapper-Komponente, die:
1. Datumsanzeige in `DD.MM.YYYY`-Format (deutsches Format) nutzt
2. `de-DE` als Locale verwendet
3. eine Reactive-Form-Bindung mit `FormControl` besitzt
4. einen eigenen `NativeDateAdapter` per `useClass` bereitstellt, der `format()` überschreibt

### Schritte

1. **Projekt vorbereiten**: Füge `MatDatepickerModule`, `MatNativeDateModule`, `MatInputModule`, `ReactiveFormsModule` in die Standalone-Komponente ein.

2. **MAT_DATE_FORMATS überschreiben**: Definiere ein eigenes `MY_DATE_FORMATS`-Objekt mit deutschem Anzeigeformat (`DD.MM.YYYY`).

3. **Custom DateAdapter erstellen**: Erstelle eine Klasse `GermanDateAdapter extends NativeDateAdapter`, überschreibe `format(date, displayFormat)` um `Intl.DateTimeFormat` mit `'de-DE'` zu nutzen.

4. **Komponente konfigurieren**: Stell den Adapter und die Formate als `providers` in deiner Standalone-Komponente bereit (komponentenspezifisch, nicht global!).

5. **Template bauen**: Baue ein `<mat-form-field>` mit `<input matInput [matDatepicker]="picker">` und `<mat-datepicker #picker>`.

6. **FormControl verbinden**: Binde einen `FormControl` mit `[formControl]="dateControl"` und zeige den ISO-Wert im Template an.

## Hints

<details>
<summary>Hint 1 – MAT_DATE_FORMATS Objekt</summary>

```typescript
import { MatDateFormats } from '@angular/material/core';

export const MY_DATE_FORMATS: MatDateFormats = {
  parse: {
    dateInput: ['DD.MM.YYYY', 'DDMMYYYY'],
  },
  display: {
    dateInput: { day: '2-digit', month: '2-digit', year: 'numeric' },
    monthYearLabel: { month: 'short', year: 'numeric' },
    dateA11yLabel: { day: 'numeric', month: 'long', year: 'numeric' },
    monthYearA11yLabel: { month: 'long', year: 'numeric' },
  },
};
```

</details>

<details>
<summary>Hint 2 – Custom DateAdapter</summary>

```typescript
import { NativeDateAdapter } from '@angular/material/core';
import { Injectable } from '@angular/core';

@Injectable()
export class GermanDateAdapter extends NativeDateAdapter {
  override format(date: Date, displayFormat: Intl.DateTimeFormatOptions): string {
    return new Intl.DateTimeFormat('de-DE', displayFormat).format(date);
  }

  override parse(value: string): Date | null {
    // Format: DD.MM.YYYY
    if (typeof value === 'string' && value.includes('.')) {
      const [day, month, year] = value.split('.').map(Number);
      if (!isNaN(day) && !isNaN(month) && !isNaN(year)) {
        return new Date(year, month - 1, day);
      }
    }
    return super.parse(value);
  }
}
```

</details>

<details>
<summary>Hint 3 – providers in der Komponente</summary>

```typescript
providers: [
  { provide: DateAdapter, useClass: GermanDateAdapter },
  { provide: MAT_DATE_LOCALE, useValue: 'de-DE' },
  { provide: MAT_DATE_FORMATS, useValue: MY_DATE_FORMATS },
]
```

Durch das Setzen der Providers direkt an der Komponente gilt die Konfiguration nur für diesen Komponentenbaum – ein klassisches Beispiel für **hierarchisches DI**.

</details>

## Beispiellösung

```typescript
import { Component } from '@angular/core';
import { ReactiveFormsModule, FormControl } from '@angular/forms';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatInputModule } from '@angular/material/input';
import { MatFormFieldModule } from '@angular/material/form-field';
import {
  DateAdapter,
  MAT_DATE_FORMATS,
  MAT_DATE_LOCALE,
  MatDateFormats,
  NativeDateAdapter,
} from '@angular/material/core';
import { Injectable } from '@angular/core';

const MY_DATE_FORMATS: MatDateFormats = {
  parse: {
    dateInput: { day: 'numeric', month: 'numeric', year: 'numeric' },
  },
  display: {
    dateInput: { day: '2-digit', month: '2-digit', year: 'numeric' },
    monthYearLabel: { month: 'short', year: 'numeric' },
    dateA11yLabel: { day: 'numeric', month: 'long', year: 'numeric' },
    monthYearA11yLabel: { month: 'long', year: 'numeric' },
  },
};

@Injectable()
class GermanDateAdapter extends NativeDateAdapter {
  override format(date: Date, displayFormat: Intl.DateTimeFormatOptions): string {
    return new Intl.DateTimeFormat('de-DE', displayFormat).format(date);
  }

  override parse(value: string): Date | null {
    if (typeof value === 'string' && value.includes('.')) {
      const [day, month, year] = value.split('.').map(Number);
      if (!isNaN(day) && !isNaN(month) && !isNaN(year)) {
        return new Date(year, month - 1, day);
      }
    }
    return super.parse(value);
  }
}

@Component({
  selector: 'app-german-datepicker',
  standalone: true,
  imports: [
    ReactiveFormsModule,
    MatDatepickerModule,
    MatInputModule,
    MatFormFieldModule,
  ],
  providers: [
    { provide: DateAdapter, useClass: GermanDateAdapter },
    { provide: MAT_DATE_LOCALE, useValue: 'de-DE' },
    { provide: MAT_DATE_FORMATS, useValue: MY_DATE_FORMATS },
  ],
  template: `
    <mat-form-field appearance="outline">
      <mat-label>Datum wählen</mat-label>
      <input matInput [matDatepicker]="picker" [formControl]="dateControl" placeholder="TT.MM.JJJJ" />
      <mat-datepicker-toggle matIconSuffix [for]="picker" />
      <mat-datepicker #picker />
      @if (dateControl.hasError('matDatepickerParse')) {
        <mat-error>Ungültiges Datum</mat-error>
      }
    </mat-form-field>

    @if (dateControl.value) {
      <p>ISO-Wert: {{ dateControl.value | date:'yyyy-MM-dd' }}</p>
    }
  `,
})
export class GermanDatepickerComponent {
  dateControl = new FormControl<Date | null>(null);
}
```

## Weiterführendes

- **Luxon DateAdapter**: Nutze `@angular/material-luxon-adapter` mit `provideLuxonDateAdapter(MY_DATE_FORMATS)` für ergonomischeres Parsing/Formatting ohne nativen `Date`-Objekte.
- **Validierung**: Kombiniere `[min]` und `[max]` Inputs am DatePicker mit eigenen `Validators.required` und `matDatepickerMin`/`matDatepickerMax`-Validatoren.
- **Docs**: [Angular Material Datepicker](https://material.angular.io/components/datepicker/overview#choosing-a-date-implementation-and-date-format-settings)
