<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Application architecture

- Use Lovable Cloud for durable application records and private storage; browser storage is limited to nonsensitive guest cart and preference data because business records require centralized persistence and access control.
- Use TanStack Start server functions for internal server operations and verified public server routes for external callbacks; the deployment runtime does not support new Supabase Edge Functions for this application.
- Hold commerce-provider implementation until the selected integration is approved; this avoids competing sources of truth for catalog, inventory and orders.
- Checkout prices and stock are recomputed server-side in src/lib/orders.server.ts; never trust cart prices from the browser.
- Orders are written only via the service-role server function; anon has no access to orders tables, staff read via has_role.
- Demo product images live in src/assets/products/<image_key>.jpg, resolved by src/lib/product-images.ts.

- Fixed admin login: credentials live in ADMIN_EMAIL/ADMIN_PASSWORD secrets, checked server-side in src/lib/admin-login.server.ts; never put credentials in client code.
