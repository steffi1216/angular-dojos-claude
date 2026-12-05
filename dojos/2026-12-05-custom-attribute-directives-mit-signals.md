# Angular Dojo: Custom Attribute Directives mit Signals
**Datum:** 2026-12-05
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie moderne Angular-Direktiven mit `input()`, `effect()` und `HostBinding`-Signals gebaut werden – und wie das Signal-Modell die klassische Direktiven-Entwicklung ablöst.

## Hintergrund & Theorie
Mit Angular 17+ können Direktiven vollständig signal-basiert geschrieben werden. Statt `@Input()` wird `input()` aus `@angular/core` genutzt, das ein `Signal<T>` zurückgibt. `effect()` ersetzt `ngOnChanges` für Seiteneffekte auf DOM-Ebene. `HostBinding` lässt sich durch `host`-Metadaten mit Signal-Expressions ersetzen.

Das Ergebnis ist eine Direktive ohne `implements OnChanges` oder `implements OnInit`, die deklarativ auf Signal-Änderungen reagiert:

```typescript
// Klassisch:
@Input() color: string;
ngOnChanges() { this.el.nativeElement.style.color = this.color; }

// Signal-basiert:
color = input<string>('black');
constructor() {
  effect(() => this.el.nativeElement.style.color = this.color());
}
```

Zusätzlich können mit `computed()` abgeleitete Zustände für `host`-Properties berechnet werden, ohne explizite Change Detection.

**Wichtig:** `effect()` im Konstruktor läuft automatisch in einem Injection Context und wird beim Destroy der Direktive aufgeräumt.

## Aufgabe
Erstelle eine wiederverwendbare `appHighlight`-Direktive, die:

1. Farbe und Intensität per Signal-Input akzeptiert
2. Per `effect()` die Hintergrundfarbe des Host-Elements setzt
3. Einen optionalen Delay für das Highlighting unterstützt
4. Eine `active`-Klasse über `host`-Bindings mit einem `computed()`-Signal steuert
5. In einer Standalone-Komponente getestet wird

### Schritte
1. Generiere eine Direktive: `ng generate directive highlight --standalone`
2. Ersetze `@Input()` durch `input()` für `color: InputSignal<string>`, `intensity: InputSignal<number>` und `delay: InputSignal<number>`
3. Injiziere `ElementRef` und erstelle einen `effect()` im Konstruktor, der `nativeElement.style.background` setzt – mit optionalem `setTimeout` für den Delay
4. Leite mit `computed()` einen Boolean `isActive` ab (z. B. wenn `intensity > 0`) und binde ihn über `host: { '[class.highlight-active]': 'isActive()' }` an die Klasse
5. Erstelle eine Testkomponente, die die Direktive mit verschiedenen Werten und einem Button zum Umschalten der Intensität demonstriert

## Hints
<details>
<summary>Hint 1: Signal-Inputs deklarieren</summary>

```typescript
import { Directive, ElementRef, computed, effect, input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true,
  host: {
    '[class.highlight-active]': 'isActive()',
  },
})
export class HighlightDirective {
  color = input<string>('yellow');
  intensity = input<number>(1);
  delay = input<number>(0);

  protected isActive = computed(() => this.intensity() > 0);

  constructor(private el: ElementRef<HTMLElement>) {
    effect(() => {
      // Hier Signal-Werte lesen
    });
  }
}
```

</details>

<details>
<summary>Hint 2: effect() mit Delay und Cleanup</summary>

```typescript
effect((onCleanup) => {
  const color = this.color();
  const intensity = this.intensity();
  const delay = this.delay();

  if (intensity === 0) {
    this.el.nativeElement.style.background = '';
    return;
  }

  const alpha = Math.min(intensity * 0.3, 1).toFixed(2);
  const timeoutId = setTimeout(() => {
    this.el.nativeElement.style.background = `${color}${Math.round(Number(alpha) * 255).toString(16).padStart(2, '0')}`;
  }, delay);

  // Cleanup bei erneutem Trigger (Signal-Änderung)
  onCleanup(() => clearTimeout(timeoutId));
});
```

Einfachere Variante ohne Hex-Alpha:
```typescript
this.el.nativeElement.style.backgroundColor = `color-mix(in srgb, ${color} ${intensity * 30}%, transparent)`;
```

</details>

## Beispiellösung

```typescript
// highlight.directive.ts
import { Directive, ElementRef, computed, effect, input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true,
  host: {
    '[class.highlight-active]': 'isActive()',
    'style': 'transition: background-color 0.3s ease',
  },
})
export class HighlightDirective {
  color = input<string>('yellow');
  intensity = input<number>(1);
  delay = input<number>(0);

  protected isActive = computed(() => this.intensity() > 0);

  constructor(private el: ElementRef<HTMLElement>) {
    effect((onCleanup) => {
      const color = this.color();
      const intensity = this.intensity();
      const delayMs = this.delay();

      const id = setTimeout(() => {
        this.el.nativeElement.style.backgroundColor =
          intensity > 0
            ? `color-mix(in srgb, ${color} ${intensity * 25}%, transparent)`
            : '';
      }, delayMs);

      onCleanup(() => clearTimeout(id));
    });
  }
}

// app.component.ts
import { Component, signal } from '@angular/core';
import { HighlightDirective } from './highlight.directive';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [HighlightDirective],
  template: `
    <p
      [appHighlight]
      [color]="currentColor()"
      [intensity]="currentIntensity()"
      [delay]="150"
    >
      Dieser Text wird hervorgehoben!
    </p>

    <div class="controls">
      <button (click)="toggle()">
        Highlighting {{ currentIntensity() > 0 ? 'deaktivieren' : 'aktivieren' }}
      </button>
      <select (change)="currentColor.set($any($event.target).value)">
        <option value="yellow">Gelb</option>
        <option value="lime">Grün</option>
        <option value="cyan">Cyan</option>
        <option value="orange">Orange</option>
      </select>
      <input
        type="range" min="0" max="4" step="1"
        [value]="currentIntensity()"
        (input)="currentIntensity.set(+$any($event.target).value)"
      />
      Intensität: {{ currentIntensity() }}
    </div>
  `,
  styles: [`
    p { padding: 1rem; border-radius: 4px; font-size: 1.2rem; }
    .highlight-active { font-weight: bold; }
    .controls { display: flex; gap: 1rem; align-items: center; margin-top: 1rem; }
  `],
})
export class AppComponent {
  currentColor = signal('yellow');
  currentIntensity = signal(2);

  toggle() {
    this.currentIntensity.update(v => v > 0 ? 0 : 2);
  }
}
```

## Weiterführendes
- [Angular Docs – Signal inputs](https://angular.dev/guide/signals/inputs): Offizielle Dokumentation zu `input()` und `model()`
- **Nächster Schritt:** Kombiniere die Direktive mit `@HostListener` als Signal-Alternative via `output()` für Events (z. B. Klick-Tracking)
- **Tipp:** Für komplexe DOM-Effekte `Renderer2` statt direktem `nativeElement`-Zugriff nutzen – bleibt SSR-kompatibel
