# Angular Dojo: Custom UrlSerializer
**Datum:** 2026-12-25
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie der Angular Router URLs parst und serialisiert, und ersetzt den `DefaultUrlSerializer` durch eine eigene Implementierung, z. B. für lowercase-URLs und saubere Query-Parameter.

## Hintergrund & Theorie
Der Router wandelt jeden URL-String über den `UrlSerializer` in einen `UrlTree` um (`parse`) und zurück (`serialize`). Standardmäßig ist das der `DefaultUrlSerializer`, der Angulars Syntax unterstützt, z. B. Matrix-Parameter (`;a=1`) und Auxiliary Routes (`(sidebar:foo)`).

Per DI kannst du `UrlSerializer` mit einer eigenen Klasse überschreiben (`{ provide: UrlSerializer, useClass: ... }`). Typisch ist es, von `DefaultUrlSerializer` zu erben und nur `parse` bzw. `serialize` anzupassen: z. B. Pfade in Kleinbuchstaben normalisieren, Trailing Slashes entfernen, Legacy-URLs umschreiben oder Tracking-Parameter entfernen.

Wichtig: `parse` wird bei jeder Navigation und bei `router.parseUrl()` aufgerufen, `serialize` bei `createUrlTree`, `routerLink` und `router.navigate`. Beide müssen deterministisch und schnell sein, da sie sehr oft laufen. Die Serializer-Logik darf `parse(serialize(tree))` nicht in eine Endlosschleife oder inkonsistente Zustände bringen. Case-Normalisierung betrifft Route-Parameter (z. B. IDs), also bewusst nur Pfadsegmente anfassen, nicht Query-Werte.

## Aufgabe
Implementiere einen `CleanUrlSerializer`, der:
1. beim `parse` den Pfad in Kleinbuchstaben umwandelt und einen Trailing Slash entfernt (Query-String bleibt unverändert),
2. beim `serialize` den Query-Parameter `utm_source` (und `utm_*`) entfernt.

### Schritte
1. Erstelle `CleanUrlSerializer extends DefaultUrlSerializer`.
2. Überschreibe `parse(url: string): UrlTree` und normalisiere nur den Pfad-Teil vor `?`/`#`.
3. Überschreibe `serialize(tree: UrlTree): string` und entferne `utm_*`-Parameter, ohne den Original-Tree zu mutieren.
4. Registriere den Serializer in `app.config.ts`.
5. Teste: `/Products/42/?utm_source=x&page=2` ergibt `/products/42?page=2`.

## Hints
<details>
<summary>Hint 1</summary>

Zerlege die URL mit einem Regex wie `/^([^?#]*)(.*)$/` in Pfad und Rest. Nur den Pfad mit `toLowerCase()` und `replace(/\/+$/, '')` bearbeiten (Root `/` nicht leeren!).
</details>
<details>
<summary>Hint 2</summary>

`UrlTree` ist unveränderlich gedacht. Erzeuge eine Kopie über `const copy = new UrlTree(tree.root, { ...tree.queryParams }, tree.fragment)` und lösche dort die `utm_*`-Keys.
</details>

## Beispiellösung
```typescript
import { ApplicationConfig } from '@angular/core';
import { DefaultUrlSerializer, UrlSerializer, UrlTree, provideRouter } from '@angular/router';

export class CleanUrlSerializer extends DefaultUrlSerializer {
  override parse(url: string): UrlTree {
    const match = /^([^?#]*)(.*)$/.exec(url)!;
    let path = match[1].toLowerCase();
    if (path.length > 1) {
      path = path.replace(/\/+$/, '');
    }
    return super.parse(path + match[2]);
  }

  override serialize(tree: UrlTree): string {
    const queryParams = Object.fromEntries(
      Object.entries(tree.queryParams).filter(([key]) => !key.startsWith('utm_')),
    );
    const clean = new UrlTree(tree.root, queryParams, tree.fragment);
    return super.serialize(clean);
  }
}

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter([
      /* routes */
    ]),
    { provide: UrlSerializer, useClass: CleanUrlSerializer },
  ],
};

// Test (Jasmine/Jest)
// const s = new CleanUrlSerializer();
// const tree = s.parse('/Products/42/?utm_source=x&page=2');
// expect(s.serialize(tree)).toBe('/products/42?page=2');
```

## Weiterführendes
- Angular Docs: API-Referenz zu `UrlSerializer` und `DefaultUrlSerializer`
- Schau dir `UrlTree`, `UrlSegmentGroup` und `Router.parseUrl` im Router-Quellcode an, um Matrix-Parameter und Auxiliary Routes zu verstehen.
