# Angular Dojo: CDK TextFieldModule – Autosize & AutofillMonitor
**Datum:** 2026-12-17
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du mit dem Angular CDK `TextFieldModule` Textareas automatisch in ihrer Höhe anpassen und Browser-Autofill-Events in Reactive Forms zuverlässig erkennen kannst.

## Hintergrund & Theorie
Das Angular CDK enthält ein oft übersehenes Modul: `@angular/cdk/text-field`. Es bietet zwei leistungsstarke Tools:

**`CdkTextareaAutosize`** – Eine Direktive, die eine `<textarea>` automatisch in der Höhe wachsen und schrumpfen lässt. Sie reagiert auf Nutzereingaben, programmatische Änderungen (`resizeToFitContent()`) und Schriftgrößenänderungen. Die Optionen `cdkAutosizeMinRows` und `cdkAutosizeMaxRows` begrenzen die Höhe.

**`AutofillMonitor`** – Ein Service, der mit dem `AnimationEvent` Browser-Trick zuverlässig erkennt, wenn der Browser ein Formularfeld autofüllt. Normale Angular-Events feuern dabei oft nicht. Der `AutofillMonitor` beobachtet CSS-Animationen, die Browser beim Autofill triggern, und emittiert entsprechende Events. Wichtig: Du musst den Monitor manuell stoppen (`stopMonitoring()`), um Memory Leaks zu vermeiden.

Beide APIs sind in Angular Material's `mat-form-field` intern genutzt, aber vollständig eigenständig verwendbar – ganz ohne Material.

## Aufgabe
Erstelle ein Standalone-Formular mit zwei Feldern:
1. Eine **Textarea** mit automatischer Höhenanpassung (min. 2 Zeilen, max. 6 Zeilen)
2. Ein **Email-Input**, der Browser-Autofill erkennt und visuell hervorhebt

### Schritte
1. Importiere `TextFieldModule` aus `@angular/cdk/text-field` und binde `ReactiveFormsModule` ein.
2. Füge der Textarea die `cdkTextareaAutosize`-Direktive mit `cdkAutosizeMinRows="2"` und `cdkAutosizeMaxRows="6"` hinzu und verknüpfe sie mit einem `FormControl`.
3. Erhalte eine Template-Referenz auf die Direktive (`#autosize="cdkTextareaAutosize"`) und rufe in `ngAfterViewInit` einmalig `autosize.resizeToFitContent(true)` auf.
4. Injiziere den `AutofillMonitor` und starte in `ngAfterViewInit` das Monitoring auf dem Email-Input-Element via `ElementRef` oder `@ViewChild`.
5. Abonniere das Observable und setze ein Signal `isAutofilled` auf `true`/`false` je nach `event.isAutofilled`.
6. Hebe das Email-Feld mit einer CSS-Klasse hervor, wenn `isAutofilled()` true ist.
7. Rufe `autofillMonitor.stopMonitoring(emailInputEl)` im `ngOnDestroy` auf.

## Hints
<details>
<summary>Hint 1 – Autosize triggern bei programmatischen Änderungen</summary>

Wenn du den `FormControl`-Wert programmatisch setzt (`control.setValue(...)`), wird die Direktive das nicht automatisch bemerken. Rufe in diesem Fall `autosize.resizeToFitContent(true)` manuell auf – das `true` erzwingt ein Reset auf die Mindesthöhe vor der Neuberechnung.

```typescript
this.messageControl.setValue('Langer Text...');
this.autosize.resizeToFitContent(true);
```
</details>

<details>
<summary>Hint 2 – AutofillMonitor korrekt einrichten</summary>

```typescript
// Inject
private autofillMonitor = inject(AutofillMonitor);
@ViewChild('emailInput') emailInputRef!: ElementRef<HTMLInputElement>;

ngAfterViewInit() {
  this.autofillMonitor
    .monitor(this.emailInputRef)
    .subscribe(event => {
      this.isAutofilled.set(event.isAutofilled);
    });
}

ngOnDestroy() {
  this.autofillMonitor.stopMonitoring(this.emailInputRef);
}
```
</details>

## Beispiellösung

```typescript
import { Component, ViewChild, ElementRef, signal, inject, AfterViewInit, OnDestroy } from '@angular/core';
import { ReactiveFormsModule, FormControl } from '@angular/forms';
import { TextFieldModule, CdkTextareaAutosize, AutofillMonitor } from '@angular/cdk/text-field';

@Component({
  selector: 'app-contact-form',
  standalone: true,
  imports: [ReactiveFormsModule, TextFieldModule],
  template: `
    <form>
      <div>
        <label for="email">E-Mail</label>
        <input
          #emailInput
          id="email"
          type="email"
          [formControl]="emailControl"
          [class.autofilled]="isAutofilled()"
        />
        @if (isAutofilled()) {
          <span class="hint">Automatisch ausgefüllt</span>
        }
      </div>

      <div>
        <label for="message">Nachricht</label>
        <textarea
          #autosize="cdkTextareaAutosize"
          cdkTextareaAutosize
          cdkAutosizeMinRows="2"
          cdkAutosizeMaxRows="6"
          id="message"
          [formControl]="messageControl"
        ></textarea>
      </div>

      <button type="button" (click)="fillLongText()">Langen Text einfügen</button>
    </form>
  `,
  styles: [`
    .autofilled { background: #fffde7; border-color: #f9a825; }
    .hint { color: #f9a825; font-size: 0.75rem; }
    textarea { resize: none; width: 100%; }
  `]
})
export class ContactFormComponent implements AfterViewInit, OnDestroy {
  emailControl = new FormControl('');
  messageControl = new FormControl('');
  isAutofilled = signal(false);

  @ViewChild('emailInput') emailInputRef!: ElementRef<HTMLInputElement>;
  @ViewChild('autosize') autosize!: CdkTextareaAutosize;

  private autofillMonitor = inject(AutofillMonitor);

  ngAfterViewInit() {
    // Autofill-Erkennung starten
    this.autofillMonitor
      .monitor(this.emailInputRef)
      .subscribe(event => this.isAutofilled.set(event.isAutofilled));

    // Initiale Höhe korrekt berechnen
    this.autosize.resizeToFitContent(true);
  }

  ngOnDestroy() {
    this.autofillMonitor.stopMonitoring(this.emailInputRef);
  }

  fillLongText() {
    this.messageControl.setValue(
      'Zeile 1\nZeile 2\nZeile 3\nZeile 4\nZeile 5\nZeile 6\nZeile 7'
    );
    // Manuell neu berechnen, da setValue keinen Input-Event feuert
    this.autosize.resizeToFitContent(true);
  }
}
```

## Weiterführendes
- Die `AutofillMonitor`-Technik basiert auf dem CSS-Animation-Trick: Browser triggern beim Autofill die `:-webkit-autofill` Pseudo-Klasse. Das CDK nutzt eine CSS-Animation darauf, um einen `animationstart`-Event zu erhalten – eine elegante Lösung für ein langjähriges Webproblem. Mehr dazu: [CSS Tricks – Detecting Autofill](https://css-tricks.com/snippets/css/change-autocomplete-styles-webkit-browsers/)
- Für SSR (Angular Universal / Hybrid Rendering): Die `AutofillMonitor`-Implementation prüft intern, ob sie in einer Browser-Umgebung läuft – sie ist SSR-safe, solange kein `stopMonitoring` auf ein nicht-existierendes Element aufgerufen wird.
- Kombiniere `CdkTextareaAutosize` mit `takeUntilDestroyed()` aus `@angular/core/rxjs-interop` statt `ngOnDestroy`, um den Code zu vereinfachen.
