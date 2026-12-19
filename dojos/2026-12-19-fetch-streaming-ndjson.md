# Angular Dojo: Streaming-Responses mit `fetch`, NDJSON und Signals
**Datum:** 2026-12-19
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du baust einen `StreamingService`, der eine NDJSON-Response (newline-delimited JSON) per `fetch` und `ReadableStream` Zeile für Zeile verarbeitet, als Observable bereitstellt und per Signal in der UI anzeigt – inklusive Abbruch über `AbortController`.

## Hintergrund & Theorie
Der klassische `HttpClient` (XHR-Backend) liefert eine Response erst vollständig oder als `HttpEvent`-Stream mit `reportProgress`, ohne echtes Chunk-Parsing. Mit `provideHttpClient(withFetch())` nutzt Angular die Fetch API; für **echtes Streaming** (z. B. LLM-Tokens, Logs, große Exporte) greift man jedoch direkt auf `response.body.getReader()` zu.

Wichtige Punkte:
- Chunks (`Uint8Array`) enden nicht an Zeilengrenzen → Puffer nötig, `TextDecoder` mit `{ stream: true }`.
- Abbruch: `AbortController.abort()` – im Observable über die Teardown-Funktion, damit `unsubscribe`/`takeUntilDestroyed` den Request wirklich beendet.
- Callbacks laufen innerhalb der Zone/Signals: Beim Setzen von Signals ist kein manuelles `markForCheck` nötig.
- SSR: `fetch` ist in Node verfügbar, `ReadableStream` ebenfalls (Node ≥ 18).
- Interceptors greifen bei direktem `fetch` **nicht** – Auth-Header müssen manuell gesetzt werden.

## Aufgabe
Implementiere eine Komponente, die einen NDJSON-Endpoint (`/api/events`, jede Zeile ein JSON-Objekt `{ id, message }`) live anzeigt. Die Liste wächst, während Daten eintreffen; ein Button bricht den Stream ab.

### Schritte
1. Erstelle `StreamingService.streamNdjson<T>(url: string): Observable<T>` mit `fetch`, `AbortController` und Zeilenpuffer.
2. Sorge dafür, dass `unsubscribe` den Request abbricht (Teardown) und `AbortError` nicht als Fehler emittiert wird.
3. Erstelle eine Komponente mit `events = signal<EventItem[]>([])`, `status = signal<'idle'|'running'|'done'|'error'>('idle')`.
4. `start()` abonniert den Stream, hängt Items per `update` an; `stop()` unsubscribed.
5. Bonus: Gib `toSignal`-freundlich einen `scan`-akkumulierten Stream aus und räume mit `takeUntilDestroyed` auf.

## Hints
<details>
<summary>Hint 1</summary>

Puffere Text: `buffer += decoder.decode(value, { stream: true }); const lines = buffer.split('\n'); buffer = lines.pop() ?? '';` – der letzte (evtl. unvollständige) Teil bleibt im Puffer.
</details>
<details>
<summary>Hint 2</summary>

Baue das Observable mit `new Observable(subscriber => { ...; return () => controller.abort(); })`. Prüfe im `catch`, ob `controller.signal.aborted` – dann `complete()` statt `error()`.
</details>
<details>
<summary>Hint 3</summary>

Vergiss nach der Schleife nicht, den Restpuffer zu verarbeiten (letzte Zeile ohne abschließendes `\n`).
</details>

## Beispiellösung
```typescript
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class StreamingService {
  streamNdjson<T>(url: string, init: RequestInit = {}): Observable<T> {
    return new Observable<T>(subscriber => {
      const controller = new AbortController();

      (async () => {
        try {
          const res = await fetch(url, { ...init, signal: controller.signal });
          if (!res.ok || !res.body) throw new Error(`HTTP ${res.status}`);

          const reader = res.body.getReader();
          const decoder = new TextDecoder();
          let buffer = '';

          while (true) {
            const { done, value } = await reader.read();
            if (done) break;
            buffer += decoder.decode(value, { stream: true });
            const lines = buffer.split('\n');
            buffer = lines.pop() ?? '';
            for (const line of lines) {
              if (line.trim()) subscriber.next(JSON.parse(line) as T);
            }
          }
          buffer += decoder.decode();
          if (buffer.trim()) subscriber.next(JSON.parse(buffer) as T);
          subscriber.complete();
        } catch (err) {
          if (controller.signal.aborted) subscriber.complete();
          else subscriber.error(err);
        }
      })();

      return () => controller.abort();
    });
  }
}
```

```typescript
import { ChangeDetectionStrategy, Component, DestroyRef, inject, signal } from '@angular/core';
import { Subscription } from 'rxjs';
import { StreamingService } from './streaming.service';

interface EventItem { id: number; message: string }

@Component({
  selector: 'app-live-events',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <button (click)="start()" [disabled]="status() === 'running'">Start</button>
    <button (click)="stop()" [disabled]="status() !== 'running'">Stop</button>
    <p>Status: {{ status() }} ({{ events().length }} Events)</p>
    <ul>
      @for (e of events(); track e.id) {
        <li>#{{ e.id }} – {{ e.message }}</li>
      }
    </ul>
  `,
})
export class LiveEventsComponent {
  private streaming = inject(StreamingService);
  events = signal<EventItem[]>([]);
  status = signal<'idle' | 'running' | 'done' | 'error'>('idle');
  private sub?: Subscription;

  constructor() {
    inject(DestroyRef).onDestroy(() => this.sub?.unsubscribe());
  }

  start() {
    this.events.set([]);
    this.status.set('running');
    this.sub = this.streaming.streamNdjson<EventItem>('/api/events').subscribe({
      next: e => this.events.update(list => [...list, e]),
      error: () => this.status.set('error'),
      complete: () => this.status.update(s => (s === 'running' ? 'done' : s)),
    });
  }

  stop() {
    this.sub?.unsubscribe();
    this.status.set('idle');
  }
}
```

## Weiterführendes
- MDN: [Using readable streams](https://developer.mozilla.org/docs/Web/API/Streams_API/Using_readable_streams)
- Angular Docs: `provideHttpClient(withFetch())` und Unterschiede zum XHR-Backend
- Vergleiche mit Server-Sent Events (`EventSource`) – wann ist welcher Ansatz besser (POST-Body, Header, Reconnect)?
