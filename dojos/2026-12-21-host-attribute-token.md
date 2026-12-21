# Angular Dojo: HostAttributeToken – statische Host-Attribute per `inject()` lesen
**Datum:** 2026-12-21
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du mit `HostAttributeToken` statische HTML-Attribute eines Host-Elements typsicher per `inject()` ausliest – und wann das besser ist als `input()`.

## Hintergrund & Theorie
Das alte `@Attribute('type')`-Decorator-Pattern hat ein funktionales Gegenstück: `inject(new HostAttributeToken('type'))` (ab Angular 16.1). Der Wert wird **einmalig bei der Instanziierung** als `string` gelesen, ist **nicht reaktiv** und löst **keine Change Detection** aus.

Vorteile gegenüber `input()`:
- Kein Signal, kein Binding-Overhead – ideal für Konfiguration, die sich nie ändert (z. B. `variant="primary"`).
- Funktioniert in Directives und Services, die im Element-Injector leben (auch in `hostDirectives`).
- Mit `{ optional: true }` erhältst du `null`, wenn das Attribut fehlt; ohne `optional` wirft Angular einen `NullInjectorError`.

Nachteile: Es sind nur Strings möglich, Property-Bindings (`[variant]="x"`) werden **nicht** gesehen – nur statische Attribute im Template. Typ-Prüfung im Template gibt es daher nicht.

Typische Einsatzfälle: `type`, `role`, `size`, `tabindex`-Defaults, Wrapper um native Elemente (`<button appBtn variant="danger">`).

## Aufgabe
Baue eine `appButton`-Attribut-Direktive, die `variant` und `size` aus statischen Host-Attributen liest, validiert, Defaults setzt und CSS-Klassen bindet.

### Schritte
1. Erstelle eine standalone Directive mit Selector `button[appButton]`.
2. Lies `variant` (`primary | secondary | danger`, Default `primary`) und `size` (`sm | md | lg`, Default `md`) via `inject(new HostAttributeToken(...), { optional: true })`.
3. Schreibe eine generische Helper-Funktion `injectAttribute<T extends string>(name, allowed, fallback)`, die den Wert validiert und bei ungültigem Wert im Dev-Mode (`isDevMode()`) eine Warnung loggt.
4. Binde das Ergebnis per `host: { '[class]': 'classes' }` als CSS-Klassen.
5. Nutze die Direktive in einer Test-Komponente mit `<button appButton variant="danger" size="lg">` und schreibe einen Test, der die Klassen prüft.

## Hints
<details>
<summary>Hint 1</summary>

`inject()` darf nur im Injection Context laufen – Feld-Initializer der Klasse oder Konstruktor. Der Helper `injectAttribute` ist deshalb eine "inject-Funktion" (Namenskonvention `injectXyz`).
</details>
<details>
<summary>Hint 2</summary>

Mit `{ optional: true }` ist der Rückgabetyp `string | null`. Prüfe mit `allowed.includes(raw as T)` und falle sonst auf `fallback` zurück.
</details>
<details>
<summary>Hint 3</summary>

Ein dynamisches Binding `[attr.variant]="x"` oder `[variant]="x"` wird **nicht** gelesen. Dafür bräuchtest du `input()`.
</details>

## Beispiellösung
```typescript
import { Component, Directive, HostAttributeToken, inject, isDevMode } from '@angular/core';
import { TestBed } from '@angular/core/testing';

function injectAttribute<T extends string>(
  name: string,
  allowed: readonly T[],
  fallback: T,
): T {
  const raw = inject(new HostAttributeToken(name), { optional: true });
  if (raw === null) return fallback;
  if ((allowed as readonly string[]).includes(raw)) return raw as T;
  if (isDevMode()) {
    console.warn(`[appButton] Ungültiger Wert "${raw}" für "${name}". Erlaubt: ${allowed.join(', ')}`);
  }
  return fallback;
}

const VARIANTS = ['primary', 'secondary', 'danger'] as const;
const SIZES = ['sm', 'md', 'lg'] as const;

@Directive({
  selector: 'button[appButton]',
  host: { '[class]': 'classes' },
})
export class ButtonDirective {
  readonly variant = injectAttribute('variant', VARIANTS, 'primary');
  readonly size = injectAttribute('size', SIZES, 'md');

  protected readonly classes = `btn btn-${this.variant} btn-${this.size}`;
}

@Component({
  selector: 'app-host',
  imports: [ButtonDirective],
  template: `
    <button appButton variant="danger" size="lg">Löschen</button>
    <button appButton>Default</button>
    <button appButton variant="nope">Fallback</button>
  `,
})
class HostComponent {}

describe('ButtonDirective', () => {
  it('liest Attribute und setzt Defaults', () => {
    const fixture = TestBed.createComponent(HostComponent);
    fixture.detectChanges();
    const buttons: HTMLButtonElement[] = Array.from(
      fixture.nativeElement.querySelectorAll('button'),
    );
    expect(buttons[0].className).toBe('btn btn-danger btn-lg');
    expect(buttons[1].className).toBe('btn btn-primary btn-md');
    expect(buttons[2].className).toBe('btn btn-primary btn-md');
  });
});
```

## Weiterführendes
- Angular Docs: "Injecting attributes" / `HostAttributeToken` API-Referenz
- Vergleiche mit `input()` + `booleanAttribute`/`numberAttribute` Transforms, wenn du Reaktivität oder Nicht-String-Typen brauchst.
