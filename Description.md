## Sophisticated Item Actions

**Sophisticated Item Actions** adds player-driven item interactions that work directly in the world, without requiring an inventory GUI.  
It allows you to **highlight nearby storage**, **deposit items**, and **restock items** based on what you are holding, hovering, or selecting via modifier keys, making everyday inventory management faster and more intuitive.

---

## 🔍 Highlight Storage

Highlights nearby storage that contains the selected item, making it easy to locate where items are stored across your base.

### How it works
- The selected item can be:
  - the item you are holding
  - an item hovered in an inventory GUI
  - an item hovered in JEI item lists or bookmarks
- Press the **Highlight** keybind to highlight nearby storage containing that item

### Highlight colors
- **Green** – exact item match (including item components)
- **Blue** – item type match (same item, different components)

This makes it easy to distinguish exact matches from more general storage locations at a glance.

---

## 📦 Deposit Items

Deposits items from your inventory into nearby storage **without opening any containers**.

By default, depositing:
- respects the selected item or item type
- only deposits items that already exist in the target storage

### Modifier keys
- **Shift** – deposit items selected from the main inventory
- **Alt** – deposit items selected from the hotbar
- **Ctrl** – ignore item matching and allow depositing items into empty storage slots

All modifiers can be **combined**, allowing precise control over:
- which part of your inventory is used
- whether only matching items are deposited
- whether empty storage slots may be used

---

## 🔄 Restock Items

Restocks items from nearby storage directly into your inventory.

By default, restocking:
- matches the **exact item**
- only fills **partially filled stacks** in your inventory

### Modifier keys
- **Shift** – restock items into the main inventory
- **Alt** – restock items into the hotbar
- **Ctrl** – also fill empty inventory slots based on the selected item filter

Shift and Alt can be combined.  
Ctrl works as a **single modifier** and cannot be combined with the others.

---

## 📦 Supported Storage and Integration

This mod works with:
- **Vanilla storage blocks** (chests, barrels, etc.)
- **Modded storage blocks and entities** that provide item storage  
  *(technically, anything that exposes an item handler)*

Additionally, it integrates with:
- **JEI**, allowing items hovered in JEI item lists and bookmarks to be used as filters

---

## ⚙️ General Notes

- All actions can be used even when no GUI is open
- Actions are based on the currently selected item, or on a set of items selected using modifier keys
- Storage targets can be blocks or entities that provide item storage

---

## 📦 Modular Design

This mod extracts item action functionality that was previously part of **Sophisticated Core** into a standalone module.  
This allows the features to be used independently and applied broadly to vanilla and modded storage.
