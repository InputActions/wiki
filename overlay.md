# Overlay
The overlay is a standalone program used for drawing on the screen and showing [custom context menus](/actions/context-menu). It requires the compositor to
implement the [wlr layer shell](https://wayland.app/protocols/wlr-layer-shell-unstable-v1) protocol.

For every screen, exactly one overlay window is created. The resource classes and names of the windows are equal to ``inputactions-overlay``.

## Configuration
The overlay is configured in the ``overlay`` [root](/config.md#root) node.

### Properties
:::{list-table}
:header-rows: 1

* - Property
  - Type
  - Description

* - mouse_stroke
  - *[](#mousestrokeoverlay)*
  - Settings for the overlay that visualizes mouse stroke triggers.
:::

### MouseStrokeOverlay
:::{list-table}
:header-rows: 1

* - Property
  - Type
  - Description
  - Default

* - enable
  - *bool*
  - Whether to enable the overlay.
  - ``false``
:::

### Examples
```yaml
overlay:
  mouse_stroke:
    enable: true
```