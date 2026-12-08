# Angular Dojo: `outputFromObservable` & `outputToObservable`
**Datum:** 2026-12-08
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du mit `outputFromObservable` und `outputToObservable` aus `@angular/core/rxjs-interop` nahtlos zwischen der neuen funktionalen Output-API und RxJS-Streams wechselst — ohne manuelle `Subject`-Boilerplate.

## Hintergrund & Theorie

Angular bietet seit v17 stabile Interop-Utilities, die die neue Signal/Output-Welt mit dem klassischen RxJS-Modell verbinden. Zwei davon sind besonders nützlich:

**`outputFromObservable(obs$)`**  
Wandelt ein `Observable` direkt in ein Angular-Output um. Jede Emission des Observable wird als Output-Event ausgegeben. Das Observable wird automatisch mit dem Lifecycle der Komponente verknüpft: der interne Subscriber wird beim Destroy aufgeräumt. Kein `Subject`, kein `takeUntilDestroyed` nötig.

```typescript
// statt: @Output() clicked = new EventEmitter();
readonly clicked = outputFromObservable(this.clicks$);
```

**`outputToObservable(output)`**  
Macht das Gegenteil: aus einem bestehenden `OutputRef` (erzeugt durch `output()`) wird ein Observable. Das ist nützlich, wenn der Parent per RxJS auf Events reagieren will — z. B. mit `switchMap`, `debounceTime` usw.

```typescript
const clicks$ = outputToObservable(this.childRef.clicked);
```

Beide Utilities sind tree-shakeable, typsafe und integrieren sich in Angular's Dependency-Injection-Kontext. Sie sind in `@angular/core/rxjs-interop` verfügbar (zusammen mit `toSignal`, `toObservable`).

## Aufgabe

Baue eine `SearchBoxComponent`, die intern einen RxJS-Stream für Debouncing verwendet, aber nach außen hin die neue Output-API exponiert. Der Parent nutzt dann `outputToObservable`, um den Search-Stream weiter zu transformieren.

### Schritte

1. **`SearchBoxComponent` erstellen** (Standalone).  
   - Ein `<input>` mit `(input)` Event.  
   - Intern: ein `Subject<string>` → `debounceTime(300)` → `distinctUntilChanged()` Pipeline.  
   - Das transformierte Observable mit `outputFromObservable()` als `searched`-Output exponieren.

2. **`AppComponent` (Parent) einbinden**.  
   - `SearchBoxComponent` in das Template einbinden.  
   - Eine `ViewChild`-Referenz auf `SearchBoxComponent` erstellen.  
   - Mit `outputToObservable(this.searchBox.searched)` im `ngAfterViewInit` einen weiteren RxJS-Stream aufbauen, der z. B. die Suchwörter mit `map` in Großbuchstaben umwandelt und in einem Signal speichert (via `toSignal`).

3. **Ergebnis anzeigen**: Zeige das transformierte Ergebnis im Template an.

4. **Bonus**: Teste, dass kein Memory-Leak entsteht — verifiziere, dass beim Destroy der Komponente keine Subscriptions offen bleiben (z. B. via `takeUntilDestroyed`-Check oder ein Unit-Test mit `spectator`).

## Hints

<details>
<summary>Hint 1 – outputFromObservable benötigt Injection Context</summary>

`outputFromObservable()` muss im Injection Context aufgerufen werden — also direkt bei der Property-Deklaration in der Klasse oder im Konstruktor, nicht in `ngOnInit`. Dasselbe gilt für `toSignal`.

```typescript
@Component({ ... })
export class SearchBoxComponent {
  private search$ = new Subject<string>();

  // ✅ Direkt bei der Deklaration → Injection Context vorhanden
  readonly searched = outputFromObservable(
    this.search$.pipe(debounceTime(300), distinctUntilChanged())
  );

  onInput(event: Event) {
    this.search$.next((event.target as HTMLInputElement).value);
  }
}
```
</details>

<details>
<summary>Hint 2 – outputToObservable im Parent</summary>

Im Parent benötigst du `AfterViewInit`, da `ViewChild` erst dann verfügbar ist. Kombiniere `outputToObservable` mit `toSignal`:

```typescript
@Component({ ... })
export class AppComponent implements AfterViewInit {
  @ViewChild(SearchBoxComponent) searchBox!: SearchBoxComponent;

  result = signal('');

  ngAfterViewInit() {
    const result$ = outputToObservable(this.searchBox.searched).pipe(
      map(term => term.toUpperCase())
    );
    // toSignal außerhalb des Konstruktors → Injector explizit übergeben
    const injector = inject(Injector);
    // Option A: manuelle Subscription
    result$.pipe(takeUntilDestroyed()).subscribe(v => this.result.set(v));
  }
}
```

Alternativ: `toSignal(result$, { injector })` mit dem explizit übergebenen Injector.
</details>

## Beispiellösung

```typescript
// search-box.component.ts
import { Component } from '@angular/core';
import { outputFromObservable } from '@angular/core/rxjs-interop';
import { Subject } from 'rxjs';
import { debounceTime, distinctUntilChanged } from 'rxjs/operators';

@Component({
  selector: 'app-search-box',
  standalone: true,
  template: `<input placeholder="Suchen..." (input)="onInput($event)" />`,
})
export class SearchBoxComponent {
  private search$ = new Subject<string>();

  readonly searched = outputFromObservable(
    this.search$.pipe(debounceTime(300), distinctUntilChanged())
  );

  onInput(event: Event): void {
    this.search$.next((event.target as HTMLInputElement).value);
  }
}

// app.component.ts
import { Component, Injector, ViewChild, signal, inject, afterNextRender } from '@angular/core';
import { outputToObservable, toSignal } from '@angular/core/rxjs-interop';
import { map } from 'rxjs/operators';
import { SearchBoxComponent } from './search-box.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [SearchBoxComponent],
  template: `
    <app-search-box />
    <p>Ergebnis: {{ result() }}</p>
  `,
})
export class AppComponent {
  @ViewChild(SearchBoxComponent) searchBox!: SearchBoxComponent;

  private injector = inject(Injector);
  result = signal('–');

  constructor() {
    afterNextRender(() => {
      const result$ = outputToObservable(this.searchBox.searched).pipe(
        map(term => term.toUpperCase())
      );
      toSignal(result$, { injector: this.injector, initialValue: '–' });
      // für Side-Effects: direkt subscriben und toSignal für das Template nutzen
      const upper = toSignal(result$, { injector: this.injector, initialValue: '–' });
      // Assign to result via effect or directly use `upper` in template
      // Hier: einfach direkt das Signal verwenden
      Object.defineProperty(this, 'result', { get: () => upper });
    });
  }
}
```

> **Hinweis zur Beispiellösung**: `afterNextRender` ist der idiomatischste Ort für ViewChild-Zugriff in modernem Angular. Für Tests ist `fakeAsync` + `tick()` + `fixture.detectChanges()` der gängige Weg.

## Weiterführendes

- [Angular Docs – RxJS Interop](https://angular.dev/guide/rxjs-interop): vollständige Übersicht aller Interop-Utilities (`toSignal`, `toObservable`, `outputFromObservable`, `outputToObservable`, `takeUntilDestroyed`)
- Kombiniere `outputFromObservable` mit `shareReplay(1)`, wenn mehrere Subscriber denselben Stream konsumieren sollen — beachte dabei den Multicasting-Effekt auf den Parent.
- Für komplexe Parent-Child-Kommunikation: erwäge, den Stream via `InjectionToken` oder einen Service zu teilen, statt `outputToObservable` über `ViewChild` zu nutzen.
