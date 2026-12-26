# Angular Dojo: Theme-Service (Dark Mode) mit Signals, DOCUMENT & matchMedia
**Datum:** 2026-12-26
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du baust einen SSR-sicheren `ThemeService`, der System-Präferenz (`prefers-color-scheme`), User-Auswahl und `localStorage` mit Signals kombiniert und das Theme per `DOCUMENT` auf `<html>` anwendet.

## Hintergrund & Theorie
Ein Theme-Switcher hat drei Zustände: `light`, `dark` und `system`. Die User-Auswahl ist der Source of Truth (`signal`), das effektive Theme ist daraus abgeleitet (`computed`) und hängt zusätzlich von der System-Präferenz ab, die sich zur Laufzeit ändern kann (`matchMedia('(prefers-color-scheme: dark)')` + `change`-Event).

Wichtige Punkte:
- Kein direkter Zugriff auf `window`/`document`/`localStorage` im Konstruktor, sonst bricht SSR. Nutze `inject(DOCUMENT)` und `isPlatformBrowser(PLATFORM_ID)`.
- Die Side-Effects (Attribut auf `<html>` setzen, persistieren) gehören in `effect()`.
- Den Media-Query-Listener räumst du über `DestroyRef.onDestroy` wieder ab.
- Gegen "Flash of wrong theme" hilft ein kleines Inline-Script im `index.html`, das vor dem Bootstrap das Attribut setzt.
- Mit `color-scheme` und CSS-Variablen (`[data-theme='dark'] { --bg: #111; }`) stylst du Theme-unabhängig.

## Aufgabe
Implementiere `ThemeService` (`providedIn: 'root'`) und eine `ThemeToggleComponent` mit drei Buttons.

### Schritte
1. Definiere `type ThemePreference = 'light' | 'dark' | 'system'` und ein `preference = signal<ThemePreference>(...)`, initialisiert aus `localStorage` (nur im Browser, Fallback `'system'`).
2. Erstelle ein `systemDark = signal(false)`, das per `matchMedia` initialisiert und über das `change`-Event aktualisiert wird. Listener bei Destroy entfernen.
3. Bilde `effective = computed<'light' | 'dark'>(...)` aus `preference` und `systemDark`.
4. Schreibe einen `effect()`, der `data-theme` und `style.colorScheme` auf `document.documentElement` setzt und die Präferenz in `localStorage` speichert.
5. Baue `ThemeToggleComponent` (OnPush, standalone) mit Buttons, die `set()` aufrufen, und `aria-pressed` für die aktive Auswahl.
6. Stelle sicher, dass der Service auf dem Server nicht crasht.

## Hints
<details>
<summary>Hint 1</summary>

`isPlatformBrowser(inject(PLATFORM_ID))` einmal berechnen und für `localStorage` und `matchMedia` verwenden. `this.document.defaultView?.matchMedia(...)` ist eine SSR-freundliche Alternative.
</details>
<details>
<summary>Hint 2</summary>

Der `change`-Listener bekommt ein `MediaQueryListEvent` mit `.matches`. Registriere ihn mit `addEventListener('change', handler)` und entferne ihn in `inject(DestroyRef).onDestroy(...)`.
</details>
<details>
<summary>Hint 3</summary>

Im `effect` darfst du Signals lesen, aber keine anderen Signals schreiben. Hier schreibst du nur ins DOM und in den Storage, das passt.
</details>

## Beispiellösung
```typescript
import { DOCUMENT, isPlatformBrowser } from '@angular/common';
import {
  ChangeDetectionStrategy, Component, DestroyRef, PLATFORM_ID,
  computed, effect, inject, Injectable, signal,
} from '@angular/core';

export type ThemePreference = 'light' | 'dark' | 'system';
const STORAGE_KEY = 'theme-preference';

@Injectable({ providedIn: 'root' })
export class ThemeService {
  private readonly document = inject(DOCUMENT);
  private readonly isBrowser = isPlatformBrowser(inject(PLATFORM_ID));
  private readonly destroyRef = inject(DestroyRef);

  readonly preference = signal<ThemePreference>(this.readStored());
  private readonly systemDark = signal(false);

  readonly effective = computed<'light' | 'dark'>(() => {
    const pref = this.preference();
    if (pref === 'system') return this.systemDark() ? 'dark' : 'light';
    return pref;
  });

  constructor() {
    if (this.isBrowser) {
      const mql = this.document.defaultView!.matchMedia('(prefers-color-scheme: dark)');
      this.systemDark.set(mql.matches);
      const handler = (e: MediaQueryListEvent) => this.systemDark.set(e.matches);
      mql.addEventListener('change', handler);
      this.destroyRef.onDestroy(() => mql.removeEventListener('change', handler));
    }

    effect(() => {
      const theme = this.effective();
      const root = this.document.documentElement;
      root.setAttribute('data-theme', theme);
      root.style.colorScheme = theme;
    });

    effect(() => {
      const pref = this.preference();
      if (this.isBrowser) {
        try { localStorage.setItem(STORAGE_KEY, pref); } catch { /* private mode */ }
      }
    });
  }

  set(pref: ThemePreference): void {
    this.preference.set(pref);
  }

  private readStored(): ThemePreference {
    if (!this.isBrowser) return 'system';
    try {
      const v = localStorage.getItem(STORAGE_KEY);
      return v === 'light' || v === 'dark' || v === 'system' ? v : 'system';
    } catch {
      return 'system';
    }
  }
}

@Component({
  selector: 'app-theme-toggle',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @for (opt of options; track opt) {
      <button type="button" [attr.aria-pressed]="theme.preference() === opt" (click)="theme.set(opt)">
        {{ opt }}
      </button>
    }
    <span>Aktiv: {{ theme.effective() }}</span>
  `,
})
export class ThemeToggleComponent {
  protected readonly theme = inject(ThemeService);
  protected readonly options: ThemePreference[] = ['light', 'dark', 'system'];
}
```

```html
<!-- index.html: gegen Flash of wrong theme -->
<script>
  (function () {
    var p = localStorage.getItem('theme-preference') || 'system';
    var dark = p === 'dark' || (p === 'system' && matchMedia('(prefers-color-scheme: dark)').matches);
    document.documentElement.setAttribute('data-theme', dark ? 'dark' : 'light');
  })();
</script>
```

## Weiterführendes
- MDN: `Window.matchMedia()` und `prefers-color-scheme`
- Angular Docs: `DOCUMENT`, `PLATFORM_ID`, `effect()`
- Erweiterung: Theme per Cookie speichern, damit der SSR-Output das richtige Theme direkt rendert.
