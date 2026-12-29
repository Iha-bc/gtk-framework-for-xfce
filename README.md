# gtk-framework-for-xfce
fully vibecoded but Im not expereienced with css and i couldn't find any gtk frameworks or atleast not to be used as an xfce theme
[README.md](https://github.com/user-attachments/files/36977743/README.md)
# XFCE GTK Theme Framework

A reusable, GTK 3-compatible CSS foundation for XFCE themes. It centralizes
colors and geometry in named tokens, then applies organized component rules for
surfaces, inputs, menus, lists, controls, scrollbars, and XFCE panel helpers.

## Files

- `gtk.css` — the complete framework; comments divide the file into token,
  surface, and component sections.
- `README.md` — installation and customization instructions.

## Install

1. Create a user theme:

   ```bash
   mkdir -p ~/.themes/My-XFCE-Theme/gtk-3.0
   cp gtk.css ~/.themes/My-XFCE-Theme/gtk-3.0/gtk.css
   ```

2. Open **XFCE Settings → Appearance → Style** and select `My-XFCE-Theme`.
   Alternatively, run:

   ```bash
   xfconf-query -c xsettings -p /Net/ThemeName -s My-XFCE-Theme
   ```

3. Restart affected applications or log out and back in. GTK loads theme CSS
   at application startup.

If a theme also supplies application-specific CSS, keep the framework in
`gtk.css` and add only local overrides after its final section.

## Customize

Edit the named colors under **Theme tokens** in `gtk.css`. Named GTK colors are
used with `@name`, for example:

```css
@define-color accent #7c3aed;
@define-color selected_bg @accent;
@define-color window_bg #17171c;
@define-color window_fg #f4f4f5;
@define-color base #24242b;
@define-color base_fg #f4f4f5;
@define-color border #3f3f46;
@define-color border_strong #52525b;
@define-color hover #303038;
@define-color active #3a3a44;
@define-color muted #a1a1aa;
```

The framework intentionally avoids CSS custom properties (`--foo`) because
GTK 3 CSS uses `@define-color` named colors. Colors may be hex, `rgb()`,
`rgba()`, or GTK named colors. `alpha()`, `shade()`, and `mix()` are GTK
functions and should not be replaced with unsupported CSS functions.

For a component-specific override, use the relevant selector and append it
after the framework:

```css
button.suggested-action {
    border-radius: 12px;
}

headerbar,
.titlebar {
    min-height: 42px;
}
```

Use the existing component sections rather than increasing selector specificity
unless necessary. Keep all color decisions in the token section to make light,
dark, and high-contrast variants easy to maintain.

## GTK compatibility notes

- This framework targets **GTK 3**, which is the usual GTK version used by
  XFCE themes.
- GTK 4 theme CSS is not fully interchangeable with GTK 3 CSS. A GTK 4 theme
  must be placed in `gtk-4.0/gtk.css` and may need selector and widget-library
  adjustments.
- GTK 3 CSS named colors do not accept pixel values, so geometry such as
  border radii remains in literal CSS declarations rather than `@define-color`.
- Keep selectors and properties GTK-supported. Browser-only features such as
  `var()`, CSS Grid, media queries, and arbitrary CSS animations are not part
  of this framework.
- Test with representative XFCE applications (Thunar, XFCE Terminal, Xfburn,
  and an application using GTK dialogs) because third-party applications can
  add their own widget names and state classes.

