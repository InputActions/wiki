# ContextMenuAction
:::{list-table}
* - **Inherits**
  - [](/actions/index)
:::

Opens a Qt context menu at the pointer's current position. This feature requires the [overlay](/overlay).

On Plasma you can view all icons by attempting to change the application launcher's icon or a directory's icon in Dolphin.

## Configuration
### Properties
:::{list-table}
:header-rows: 1

* - Property
  - Type
  - Description

* - **context_menu**
  - *list([](#menuitem))*
  - Elements of the menu.
:::

### MenuItem
This type has no properties.

### ActionMenuItem
Inherits [](#menuitem).

:::{list-table}
:header-rows: 1

* - Property
  - Type
  - Description

* - **actions**
  - *list([](/actions/index))*
  - Actions to execute when this item is chosen.

* - **text**
  - *string*
  -

* - icon
  - *string*
  -
:::

### NestedMenuMenuItem
Inherits [](#menuitem).

:::{list-table}
:header-rows: 1

* - Property
  - Type
  - Description

* - **menu**
  - *list([](#menuitem))*
  - Elements of the nested menu.

* - **text**
  - *string*
  -

* - icon
  - *string*
  -
:::

### SectionMenuItem
Inherits [](#menuitem).

:::{list-table}
:header-rows: 1

* - Property
  - Type

* - **text**
  - *string*
:::

### SeparatorMenuItem
Inherits [](#menuitem).

:::{list-table}
:header-rows: 1

* - Property
  - Type

* - **separator**
  - *none*
:::

### Examples
```yaml
context_menu:
  - text: Action 1
    actions: []

  - text: Action 2
    actions: []

  - separator:

  - text: Run Dolphin
    icon: org.kde.dolphin
    actions:
      - command: dolphin

  - text: Run Konsole
    icon: utilities-terminal
    actions:
      - command: konsole

  - section: Section

  - text: Nested menu
    icon: application-menu
    menu:
      - text: Nested action 1
        actions: []

      - text: Nested action 2
        actions: []
```

```{image} /_static/images/context_menu_example.png
```

## Keyboard shortcuts
While it is currently not possible to assign keyboard shortcuts to menu items, Qt makes it possible to create a mnemonic by putting ``&`` in front of a
character in the item's text. For example, an item whose text is equivalent to ``&Dolphin`` can be chosen by pressing ``D`` or ``Alt+D``.

```yaml
context_menu:
  - text: "&Dolphin"
    actions:
      - command: dolphin
```

:::{important}
If the ampersand is the first character, it must be wrapped in ``"`` or ``'``, otherwise it will be treated as a YAML anchor.
:::

## Pointer movement
You may have noticed that the pointer moves slightly when the menu opens. This is because when the overlay window is opened under a stationary pointer, it does
not receive pointer focus regardless of the window activation policy (click to focus, focus follows mouse etc.). Only after the pointer is moved, the
compositor grants it pointer focus and sends the [wl_pointer::enter](https://wayland.app/protocols/wayland#wl_pointer:event:enter) event containing the
pointer's position position relative to the window. Opening a context menu prior to that event would cause it to open in the wrong place or not at all.
InputActions forces pointer focus by moving a virtual mouse back and forth.