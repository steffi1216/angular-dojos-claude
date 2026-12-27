# Angular Dojo: Custom TitleStrategy & Route-Titel
**Datum:** 2026-12-27
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie der Router Seitentitel über die `title`-Eigenschaft in Routen setzt und wie du mit einer eigenen `TitleStrategy` einen konsistenten, app-weiten Titel (Präfix/Suffix, dynamische Titel) erzeugst.

## Hintergrund & Theorie
Seit Angular 14 kann jede Route ein `title` besitzen – als `string`, als `ResolveFn<string>` oder als Klasse mit `resolve`. Der Router sammelt nach jeder erfolgreichen Navigation den Titel der tiefsten (primary) Route und übergibt ihn an die `TitleStrategy`.

Der Default `DefaultTitleStrategy` setzt einfach `document.title` über den `Title`-Service. Durch Ableiten von `TitleStrategy` und Bereitstellen via `{ provide: TitleStrategy, useClass: ... }` kannst du die Logik zentral anpassen, z. B. `"Seite | MeineApp"`, i18n oder Fallback-Titel.

Wichtige Methoden:
- `buildTitle(snapshot: RouterStateSnapshot): string | undefined` – ermittelt den Titel aus dem Router-State.
- `getResolvedTitleForRoute(snapshot)` – liefert den aufgelösten Titel einer Route (auch resolver-basiert).
- `updateTitle(snapshot)` – wird vom Router aufgerufen; hier setzt du den Titel.

Titel-Resolver laufen im Injection Context, daher funktioniert `inject()` (z. B. für Daten aus Services).

## Aufgabe
Baue eine `AppTitleStrategy`, die Titel im Format `"<Titel> | Angular Dojo"` setzt, bei fehlendem Titel auf `"Angular Dojo"` zurückfällt und für eine Detailroute (`/products/:id`) einen dynamischen Titel per Resolver liefert.

### Schritte
1. Erstelle `AppTitleStrategy extends TitleStrategy` mit injiziertem `Title`-Service.
2. Implementiere `updateTitle()` mit `buildTitle()` und Präfix/Suffix-Logik.
3. Registriere die Strategy in `app.config.ts`.
4. Definiere Routen mit statischem `title` (`'Home'`) und einem `ResolveFn<string>` für `products/:id`.
5. Prüfe im Browser, dass sich der Tab-Titel bei Navigation ändert.

## Hints
<details>
<summary>Hint 1</summary>

`buildTitle(snapshot)` ist in der Basisklasse bereits implementiert – du musst nur `updateTitle` überschreiben.
</details>
<details>
<summary>Hint 2</summary>

Ein Title-Resolver hat die Signatur `ResolveFn<string>` und bekommt `(route, state)`. Parameter liest du über `route.paramMap.get('id')`.
</details>

## Beispiellösung
```typescript
import { Injectable, inject } from '@angular/core';
import { Title } from '@angular/platform-browser';
import { ApplicationConfig } from '@angular/core';
import {
  provideRouter, Routes, ResolveFn, RouterStateSnapshot, TitleStrategy,
} from '@angular/router';

@Injectable({ providedIn: 'root' })
export class AppTitleStrategy extends TitleStrategy {
  private readonly title = inject(Title);

  override updateTitle(snapshot: RouterStateSnapshot): void {
    const pageTitle = this.buildTitle(snapshot);
    this.title.setTitle(pageTitle ? `${pageTitle} | Angular Dojo` : 'Angular Dojo');
  }
}

const productTitle: ResolveFn<string> = (route) =>
  `Produkt #${route.paramMap.get('id')}`;

export const routes: Routes = [
  { path: '', title: 'Home', loadComponent: () => import('./home').then(m => m.Home) },
  {
    path: 'products/:id',
    title: productTitle,
    loadComponent: () => import('./product').then(m => m.Product),
  },
];

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    { provide: TitleStrategy, useExisting: AppTitleStrategy },
  ],
};
```

## Weiterführendes
- Angular Docs: „Setting the page title" im Router-Guide
- Erweiterung: Titel mit `@ngx-translate`/`$localize` übersetzen und Titel per `Meta`-Service für SEO ergänzen
