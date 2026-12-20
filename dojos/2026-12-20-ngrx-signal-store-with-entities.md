# Angular Dojo: NgRx Signal Store – Entity-Verwaltung mit `withEntities`
**Datum:** 2026-12-20
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du baust einen SignalStore, der eine Collection normalisiert mit `withEntities()` verwaltet, und nutzt die Updater-Funktionen (`addEntity`, `updateEntity`, `removeEntities`, `setAllEntities`) sowie eigene Computed-Selektoren.

## Hintergrund & Theorie
`@ngrx/signals/entities` bringt das Entity-Pattern (bekannt aus `@ngrx/entity`) in den SignalStore. `withEntities<T>()` fügt dem State `ids: EntityId[]` und `entityMap: Record<EntityId, T>` hinzu und erzeugt die Computed Signals `entities()` (Array), `entityMap()` und `ids()`.

Mutationen laufen über Updater-Funktionen, die man an `patchState` übergibt: `addEntity`, `addEntities`, `setEntity`, `setAllEntities`, `updateEntity({ id, changes })`, `updateAllEntities`, `removeEntity`, `removeEntities` (per ID-Liste oder Predicate) und `upsertEntity`.

Mit `{ selectId: (t) => t.uuid }` unterstützt man Entities ohne `id`-Property. Mit `{ collection: 'todo' }` lassen sich mehrere benannte Collections in einem Store halten (`todoEntities`, `todoEntityMap`, ...). Vorteile: O(1)-Zugriff per ID, stabile Referenzen unveränderter Entities (gut für OnPush/`@for`-Tracking) und weniger Boilerplate als manuelle Array-Updates.

## Aufgabe
Baue einen `TodoStore` (providedIn root) mit Entity-Verwaltung, Filter und Lade-Status. Die Komponente zeigt gefilterte Todos, erlaubt Toggle/Löschen und "Alle erledigten entfernen".

### Schritte
1. Definiere `interface Todo { id: number; title: string; done: boolean }` und einen Store mit `withEntities<Todo>()` plus `withState({ filter: 'all' | 'open' | 'done', loading: false })`.
2. Ergänze `withComputed`: `filteredTodos` (abhängig von `entities()` und `filter()`) und `openCount`.
3. Ergänze `withMethods`: `load()` (per `HttpClient` + `firstValueFrom`, dann `setAllEntities`), `add(title)`, `toggle(id)` mit `updateEntity`, `remove(id)` und `clearDone()` mit `removeEntities` per Predicate.
4. Nutze den Store in einer Standalone-Komponente mit `@for` (`track todo.id`).
5. Bonus: Wechsle auf `selectId` mit `uuid: string`.

## Hints
<details>
<summary>Hint 1</summary>

Import: `import { withEntities, addEntity, updateEntity, removeEntities, setAllEntities } from '@ngrx/signals/entities';` – `patchState` selbst kommt aus `@ngrx/signals`.
</details>
<details>
<summary>Hint 2</summary>

`updateEntity` braucht ein Objekt: `updateEntity({ id, changes: (t) => ({ done: !t.done }) }, ...)` – `changes` darf eine Funktion sein, so brauchst du den alten Wert nicht manuell zu lesen.
</details>
<details>
<summary>Hint 3</summary>

`removeEntities(({ done }) => done)` akzeptiert ein Predicate. Mehrere Updater kannst du in einem `patchState`-Aufruf kombinieren: `patchState(store, { loading: false }, setAllEntities(todos))`.
</details>

## Beispiellösung
```typescript
import { computed, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';
import {
  patchState, signalStore, withComputed, withMethods, withState,
} from '@ngrx/signals';
import {
  addEntity, removeEntities, removeEntity, setAllEntities, updateEntity, withEntities,
} from '@ngrx/signals/entities';

export interface Todo { id: number; title: string; done: boolean }
type Filter = 'all' | 'open' | 'done';

export const TodoStore = signalStore(
  { providedIn: 'root' },
  withEntities<Todo>(),
  withState({ filter: 'all' as Filter, loading: false }),
  withComputed(({ entities, filter }) => ({
    filteredTodos: computed(() => {
      const f = filter();
      return entities().filter((t) =>
        f === 'all' ? true : f === 'done' ? t.done : !t.done);
    }),
    openCount: computed(() => entities().filter((t) => !t.done).length),
  })),
  withMethods((store, http = inject(HttpClient)) => ({
    async load() {
      patchState(store, { loading: true });
      const todos = await firstValueFrom(http.get<Todo[]>('/api/todos'));
      patchState(store, { loading: false }, setAllEntities(todos));
    },
    add(title: string) {
      patchState(store, addEntity({ id: Date.now(), title, done: false }));
    },
    toggle(id: number) {
      patchState(store, updateEntity({ id, changes: (t) => ({ done: !t.done }) }));
    },
    remove(id: number) {
      patchState(store, removeEntity(id));
    },
    clearDone() {
      patchState(store, removeEntities(({ done }) => done));
    },
    setFilter(filter: Filter) {
      patchState(store, { filter });
    },
  })),
);

// todo-list.component.ts
import { Component, inject, OnInit } from '@angular/core';

@Component({
  selector: 'app-todo-list',
  standalone: true,
  template: `
    <p>{{ store.openCount() }} offen</p>
    <button (click)="store.setFilter('all')">Alle</button>
    <button (click)="store.setFilter('open')">Offen</button>
    <button (click)="store.setFilter('done')">Erledigt</button>
    <button (click)="store.clearDone()">Erledigte entfernen</button>

    @if (store.loading()) { <p>Lade…</p> }
    <ul>
      @for (todo of store.filteredTodos(); track todo.id) {
        <li>
          <input type="checkbox" [checked]="todo.done" (change)="store.toggle(todo.id)" />
          {{ todo.title }}
          <button (click)="store.remove(todo.id)">✕</button>
        </li>
      }
    </ul>
  `,
})
export class TodoListComponent implements OnInit {
  readonly store = inject(TodoStore);
  ngOnInit() { this.store.load(); }
}
```

## Weiterführendes
- Offizielle Doku: ngrx.io → Signals → Entity Management (`withEntities`, `entityConfig`).
- Probiere `entityConfig({ entity: type<Todo>(), collection: 'todo', selectId })`, um Konfiguration wiederverwendbar zu machen.
- Kombiniere mit `withCallState()` aus eigenen Custom Features (siehe Dojo 2026-12-15).
