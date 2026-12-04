# Angular Dojo: Angular Material Tabs
**Datum:** 2026-12-04
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie `MatTabGroup` mit lazy-geladenen Tab-Inhalten, dynamisch erzeugten Tabs und Router-Integration effizient eingesetzt wird, um performante Tab-Navigationen zu bauen.

## Hintergrund & Theorie
`MatTabGroup` aus `@angular/material/tabs` ist mehr als ein einfacher Tab-Container. Standardmäßig rendert Angular Material **alle** Tab-Inhalte beim ersten Rendern und blendet inaktive Tabs nur per CSS aus. Das ist einfach, kostet aber unnötig Ressourcen, wenn Inhalte teuer zu rendern sind.

Für Performance-kritische Fälle gibt es zwei Strategien:

1. **Lazy Templates mit `ng-template` + `matTabContent`**: Der Inhalt wird erst gerendert, wenn der Tab aktiviert wird. Der zugehörige `TemplatePortal` wird intern verwaltet.
2. **`[preserveContent]="false"` (Standard)**: Tabs werden beim Verlassen aus dem DOM entfernt und neu gerendert. Nützlich, wenn Inhalte frisch geladen werden sollen.

Zusätzlich lässt sich die **aktive Tab-Auswahl mit dem Router synchronisieren**, indem `selectedIndex` an einen Query-Parameter gebunden wird — ohne Router-Integration direkt in `MatTabGroup`.

Wichtige Inputs:
- `selectedIndex` / `selectedTabChange` — programmatische Steuerung
- `animationDuration` — Transition-Dauer
- `dynamicHeight` — Tab-Panel passt sich an Inhalt-Höhe an
- `mat-tab[disabled]` — einzelne Tabs deaktivieren

## Aufgabe
Baue eine **Dashboard-Seite** mit drei Tabs: "Übersicht", "Statistiken" und "Einstellungen". Die Inhalte sollen **lazy geladen** werden. Der aktive Tab wird als Query-Parameter `tab=0/1/2` im Router gespeichert, sodass der Browser-Zurück-Button und Deep-Links funktionieren.

### Schritte
1. Erstelle eine `DashboardComponent` (standalone) und importiere `MatTabsModule` sowie `MatButtonModule`.
2. Definiere drei Tabs mit `<mat-tab>` und verwende `ng-template matTabContent` für lazy Loading der Inhalte.
3. Injiziere den `ActivatedRoute` und den `Router`. Lies den Query-Parameter `tab` aus und initialisiere `selectedIndex`.
4. Reagiere auf `(selectedTabChange)` und aktualisiere den Query-Parameter per `router.navigate` mit `queryParamsHandling: 'merge'`.
5. Stelle sicher, dass bei ungültigem `tab`-Parameter (z.B. `tab=99`) automatisch Tab 0 ausgewählt wird.

## Hints
<details>
<summary>Hint 1 – Lazy Loading mit matTabContent</summary>

```html
<mat-tab label="Statistiken">
  <ng-template matTabContent>
    <!-- Dieser Inhalt wird erst gerendert, wenn der Tab aktiv ist -->
    <app-statistics />
  </ng-template>
</mat-tab>
```

`matTabContent` ist eine Direktive aus `MatTabsModule` und markiert das Template als lazy.
</details>

<details>
<summary>Hint 2 – Query-Parameter synchronisieren</summary>

```typescript
// Lesen beim Init
const tabParam = this.route.snapshot.queryParamMap.get('tab');
this.selectedIndex = Number(tabParam ?? 0);

// Schreiben bei Tab-Wechsel
onTabChange(event: MatTabChangeEvent): void {
  this.router.navigate([], {
    queryParams: { tab: event.index },
    queryParamsHandling: 'merge',
    replaceUrl: true, // kein neuer History-Eintrag pro Tab-Klick
  });
}
```
</details>

<details>
<summary>Hint 3 – Validierung des tab-Parameters</summary>

```typescript
const TAB_COUNT = 3;
const raw = Number(this.route.snapshot.queryParamMap.get('tab'));
this.selectedIndex = isNaN(raw) || raw < 0 || raw >= TAB_COUNT ? 0 : raw;
```
</details>

## Beispiellösung

```typescript
import { Component, inject, signal } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { MatTabsModule, MatTabChangeEvent } from '@angular/material/tabs';

@Component({
  selector: 'app-dashboard',
  standalone: true,
  imports: [MatTabsModule],
  template: `
    <mat-tab-group
      [selectedIndex]="selectedIndex()"
      (selectedTabChange)="onTabChange($event)"
      animationDuration="200ms"
      dynamicHeight
    >
      <mat-tab label="Übersicht">
        <ng-template matTabContent>
          <div class="tab-content">
            <h2>Willkommen im Dashboard</h2>
            <p>Dieser Inhalt wurde lazy gerendert.</p>
          </div>
        </ng-template>
      </mat-tab>

      <mat-tab label="Statistiken">
        <ng-template matTabContent>
          <div class="tab-content">
            <h2>Statistiken</h2>
            <p>Lazy geladen: Hier könnten Diagramme stehen.</p>
          </div>
        </ng-template>
      </mat-tab>

      <mat-tab label="Einstellungen">
        <ng-template matTabContent>
          <div class="tab-content">
            <h2>Einstellungen</h2>
            <p>Lazy geladen: Formular erscheint erst bei Bedarf.</p>
          </div>
        </ng-template>
      </mat-tab>
    </mat-tab-group>
  `,
  styles: [`
    .tab-content { padding: 24px; }
  `],
})
export class DashboardComponent {
  private readonly route = inject(ActivatedRoute);
  private readonly router = inject(Router);

  private static readonly TAB_COUNT = 3;

  readonly selectedIndex = signal(this.resolveTabIndex());

  onTabChange(event: MatTabChangeEvent): void {
    this.selectedIndex.set(event.index);
    this.router.navigate([], {
      queryParams: { tab: event.index },
      queryParamsHandling: 'merge',
      replaceUrl: true,
    });
  }

  private resolveTabIndex(): number {
    const raw = Number(this.route.snapshot.queryParamMap.get('tab'));
    return isNaN(raw) || raw < 0 || raw >= DashboardComponent.TAB_COUNT ? 0 : raw;
  }
}
```

**Routing-Konfiguration** (damit Query-Parameter erhalten bleiben):

```typescript
// app.routes.ts
export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () =>
      import('./dashboard/dashboard.component').then(m => m.DashboardComponent),
  },
];
```

**Deep-Link-Test:**
- `/dashboard?tab=1` → Statistiken-Tab ist beim Laden aktiv
- `/dashboard?tab=99` → fällt auf Tab 0 zurück
- Browser-Zurück-Button → navigiert zum vorherigen Tab (wegen `replaceUrl: true` aber kein neuer History-Eintrag pro Klick — wechsle zu `replaceUrl: false` für volle History-Unterstützung)

## Weiterführendes
- **Dynamische Tabs** via `*ngFor` über ein Array: Nützlich für z.B. geöffnete Editor-Tabs — kombiniere mit `MatTabGroup#selectedIndex` und einem "Tab schließen"-Button.
- **Router-Outlet in Tabs**: Für echte URL-basierte Tab-Navigation kann jeder Tab einen eigenen `<router-outlet>` mit Child-Routes enthalten — dann übernimmt der Router die Tab-Auswahl komplett.
- Offizielle Doku: [Angular Material Tabs](https://material.angular.io/components/tabs/overview)
