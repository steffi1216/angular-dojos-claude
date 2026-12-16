# Angular Dojo: CDK ScrollDispatcher & ViewportRuler
**Datum:** 2026-12-16
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Lerne, wie `ScrollDispatcher` und `ViewportRuler` aus `@angular/cdk/scrolling` genutzt werden, um Scroll-Events global zu bündeln und viewport-basierte Berechnungen (z. B. für Sticky-Header oder Infinite Scrolling) zuverlässig umzusetzen.

## Hintergrund & Theorie

Das Angular CDK enthält neben `VirtualScrollViewport` auch zwei niederschwellige Services:

**`ScrollDispatcher`** registriert alle scrollbaren Container in der App und stellt einen globalen Observable-Stream bereit. Statt `fromEvent(window, 'scroll')` zu verwenden (was Zone-Probleme und Performance-Kosten erzeugt), abonniert man `scrollDispatcher.scrolled(auditTime)` – dieser Stream feuert nur einmal pro Animationsframe und enthält den `CdkScrollable` der gerade gescrollt hat (oder `undefined` für das Window).

**`ViewportRuler`** liefert die aktuelle Viewport-Größe (`getViewportSize()`) sowie die Scroll-Position des Window (`getViewportScrollPosition()`). Es cached die Werte und aktualisiert sie per `change(throttle)` Observable – ideal für responsive Berechnungen.

Beide Services werden automatisch bereitgestellt, sobald `ScrollingModule` (oder `CdkScrollableModule`) importiert ist. In Standalone-Apps genügt `importProvidersFrom(ScrollingModule)` bzw. das direkte Importieren der CDK-Direktive.

**Typische Anwendungsfälle:**
- Sticky-Header mit Shadow beim Scrollen
- "Back to top"-Button erst nach 300 px einblenden
- Infinite Scroll ohne externe Library
- Position-Berechnungen für Overlays relativ zum Viewport

## Aufgabe

Erstelle eine Standalone-Component `ScrollAwareHeaderComponent`, die:
1. Einen Header rendert, der nach unten scrollt und dabei einen Box-Shadow bekommt (wenn `scrollY > 0`).
2. Einen "Nach oben"-Button anzeigt, sobald der Nutzer mehr als 200 px gescrollt hat.
3. Beim Klick auf den Button sanft nach oben scrollt.
4. Alle Scroll-Berechnungen über `ScrollDispatcher` und `ViewportRuler` abwickelt – **kein** direktes `window.addEventListener`.

### Schritte

1. Erstelle `ScrollAwareHeaderComponent` als Standalone-Component. Inject `ScrollDispatcher`, `ViewportRuler` und `NgZone`.
2. Abonniere in `ngOnInit` den `scrollDispatcher.scrolled(100)` Stream (100 ms Audit-Time). Nutze `takeUntilDestroyed(this.destroyRef)` für das Cleanup.
3. Im Stream-Callback: lies `viewportRuler.getViewportScrollPosition().top` aus und setze zwei Signals: `hasShadow` (boolean) und `showBackToTop` (boolean).
4. Binde `hasShadow` im Template via `[class.shadow]` an den Header-Container.
5. Zeige den "Nach oben"-Button conditionally mit `@if (showBackToTop())`.
6. Implementiere `scrollToTop()` mit `window.scrollTo({ top: 0, behavior: 'smooth' })` – laufe dabei **außerhalb der Angular-Zone** via `ngZone.runOutsideAngular(...)`.
7. Teste das Verhalten manuell in einem Demo-Template mit ausreichend langen Inhalten.

## Hints

<details>
<summary>Hint 1 – Stream außerhalb der Zone</summary>

`ScrollDispatcher.scrolled()` feuert bereits außerhalb der Angular-Zone. Um unnötige Change-Detection zu vermeiden, starte den Scroll-Subscribe in `ngZone.runOutsideAngular(...)` und rufe `ngZone.run(...)` nur auf, wenn du tatsächlich Signal-Werte änderst:

```typescript
this.ngZone.runOutsideAngular(() => {
  this.scrollDispatcher.scrolled(100).pipe(
    takeUntilDestroyed(this.destroyRef)
  ).subscribe(() => {
    const top = this.viewportRuler.getViewportScrollPosition().top;
    this.ngZone.run(() => {
      this.hasShadow.set(top > 0);
      this.showBackToTop.set(top > 200);
    });
  });
});
```

Bei Zoneless Angular entfällt `ngZone.run()` komplett.

</details>

<details>
<summary>Hint 2 – ViewportRuler change()-Observable</summary>

Für Reaktionen auf Viewport-Größenänderungen (Responsive-Layout) bietet `ViewportRuler` ein `change()`-Observable:

```typescript
this.viewportRuler.change(150).pipe(
  takeUntilDestroyed(this.destroyRef)
).subscribe(() => {
  const { width } = this.viewportRuler.getViewportSize();
  this.isMobile.set(width < 768);
});
```

Das ist performanter als `fromEvent(window, 'resize')` weil CDK intern debounced und den Wert cached.

</details>

## Beispiellösung

```typescript
import {
  Component, signal, inject, DestroyRef, NgZone, OnInit
} from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { ScrollDispatcher, ViewportRuler } from '@angular/cdk/scrolling';

@Component({
  selector: 'app-scroll-aware-header',
  standalone: true,
  template: `
    <header [class.shadow]="hasShadow()">
      <span>Meine App</span>
    </header>

    @if (showBackToTop()) {
      <button class="back-to-top" (click)="scrollToTop()">↑ Nach oben</button>
    }
  `,
  styles: [`
    header {
      position: sticky;
      top: 0;
      background: white;
      padding: 1rem;
      transition: box-shadow 0.2s;
      z-index: 100;
    }
    header.shadow { box-shadow: 0 2px 8px rgba(0,0,0,.2); }
    .back-to-top {
      position: fixed;
      bottom: 2rem;
      right: 2rem;
      padding: .75rem 1rem;
      border-radius: 50%;
      cursor: pointer;
    }
  `]
})
export class ScrollAwareHeaderComponent implements OnInit {
  private scrollDispatcher = inject(ScrollDispatcher);
  private viewportRuler = inject(ViewportRuler);
  private ngZone = inject(NgZone);
  private destroyRef = inject(DestroyRef);

  hasShadow = signal(false);
  showBackToTop = signal(false);

  ngOnInit() {
    this.ngZone.runOutsideAngular(() => {
      this.scrollDispatcher.scrolled(100).pipe(
        takeUntilDestroyed(this.destroyRef)
      ).subscribe(() => {
        const top = this.viewportRuler.getViewportScrollPosition().top;
        this.ngZone.run(() => {
          this.hasShadow.set(top > 0);
          this.showBackToTop.set(top > 200);
        });
      });
    });
  }

  scrollToTop() {
    this.ngZone.runOutsideAngular(() => {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });
  }
}
```

**Verwendung in `app.config.ts`:**

```typescript
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';
import { importProvidersFrom } from '@angular/core';
import { ScrollingModule } from '@angular/cdk/scrolling';

export const appConfig: ApplicationConfig = {
  providers: [
    importProvidersFrom(ScrollingModule),
    // oder alternativ: ScrollDispatcher und ViewportRuler sind tree-shakeable
    // und werden durch CDK automatisch bereitgestellt
  ]
};
```

## Weiterführendes

- Für **Infinite Scrolling**: Kombiniere `ScrollDispatcher.scrolled()` mit einer Prüfung, ob `scrollY + viewportHeight >= documentHeight - threshold` – so kannst du das nächste Datensatz-Paket laden, bevor der Nutzer das Ende erreicht.
- **Zoneless Apps**: In `provideExperimentalZonelessChangeDetection()` entfallen alle `ngZone.run()` Wrapper – Signals lösen die Change-Detection automatisch aus. Der `runOutsideAngular()`-Block um den Subscribe bleibt aber sinnvoll, da CDK den Stream ohnehin außerhalb der Zone startet.
- Offizielle Doku: [CDK Scrolling](https://material.angular.io/cdk/scrolling/overview)
