gpui: Add `App::request_activation_token`, which resolves to an xdg-activation
token for the latest click or key press on Wayland. Pass it to a program the
application starts as `XDG_ACTIVATION_TOKEN` so that the compositor lets it come
to the front. Other platforms and X11 resolve to `None`.
