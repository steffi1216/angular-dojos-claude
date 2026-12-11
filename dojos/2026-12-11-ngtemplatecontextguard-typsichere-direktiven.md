# Angular Dojo: ngTemplateContextGuard – Typsichere strukturelle Direktiven
**Datum:** 2026-12-11
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du mit `ngTemplateContextGuard` custom strukturellen Direktiven TypeScript-Typsicherheit für Template-Variablen hinzufügst, sodass `let`-Bindings in Templates vollständig typisiert sind.

## Hintergrund & Theorie
Wenn du eine eigene strukturelle Direktive schreibst, die einen Template-Kontext bereitstellt (z.B. `*appIf="user; let u"`), kennt TypeScript den Typ von `u` standardmäßig nicht – es wird als `unknown` oder `any` behandelt. Das führt zu fehlenden Autovervollständigungs- und Typfehlern im Template.

**`ngTemplateContextGuard`** ist eine statische Methode auf der Direktiven-Klasse, die als TypeScript Type Guard fungiert. Angular verwendet sie, um während der Template-Typprüfung (`strictTemplates: true`) den Typ des Template-Kontexts zu verfeinern.

Die Methode hat diese Signatur:
```typescript
static ngTemplateContextGuard<T>(
  dir: MyDirective<T>,
  ctx: unknown
): ctx is MyContext<T> {
  return true;
}
```

Der Rückgabewert `true` ist dabei immer konstant – die eigentliche Magie liegt in der TypeScript-Typ-Annotation `ctx is MyContext<T>`. Angular's Template Compiler nutzt diese Information, um den Typ aller `let`-Variablen im Template korrekt abzuleiten.

Besonders wertvoll ist das Muster bei generischen Direktiven, z.B. `*appList="items; let item"` – hier soll `item` automatisch den Elementtyp des Arrays erhalten.

## Aufgabe
Erstelle eine generische `*appRepeat`-Direktive, die über ein Array iteriert und das aktuelle Element sowie den Index typsicher im Template bereitstellt:

```html
<div *appRepeat="products; let product; let i = index">
  {{ i }}: {{ product.name }} – {{ product.price | currency }}
</div>
```

Mit `ngTemplateContextGuard` soll `product` automatisch den Typ `Product` haben, ohne explizite Annotierung im Template.

### Schritte

1. **Interface für den Template-Kontext definieren**
   Erstelle ein Interface `RepeatContext<T>` mit `$implicit: T` (für `let product`) und `index: number` (für `let i = index`).

2. **Generische Direktive erstellen**
   Erstelle `RepeatDirective<T>` mit einem Input `appRepeat` vom Typ `T[]`. Implementiere `ngOnChanges` oder nutze einen `effect()`, um das Template für jedes Element zu rendern.

3. **`ngTemplateContextGuard` hinzufügen**
   Füge die statische Methode zur Direktive hinzu. Stelle sicher, dass die generische Typ-Variable `T` korrekt durchgereicht wird.

4. **Direktive in einer Komponente verwenden**
   Erstelle ein `Product`-Interface und teste, dass TypeScript im Template den korrekten Typ für `product.name` und `product.price` kennt – also keine `any`-Warnungen auftreten.

5. **Strict-Modus prüfen**
   Vergewissere dich, dass `strictTemplates: true` in der `tsconfig.json` aktiviert ist, damit der Guard tatsächlich greift.

## Hints

<details>
<summary>Hint 1 – Template-Kontext Interface</summary>

```typescript
export interface RepeatContext<T> {
  $implicit: T;   // wird an `let product` gebunden
  index: number;  // wird an `let i = index` gebunden
}
```

`$implicit` ist der Spezialname für die Default-Bindung (`let variable`).
</details>

<details>
<summary>Hint 2 – Direktiven-Grundstruktur mit ngTemplateContextGuard</summary>

```typescript
@Directive({
  selector: '[appRepeat]',
  standalone: true,
})
export class RepeatDirective<T> implements OnChanges {
  private vcr = inject(ViewContainerRef);
  private tpl = inject(TemplateRef<RepeatContext<T>>);

  @Input() appRepeat: T[] = [];

  static ngTemplateContextGuard<T>(
    _dir: RepeatDirective<T>,
    ctx: unknown
  ): ctx is RepeatContext<T> {
    return true;
  }

  ngOnChanges(): void {
    this.vcr.clear();
    this.appRepeat.forEach((item, i) => {
      this.vcr.createEmbeddedView(this.tpl, {
        $implicit: item,
        index: i,
      });
    });
  }
}
```
</details>

<details>
<summary>Hint 3 – Direktive typsicher verwenden</summary>

```typescript
interface Product {
  name: string;
  price: number;
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RepeatDirective, CurrencyPipe],
  template: `
    <div *appRepeat="products; let p; let i = index">
      {{ i + 1 }}. {{ p.name }} – {{ p.price | currency:'EUR' }}
    </div>
  `,
})
export class AppComponent {
  products: Product[] = [
    { name: 'Tastatur', price: 49.99 },
    { name: 'Maus', price: 29.99 },
  ];
}
```

Mit `strictTemplates: true` und dem Guard kennt TypeScript den Typ von `p` als `Product`.
</details>

## Beispiellösung

```typescript
// repeat.directive.ts
import { Directive, Input, OnChanges, TemplateRef, ViewContainerRef, inject } from '@angular/core';

export interface RepeatContext<T> {
  $implicit: T;
  index: number;
}

@Directive({
  selector: '[appRepeat]',
  standalone: true,
})
export class RepeatDirective<T> implements OnChanges {
  private vcr = inject(ViewContainerRef);
  private tpl = inject(TemplateRef<RepeatContext<T>>);

  @Input() appRepeat: T[] = [];

  // Typsicherheit: Angular leitet aus dieser Methode ab, welchen Typ
  // Template-Variablen in `let`-Bindings haben werden.
  static ngTemplateContextGuard<T>(
    _dir: RepeatDirective<T>,
    ctx: unknown
  ): ctx is RepeatContext<T> {
    return true;
  }

  ngOnChanges(): void {
    this.vcr.clear();
    this.appRepeat.forEach((item, index) => {
      this.vcr.createEmbeddedView(this.tpl, { $implicit: item, index });
    });
  }
}

// app.component.ts
import { Component } from '@angular/core';
import { CurrencyPipe } from '@angular/common';
import { RepeatDirective } from './repeat.directive';

interface Product {
  name: string;
  price: number;
}

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RepeatDirective, CurrencyPipe],
  template: `
    <ul>
      <li *appRepeat="products; let p; let i = index">
        {{ i + 1 }}. {{ p.name }} – {{ p.price | currency:'EUR' }}
      </li>
    </ul>
  `,
})
export class AppComponent {
  products: Product[] = [
    { name: 'Tastatur', price: 49.99 },
    { name: 'Maus', price: 29.99 },
    { name: 'Monitor', price: 299.00 },
  ];
}
```

**Erweiterung: mit Signal-Input (Angular 17+)**
```typescript
@Directive({ selector: '[appRepeat]', standalone: true })
export class RepeatDirective<T> implements OnChanges {
  private vcr = inject(ViewContainerRef);
  private tpl = inject(TemplateRef<RepeatContext<T>>);

  appRepeat = input<T[]>([]);

  static ngTemplateContextGuard<T>(
    _dir: RepeatDirective<T>,
    ctx: unknown
  ): ctx is RepeatContext<T> {
    return true;
  }

  constructor() {
    effect(() => {
      this.vcr.clear();
      this.appRepeat().forEach((item, index) => {
        this.vcr.createEmbeddedView(this.tpl, { $implicit: item, index });
      });
    });
  }
}
```

## Weiterführendes
- **Mehrere Guard-Typen kombinieren**: Eine Direktive kann mehrere Template-Outlet-Variablen wie `appRepeatEmpty` für einen Fallback-Template-Block bereitstellen – nützlich für `*appRepeat="items; empty: emptyTpl"`.
- **Angular-Quelle studieren**: Angulars eigene `NgIf`- und `NgFor`-Direktiven verwenden ebenfalls `ngTemplateContextGuard` – es lohnt sich, deren Implementierung im Angular-Repository zu lesen.
- **`strictTemplates`**: Ohne dieses Flag in der `tsconfig.json` greift der Guard nicht. Es empfiehlt sich, `"strictTemplates": true` in jedem Angular-Projekt zu aktivieren.
