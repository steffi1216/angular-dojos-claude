# Angular Dojo: `forwardRef` und zirkuläre Abhängigkeiten in DI
**Datum:** 2026-12-07
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Verstehe, wann und warum `forwardRef` in Angular notwendig ist, und lerne die drei häufigsten Anwendungsfälle: `NG_VALUE_ACCESSOR`, selbst-referenzierende Komponenten (Baumstrukturen) und zirkuläre Service-Abhängigkeiten.

## Hintergrund & Theorie

JavaScript wertet Klassen-Deklarationen sequenziell aus. Wenn Klasse A auf Klasse B referenziert, die weiter unten im Code (oder in einem anderen Modul mit zirkulärem Import) definiert ist, ist `B` im Moment der Auswertung noch `undefined`. Angulars DI-System registriert Provider bei der Modulinitialisierung – zu diesem Zeitpunkt können Klassen noch nicht vollständig initialisiert sein.

`forwardRef(() => MyClass)` löst das Problem durch eine **Lazy Evaluation**: Statt die Klasse sofort aufzulösen, wird eine Funktion übergeben, die Angular später – wenn alle Klassen initialisiert sind – ausführt.

**Typische Anwendungsfälle:**
1. **`NG_VALUE_ACCESSOR`**: Die Klasse selbst referenziert sich in ihrem `providers`-Array – zum Zeitpunkt der Deklaration ist sie noch nicht vollständig definiert.
2. **Baumstrukturen**: Eine `TreeNodeComponent` stellt sich als Parent bereit (`provide: TreeNodeComponent`) und ihre Kind-Nodes injizieren `TreeNodeComponent` über `@Optional() @SkipSelf()`.
3. **Zirkuläre Services**: `ServiceA` injiziert `ServiceB`, `ServiceB` injiziert `ServiceA`. Angular wirft sonst einen Fehler zur Laufzeit.

```typescript
// Ohne forwardRef – RuntimeError: Class not yet defined
providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: MyInput }]

// Mit forwardRef – korrekt
providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => MyInput) }]
```

## Aufgabe

Baue eine **rekursive `TreeNodeComponent`**, die einen verschachtelten Baum rendert. Jeder Knoten stellt sich selbst als `TREE_NODE_COMPONENT` bereit, und Kind-Knoten injizieren den Parent, um ihren Tiefenlevel zu berechnen.

Zusätzlich implementiere eine `NG_VALUE_ACCESSOR`-CVA-Komponente (`RatingInputComponent`), die `forwardRef` korrekt einsetzt.

### Schritte

1. **Injection-Token definieren**
   Erstelle ein `InjectionToken<TreeNodeComponent>` namens `TREE_NODE_TOKEN` in `tree-node.token.ts`.

2. **`TreeNodeComponent` implementieren**
   - Standalone-Komponente mit `@Input() node: TreeNode` (Datenmodell: `{ label: string, children?: TreeNode[] }`)
   - Stellt sich via `providers: [{ provide: TREE_NODE_TOKEN, useExisting: forwardRef(() => TreeNodeComponent) }]` bereit
   - Injiziert `@Optional() @SkipSelf()` den `TREE_NODE_TOKEN` als Parent
   - Berechnet `depth = parentNode ? parentNode.depth + 1 : 0` als `computed()`-Signal
   - Rendert den `label` mit Einrückung (`padding-left: depth * 16px`) und rekursiv `<app-tree-node>` für jedes Kind

3. **`RatingInputComponent` (ControlValueAccessor)**
   - Standalone-Komponente mit 5 klickbaren Sternen (1–5)
   - Implementiert `ControlValueAccessor`
   - Registriert sich korrekt mit `forwardRef`:
     ```typescript
     providers: [{
       provide: NG_VALUE_ACCESSOR,
       useExisting: forwardRef(() => RatingInputComponent),
       multi: true
     }]
     ```
   - Verwaltet den ausgewählten Wert als `Signal<number>`

4. **Demo in `AppComponent`**
   - Rendere einen Baum mit mindestens 3 Ebenen
   - Binde `RatingInputComponent` in ein `ReactiveForm` ein und zeige den aktuellen Wert an

## Hints

<details>
<summary>Hint 1 – Tiefe berechnen ohne `depth`-Property am Parent</summary>

Statt eine `depth`-Property am Parent zu lesen, kannst du den Parent selbst injizieren und dessen eigene `depth` lesen. Der Key ist `@SkipSelf()`, damit die Komponente nicht sich selbst injiziert:

```typescript
private parentNode = inject(TREE_NODE_TOKEN, {
  optional: true,
  skipSelf: true,
});

depth = computed(() => (this.parentNode ? this.parentNode.depth() + 1 : 0));
```

Damit `depth` ein Signal ist, musst du `depth` im Parent ebenfalls als Signal definieren.

</details>

<details>
<summary>Hint 2 – Selbst-Referenz im providers-Array</summary>

Das `providers`-Array wird ausgewertet, bevor die Klasse vollständig deklariert ist. Daher muss `useExisting` immer mit `forwardRef` gewrapped werden, wenn du auf die eigene Klasse zeigst:

```typescript
@Component({
  providers: [
    {
      provide: TREE_NODE_TOKEN,
      useExisting: forwardRef(() => TreeNodeComponent),
    },
  ],
})
export class TreeNodeComponent { ... }
```

Ohne `forwardRef` ist `TreeNodeComponent` im Moment der Auswertung von `providers` noch `undefined`.

</details>

<details>
<summary>Hint 3 – CVA mit Signals verbinden</summary>

```typescript
value = signal(0);
onChange: (v: number) => void = () => {};
onTouched: () => void = () => {};

writeValue(val: number) {
  this.value.set(val ?? 0);
}
registerOnChange(fn: (v: number) => void) {
  this.onChange = fn;
}
registerOnTouched(fn: () => void) {
  this.onTouched = fn;
}
select(star: number) {
  this.value.set(star);
  this.onChange(star);
  this.onTouched();
}
```

</details>

## Beispiellösung

```typescript
// tree-node.token.ts
import { InjectionToken } from '@angular/core';
import type { TreeNodeComponent } from './tree-node.component';

export const TREE_NODE_TOKEN = new InjectionToken<TreeNodeComponent>('TreeNodeComponent');
```

```typescript
// tree-node.component.ts
import {
  Component, Input, inject, computed, forwardRef, Optional, SkipSelf
} from '@angular/core';
import { CommonModule } from '@angular/common';
import { TREE_NODE_TOKEN } from './tree-node.token';

export interface TreeNode {
  label: string;
  children?: TreeNode[];
}

@Component({
  selector: 'app-tree-node',
  standalone: true,
  imports: [CommonModule],
  providers: [
    {
      provide: TREE_NODE_TOKEN,
      useExisting: forwardRef(() => TreeNodeComponent),
    },
  ],
  template: `
    <div [style.paddingLeft.px]="depth() * 16">
      <span>{{ node.label }} <small>(Ebene {{ depth() }})</small></span>
    </div>
    @for (child of node.children ?? []; track child.label) {
      <app-tree-node [node]="child" />
    }
  `,
})
export class TreeNodeComponent {
  @Input({ required: true }) node!: TreeNode;

  private parentNode = inject(TREE_NODE_TOKEN, { optional: true, skipSelf: true });

  depth = computed(() => (this.parentNode ? this.parentNode.depth() + 1 : 0));
}
```

```typescript
// rating-input.component.ts
import {
  Component, forwardRef, signal
} from '@angular/core';
import { ControlValueAccessor, NG_VALUE_ACCESSOR } from '@angular/forms';

@Component({
  selector: 'app-rating-input',
  standalone: true,
  providers: [
    {
      provide: NG_VALUE_ACCESSOR,
      useExisting: forwardRef(() => RatingInputComponent),
      multi: true,
    },
  ],
  template: `
    <span
      *ngFor="let star of stars"
      (click)="select(star)"
      [style.cursor]="'pointer'"
      [style.color]="star <= value() ? 'gold' : 'gray'"
    >★</span>
  `,
})
export class RatingInputComponent implements ControlValueAccessor {
  stars = [1, 2, 3, 4, 5];
  value = signal(0);

  private onChange: (v: number) => void = () => {};
  private onTouched: () => void = () => {};

  writeValue(val: number) { this.value.set(val ?? 0); }
  registerOnChange(fn: (v: number) => void) { this.onChange = fn; }
  registerOnTouched(fn: () => void) { this.onTouched = fn; }

  select(star: number) {
    this.value.set(star);
    this.onChange(star);
    this.onTouched();
  }
}
```

```typescript
// app.component.ts
import { Component } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { TreeNodeComponent, TreeNode } from './tree-node.component';
import { RatingInputComponent } from './rating-input.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [TreeNodeComponent, RatingInputComponent, ReactiveFormsModule],
  template: `
    <h2>Baum-Struktur</h2>
    <app-tree-node [node]="tree" />

    <h2>Rating (CVA)</h2>
    <app-rating-input [formControl]="ratingCtrl" />
    <p>Wert: {{ ratingCtrl.value }}</p>
  `,
})
export class AppComponent {
  tree: TreeNode = {
    label: 'Root',
    children: [
      { label: 'Kind A', children: [{ label: 'Enkel A1' }, { label: 'Enkel A2' }] },
      { label: 'Kind B', children: [{ label: 'Enkel B1' }] },
    ],
  };

  ratingCtrl = new FormControl(3);
}
```

## Weiterführendes

- Lies die Angular-Doku zu [`forwardRef`](https://angular.dev/api/core/forwardRef) und verstehe, dass es in modernem Angular (Ivy) oft nur noch für Self-Reference in `providers` nötig ist – zirkuläre Imports zwischen Modulen löst TypeScript seit ES2015 automatisch durch Modul-Memoization.
- Erkunde `@Self()`, `@SkipSelf()`, `@Optional()` und `@Host()` als Dekoratoren sowie deren Äquivalente mit `inject({ self, skipSelf, optional, host })` und baue ein mentales Modell, wie Angular den DI-Baum traversiert.
- Überlege bei zirkulären Services, ob eine Neustrukturierung (Extrahieren eines dritten Services) sauberer ist als `forwardRef` – zirkuläre Abhängigkeiten sind oft ein Designgeruch.
