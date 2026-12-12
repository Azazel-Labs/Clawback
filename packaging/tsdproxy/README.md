# Clawback icon for TSDProxy v3

1. Copy [`icons/local/clawback.svg`](icons/local/clawback.svg) into your TSDProxy
   data directory at `icons/local/clawback.svg`. If you configured `icons.dir`, put
   `local/clawback.svg` inside that directory instead. The file must be visible to
   the TSDProxy container.
2. Add this to the **Clawback service's existing labels**, then recreate that app
   container to apply the label:

   ```yaml
   tsdproxy.dash.icon: "local/clawback.svg"
   ```

TSDProxy serves the file without a proxy restart. No custom image or icon download
service is needed. Keep your existing proxy configuration and routing labels.
This setup requires v3; v2 cannot load these custom files.

The SVG is an unchanged copy of [`assets/icons/clawback.svg`](../../assets/icons/clawback.svg). When the app logo
changes, refresh this copy too. It uses explicit colors for light and dark themes.

[TSDProxy custom-icon documentation](https://almeidapaulopt.github.io/tsdproxy/docs/v3/advanced/icons/)
