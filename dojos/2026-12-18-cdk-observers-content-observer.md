# Angular Dojo: CDK Observers (ContentObserver & cdkObserveContent)
**Datum:** 2026-12-18
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, Änderungen am projizierten Inhalt einer Komponente mit `ContentObserver` und der `cdkObserveContent`-Direktive reaktiv zu erkennen und in Signals zu überführen – ohne manuelles `MutationObserver`-Handling.

## Hintergrund & Theorie
`@angular/cdk/observers` kapselt die native `MutationObserver`-API:

- **`cdkObserveContent`** (Direktive): Emittet das Output `(cdkObserveContent)` bei jeder Änderung von Text, Child-Nodes oder Zeichendaten im Host-Element. Mit `[debounce]` lassen sich Events bündeln, mit `[cdkObserveContentDisabled]` abschalten.
- **`ContentObserver`** (Service): `observe(elementOrRef)` liefert ein `Observable<MutationRecord[]>`. Der CDK teilt sich pro Element einen einzigen nativen `MutationObserver` (Ref-Counting) und trennt ihn, sobald es keine Subscriber mehr gibt.
- Der Observer läuft ausserhalb der Angular Zone (`NgZone.runOutsideAngular`) und re-entert die Zone nur beim Emit – wichtig für Performance und für Zoneless-Setups, in denen du das Ergebnis in ein Signal schreibst.

Typische Use Cases: Badge-Zähler für projizierte Items, "Leer-Zustand" bei fehlendem Content, automatisches Scrollen bei neuem Chat-Inhalt, Mat-Form-Field-ähnliche Label-Erkennung.

## Aufgabe
Baue eine `<app-chat-log>`-Komponente, die per Content Projection beliebige `<p>`-Nachrichten entgegennimmt. Sie soll:
1. die Anzahl der Nachrichten als Signal anzeigen,
2. einen "Keine Nachrichten"-Hinweis zeigen, solange leer,
3. bei neuen Nachrichten automatisch nach unten scrollen (nur wenn der User bereits am Ende war).

### Schritte
1. Erstelle die standalone Komponente `ChatLogComponent` und importiere `ObserversModule` bzw. injiziere `ContentObserver`.
2. Projiziere Inhalt in einen scrollbaren Container (`<div #scroller><ng-content /></div>`).
3. Abonniere `ContentObserver.observe(scroller)` mit `debounceTime(50)`, `{ childList: true }`-relevantem Zählen und schreibe die Anzahl in ein Signal.
4. Implementiere Auto-Scroll nur, wenn `scrollHeight - scrollTop - clientHeight < 24` vor der Mutation galt.
5. Nutze `takeUntilDestroyed` für sauberes Cleanup.
6. Teste mit einem Host, der per Button Nachrichten via `@for` hinzufügt.

## Hints
<details>
<summary>Hint 1</summary>

`ContentObserver.observe()` emittet erst bei Änderungen, nicht initial. Setze den Startwert daher in `afterNextRender` oder mit `startWith([])`.
</details>
<details>
<summary>Hint 2</summary>

Merke dir "war am Ende" *vor* dem DOM-Update: Da die Mutation erst nach dem Rendern gemeldet wird, berechne den Wert bei jedem `scroll`-Event (`(scroll)`-Handler) und speichere ihn in einer Variablen, statt ihn im Observer zu messen.
</details>

## Beispiellösung
```typescript
import {
  ChangeDetectionStrategy, Component, ElementRef, afterNextRender,
  computed, inject, signal, viewChild, DestroyRef,
} from '@angular/core';
import { ContentObserver } from '@angular/cdk/observers';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { debounceTime } from 'rxjs';

@Component({
  selector: 'app-chat-log',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <header>Nachrichten: {{ count() }}</header>
    @if (isEmpty()) {
      <p class="empty">Keine Nachrichten</p>
    }
    <div #scroller class="scroller" (scroll)="onScroll()">
      <ng-content />
    </div>
  `,
  styles: `.scroller { max-height: 200px; overflow-y: auto; }`,
})
export class ChatLogComponent {
  private contentObserver = inject(ContentObserver);
  private destroyRef = inject(DestroyRef);
  private scroller = viewChild.required<ElementRef<HTMLElement>>('scroller');

  count = signal(0);
  isEmpty = computed(() => this.count() === 0);
  private stickToBottom = true;

  constructor() {
    afterNextRender(() => {
      const el = this.scroller().nativeElement;
      this.count.set(el.children.length);

      this.contentObserver
        .observe(el)
        .pipe(debounceTime(50), takeUntilDestroyed(this.destroyRef))
        .subscribe(() => {
          this.count.set(el.children.length);
          if (this.stickToBottom) {
            el.scrollTop = el.scrollHeight;
          }
        });
    });
  }

  onScroll() {
    const el = this.scroller().nativeElement;
    this.stickToBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 24;
  }
}

@Component({
  selector: 'app-root',
  imports: [ChatLogComponent],
  template: `
    <button (click)="add()">Nachricht senden</button>
    <app-chat-log>
      @for (m of messages(); track m.id) {
        <p>{{ m.text }}</p>
      }
    </app-chat-log>
  `,
})
export class AppComponent {
  messages = signal<{ id: number; text: string }[]>([]);
  add() {
    this.messages.update(m => [...m, { id: m.length, text: `Nachricht ${m.length + 1}` }]);
  }
}
```

## Weiterführendes
- Angular CDK Doku: `@angular/cdk/observers` (ContentObserver, `cdkObserveContent`)
- MDN: `MutationObserver` und `MutationObserverInit` (attributes, subtree, characterData)
- Vergleiche mit `ResizeObserver` und dem `IntersectionObserver`-Dojo vom 2026-10-13
