```python

```
```python
"""Облік товарів на складі: запаси, низькі залишки, розподіл за категоріями."""
```

```python
from collections import defaultdict
from dataclasses import dataclass
```

```python
@dataclass
class Product:
    name: str
    category: str
    quantity: int
    price: float  # ціна за одиницю

    @property
    def total(self) -> float:
        return self.quantity * self.price
```

```python
class Warehouse:
    def __init__(self):
        self.products: dict[str, Product] = {}

    def add_product(self, name, category, quantity, price):
        """Додає товар; якщо він уже є — збільшує кількість і оновлює ціну."""
        if quantity < 0 or price < 0:
            raise ValueError("Кількість і ціна не можуть бути від'ємними")
        key = name.strip().lower()
        if key in self.products:
            item = self.products[key]
            item.quantity += quantity
            item.price = price
        else:
            self.products[key] = Product(name.strip(), category.strip(), quantity, price)

    def remove_stock(self, name, quantity):
        """Списує товар зі складу."""
        item = self.products.get(name.strip().lower())
        if item is None:
            raise KeyError(f"Товар '{name}' не знайдено")
        if quantity > item.quantity:
            raise ValueError(f"Недостатньо товару '{item.name}': є {item.quantity}")
        item.quantity -= quantity

    def total_value(self) -> float:
        """Загальна вартість запасів."""
        return sum(p.total for p in self.products.values())

    def low_stock(self, threshold: int) -> list[Product]:
        """Товари з кількістю нижче порогу."""
        return sorted(
            (p for p in self.products.values() if p.quantity < threshold),
            key=lambda p: p.quantity,
        )

    def by_category(self) -> dict[str, dict]:
        """Розподіл за категоріями: кількість позицій, одиниць і вартість."""
        stats = defaultdict(lambda: {"позицій": 0, "одиниць": 0, "вартість": 0.0})
        for p in self.products.values():
            s = stats[p.category]
            s["позицій"] += 1
            s["одиниць"] += p.quantity
            s["вартість"] += p.total
        return dict(stats)

    def report(self, threshold: int = 10):
        print("=" * 60)
        print("ЗВІТ ПО СКЛАДУ")
        print("=" * 60)
        print(f"{'Назва':<20}{'Категорія':<15}{'К-сть':>6}{'Ціна':>9}{'Сума':>10}")
        print("-" * 60)
        for p in self.products.values():
            print(f"{p.name:<20}{p.category:<15}{p.quantity:>6}{p.price:>9.2f}{p.total:>10.2f}")

        print(f"\nЗагальна вартість запасів: {self.total_value():.2f} грн")

        print(f"\nТовари з кількістю нижче {threshold}:")
        low = self.low_stock(threshold)
        if low:
            for p in low:
                print(f"  - {p.name} ({p.category}): {p.quantity} шт.")
        else:
            print("  Немає")

        print("\nРозподіл за категоріями:")
        total = self.total_value() or 1
        for cat, s in sorted(self.by_category().items(), key=lambda x: -x[1]["вартість"]):
            share = s["вартість"] / total * 100
            print(
                f"  {cat:<15} позицій: {s['позицій']:<3} одиниць: {s['одиниць']:<5} "
                f"вартість: {s['вартість']:>10.2f} грн ({share:.1f}%)"
            )
```

```python
if __name__ == "__main__":
    wh = Warehouse()
    wh.add_product("Ноутбук", "Електроніка", 5, 25000)
    wh.add_product("Миша", "Електроніка", 40, 450)
    wh.add_product("Клавіатура", "Електроніка", 8, 900)
    wh.add_product("Стілець офісний", "Меблі", 15, 2200)
    wh.add_product("Стіл", "Меблі", 3, 5400)
    wh.add_product("Папір А4", "Канцелярія", 120, 180)
    wh.add_product("Ручка", "Канцелярія", 6, 12.5)

    wh.remove_stock("Миша", 5)
    wh.report(threshold=10)
```
