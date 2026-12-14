# Angular Dojo: Material Table mit Inline-Editing
**Datum:** 2026-12-14
**Dauer:** ~25 Minuten
**Level:** Fortgeschritten

## Lernziel
Du lernst, wie du ein Angular Material `mat-table` mit direkt editierbaren Zeilen baust – ohne modalen Dialog – und dabei Reactive Forms, Signals und optimistische UI-Updates kombinierst.

## Hintergrund & Theorie
Inline-Editing in Datentabellen ist ein häufiges UX-Muster: Ein Klick auf eine Zeile macht die Felder editierbar, ein zweiter Klick (oder Enter) speichert die Änderung direkt. Die Herausforderung liegt in der sauberen Trennung zwischen **Lesemodus** und **Editiermodus** pro Zeile.

Angular bietet dafür mehrere Bausteine:
- `MatTableDataSource` als reaktive Datenquelle
- **Reactive Forms** (`FormGroup` pro Zeile) für Validierung und Typensicherheit
- **Signals** (`signal()`, `computed()`) für den lokalen UI-State (welche Zeile ist aktiv?)
- Das `@if`/`@else`-Kontrollfluss-Template für das Umschalten zwischen Lese- und Edit-Ansicht

Ein wichtiger Trick: `FormGroup`-Instanzen werden beim Rendern **nicht** neu erzeugt, sondern einmalig für jede Zeile gecacht (z. B. in einer `Map`), um Performanceprobleme und Validation-State-Verlust zu vermeiden.

## Aufgabe
Baue eine Produktliste als Material Table mit Inline-Editing:
- Spalten: `name`, `price`, `category`, `actions`
- Klick auf das Edit-Icon → Zeile wird editierbar (Inputs erscheinen statt Text)
- Speichern mit dem Save-Icon → Daten werden im lokalen Signal-State aktualisiert
- Abbrechen mit dem Cancel-Icon → Originalwerte werden wiederhergestellt
- Validierung: `name` required, `price` min 0

### Schritte
1. Erstelle eine standalone `ProductTableComponent` mit `MatTableModule`, `ReactiveFormsModule` und `MatIconModule`.
2. Definiere ein `Product`-Interface (`id`, `name`, `price`, `category`) und initialisiere einen `WritableSignal<Product[]>` mit 3–4 Beispielprodukten.
3. Erstelle für jedes Produkt ein `FormGroup` und speichere diese in einer `Map<number, FormGroup>` (Key = `product.id`).
4. Füge ein `editingId = signal<number | null>(null)` Signal hinzu, um die aktive Zeile zu verfolgen.
5. Implementiere `startEdit(id)`, `saveEdit(id)` und `cancelEdit()`.
6. Baue das Template mit `@if (editingId() === product.id)` für den Edit-Modus und `@else` für den Lesemodus.
7. Verknüpfe das `MatTableDataSource` mit `computed(() => products())`.

## Hints
<details>
<summary>Hint 1 – FormGroup-Cache aufbauen</summary>

Initialisiere die Map in `ngOnInit` oder direkt im Konstruktor:

```typescript
private buildFormCache(products: Product[]): Map<number, FormGroup> {
  const map = new Map<number, FormGroup>();
  for (const p of products) {
    map.set(p.id, this.fb.group({
      name: [p.name, Validators.required],
      price: [p.price, [Validators.required, Validators.min(0)]],
      category: [p.category],
    }));
  }
  return map;
}
```

</details>
<details>
<summary>Hint 2 – MatTableDataSource mit Signals verbinden</summary>

`MatTableDataSource` akzeptiert kein Signal direkt. Nutze `effect()`, um die Datenquelle zu synchronisieren:

```typescript
readonly dataSource = new MatTableDataSource<Product>();

constructor() {
  effect(() => {
    this.dataSource.data = this.products();
  });
}
```

</details>
<details>
<summary>Hint 3 – Speichern mit optimistischem Update</summary>

```typescript
saveEdit(id: number): void {
  const form = this.formCache.get(id);
  if (!form || form.invalid) return;

  this.products.update(list =>
    list.map(p => p.id === id ? { ...p, ...form.value } : p)
  );
  this.editingId.set(null);
}
```

</details>

## Beispiellösung

```typescript
import { Component, computed, effect, signal } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormBuilder, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
import { MatTableDataSource, MatTableModule } from '@angular/material/table';
import { MatIconModule } from '@angular/material/icon';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatFormFieldModule } from '@angular/material/form-field';

interface Product {
  id: number;
  name: string;
  price: number;
  category: string;
}

@Component({
  selector: 'app-product-table',
  standalone: true,
  imports: [
    CommonModule,
    ReactiveFormsModule,
    MatTableModule,
    MatIconModule,
    MatButtonModule,
    MatInputModule,
    MatFormFieldModule,
  ],
  template: `
    <table mat-table [dataSource]="dataSource" class="mat-elevation-z2">

      <!-- Name Column -->
      <ng-container matColumnDef="name">
        <th mat-header-cell *matHeaderCellDef>Name</th>
        <td mat-cell *matCellDef="let p">
          @if (editingId() === p.id) {
            <mat-form-field [formGroup]="getForm(p.id)" appearance="outline" class="inline-field">
              <input matInput formControlName="name" />
            </mat-form-field>
          } @else {
            {{ p.name }}
          }
        </td>
      </ng-container>

      <!-- Price Column -->
      <ng-container matColumnDef="price">
        <th mat-header-cell *matHeaderCellDef>Preis (€)</th>
        <td mat-cell *matCellDef="let p">
          @if (editingId() === p.id) {
            <mat-form-field [formGroup]="getForm(p.id)" appearance="outline" class="inline-field">
              <input matInput type="number" formControlName="price" />
            </mat-form-field>
          } @else {
            {{ p.price | number:'1.2-2' }}
          }
        </td>
      </ng-container>

      <!-- Category Column -->
      <ng-container matColumnDef="category">
        <th mat-header-cell *matHeaderCellDef>Kategorie</th>
        <td mat-cell *matCellDef="let p">
          @if (editingId() === p.id) {
            <mat-form-field [formGroup]="getForm(p.id)" appearance="outline" class="inline-field">
              <input matInput formControlName="category" />
            </mat-form-field>
          } @else {
            {{ p.category }}
          }
        </td>
      </ng-container>

      <!-- Actions Column -->
      <ng-container matColumnDef="actions">
        <th mat-header-cell *matHeaderCellDef></th>
        <td mat-cell *matCellDef="let p">
          @if (editingId() === p.id) {
            <button mat-icon-button color="primary"
                    [disabled]="getForm(p.id).invalid"
                    (click)="saveEdit(p.id)">
              <mat-icon>check</mat-icon>
            </button>
            <button mat-icon-button (click)="cancelEdit(p)">
              <mat-icon>close</mat-icon>
            </button>
          } @else {
            <button mat-icon-button (click)="startEdit(p)">
              <mat-icon>edit</mat-icon>
            </button>
          }
        </td>
      </ng-container>

      <tr mat-header-row *matHeaderRowDef="columns"></tr>
      <tr mat-row *matRowDef="let row; columns: columns;"></tr>
    </table>
  `,
  styles: [`.inline-field { width: 120px; margin-top: 8px; }`],
})
export class ProductTableComponent {
  readonly columns = ['name', 'price', 'category', 'actions'];
  readonly editingId = signal<number | null>(null);

  readonly products = signal<Product[]>([
    { id: 1, name: 'Laptop', price: 999.99, category: 'Elektronik' },
    { id: 2, name: 'Schreibtisch', price: 349.00, category: 'Möbel' },
    { id: 3, name: 'Kopfhörer', price: 149.50, category: 'Elektronik' },
    { id: 4, name: 'Stehlampe', price: 89.00, category: 'Möbel' },
  ]);

  readonly dataSource = new MatTableDataSource<Product>();

  private readonly formCache = new Map<number, FormGroup>();

  constructor(private fb: FormBuilder) {
    this.products().forEach(p => this.formCache.set(p.id, this.createForm(p)));
    effect(() => { this.dataSource.data = this.products(); });
  }

  getForm(id: number): FormGroup {
    return this.formCache.get(id)!;
  }

  startEdit(product: Product): void {
    // Formular mit aktuellen Werten befüllen, bevor Edit-Modus startet
    this.getForm(product.id).patchValue(product);
    this.editingId.set(product.id);
  }

  saveEdit(id: number): void {
    const form = this.getForm(id);
    if (form.invalid) return;
    this.products.update(list =>
      list.map(p => p.id === id ? { ...p, ...form.getRawValue() } : p)
    );
    this.editingId.set(null);
  }

  cancelEdit(product: Product): void {
    this.getForm(product.id).patchValue(product);
    this.editingId.set(null);
  }

  private createForm(p: Product): FormGroup {
    return this.fb.group({
      name: [p.name, Validators.required],
      price: [p.price, [Validators.required, Validators.min(0)]],
      category: [p.category],
    });
  }
}
```

## Weiterführendes
- Für serverseitige Persistenz: Ersetze `products.update(...)` durch einen HTTP-Call im Service und nutze `httpResource()` oder RxJS `switchMap` mit einem Lade-/Fehlerzustand.
- Für bessere Performance bei großen Tabellen: Kombiniere mit `CdkVirtualScrollViewport` (aber beachte: `mat-table` + virtuelle Größen erfordern feste Zeilenhöhen).
- Muster für "unsaved changes"-Warnung beim Routenwechsel: Implementiere einen `CanDeactivate`-Guard, der `editingId()` prüft.
