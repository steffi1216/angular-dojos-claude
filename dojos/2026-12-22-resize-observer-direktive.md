# Angular Dojo: ResizeObserver-Direktive mit Signals & `NgZone`
**Datum:** 2026-12-22
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du kapselst die native `ResizeObserver`-API in einer wiederverwendbaren Directive, die Größenänderungen als Signal und als `output()` bereitstellt – zone-effizient und mit sauberem Cleanup.

## Hintergrund & Theorie
Media Queries und `BreakpointObserver` reagieren auf den **Viewport**, nicht auf die Größe einer **einzelnen Komponente**. Der native `ResizeObserver` meldet Größenänderungen eines konkreten Elements (Container Queries per JS, Charts, Tabellen, Virtual Scroll).

Wichtige Punkte:
- Der Callback läuft außerhalb des Angular-Lifecycles; bei vielen Events lohnt es sich, den Observer mit `NgZone.runOutsideAngular` zu erstellen und nur bei Bedarf in die Zone zurückzukehren (in zoneless Apps entfällt das, Signals genügen).
- `entry.contentBoxSize` ist präziser als `contentRect`, wird aber als Array geliefert.
- Aufräumen via `DestroyRef.onDestroy` → `observer.disconnect()`.
- SSR: `ResizeObserver` existiert auf dem Server nicht → mit `isPlatformBrowser` bzw. `afterNextRender` schützen.
- Vorsicht vor Endlosschleifen ("ResizeObserver loop completed with undelivered notifications"), wenn der Callback selbst die Größe ändert.

## Aufgabe
Baue eine `appResizeObserver`-Directive (`exportAs: 'appResize'`), die `width`/`height` als Signals exponiert, ein gedrosseltes `resized`-Output liefert und in einer Demo-Komponente zwischen "compact" und "wide" Layout umschaltet.

### Schritte
1. Erstelle eine standalone Directive mit Selector `[appResizeObserver]`, injiziere `ElementRef`, `NgZone`, `DestroyRef`, `PLATFORM_ID`.
2. Lege `size = signal({ width: 0, height: 0 })` plus `width`/`height` als `computed` an.
3. Erzeuge den Observer in `afterNextRender` (nur Browser), außerhalb der Zone.
4. Setze das Signal im Callback; emittiere `resized` nur, wenn sich die gerundete Größe ändert.
5. Räume mit `DestroyRef` auf.
6. Nutze die Directive in einer Komponente: `compact = computed(() => size().width < 400)`.

## Hints
<details>
<summary>Hint 1</summary>

`afterNextRender(() => { ... })` läuft nur im Browser – ein separater Plattform-Check ist dann nicht nötig. Der Injection Context ist im Konstruktor gegeben.
</details>
<details>
<summary>Hint 2</summary>

Signals dürfen auch außerhalb der Zone gesetzt werden; mit Signals + OnPush wird die View trotzdem aktualisiert. Für das `output()` kannst du `ngZone.run(() => this.resized.emit(...))` nutzen.
</details>
<details>
<summary>Hint 3</summary>

Verwende `entry.contentRect` für Einfachheit, und vergleiche `Math.round(width)` mit dem vorherigen Wert, um unnötige Emissions zu vermeiden.
</details>

## Beispiellösung
```typescript
import {
  afterNextRender, ChangeDetectionStrategy, Component, computed, DestroyRef,
  Directive, ElementRef, inject, NgZone, output, signal, viewChild,
} from '@angular/core';

@Directive({
  selector: '[appResizeObserver]',
  exportAs: 'appResize',
})
export class ResizeObserverDirective {
  private readonly el = inject<ElementRef<HTMLElement>>(ElementRef);
  private readonly zone = inject(NgZone);
  private readonly destroyRef = inject(DestroyRef);

  readonly size = signal({ width: 0, height: 0 });
  readonly width = computed(() => this.size().width);
  readonly height = computed(() => this.size().height);
  readonly resized = output<{ width: number; height: number }>();

  constructor() {
    afterNextRender(() => {
      const observer = this.zone.runOutsideAngular(
        () =>
          new ResizeObserver(([entry]) => {
            const width = Math.round(entry.contentRect.width);
            const height = Math.round(entry.contentRect.height);
            const prev = this.size();
            if (prev.width === width && prev.height === height) return;

            this.size.set({ width, height });
            this.zone.run(() => this.resized.emit({ width, height }));
          }),
      );
      observer.observe(this.el.nativeElement);
      this.destroyRef.onDestroy(() => observer.disconnect());
    });
  }
}

@Component({
  selector: 'app-panel',
  imports: [ResizeObserverDirective],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <section appResizeObserver #r="appResize" [class.compact]="compact()">
      <p>{{ r.width() }} × {{ r.height() }} px</p>
      <p>Layout: {{ compact() ? 'compact' : 'wide' }}</p>
    </section>
  `,
  styles: `section { resize: horizontal; overflow: auto; border: 1px solid #888; padding: 1rem; }`,
})
export class PanelComponent {
  // Template-Referenz nicht in der Klasse verfügbar -> alternativ viewChild nutzen:
  private readonly observer = viewChild.required(ResizeObserverDirective);
  protected readonly compact = computed(() => this.observer().width() < 400);
}
```

## Weiterführendes
- MDN: `ResizeObserver` und `ResizeObserverEntry.contentBoxSize`
- Vergleich mit CSS Container Queries (`container-type: inline-size`) – oft ist CSS die bessere Wahl, JS nur wenn Logik nötig ist.
- Dojo 2026-12-18 (CDK `ContentObserver`) und 2026-09-01 (`BreakpointObserver`) als Ergänzung.
