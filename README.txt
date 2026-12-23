NARU SERVER MANAGER

WHAT THIS BUILD DOES
- Mobile-friendly dashboard inspired by the supplied SSH Manager screenshot.
- Provider directory for SSH, DNS and V2Ray providers.
- Add, edit, filter, open and delete provider entries.
- Provider names and public URLs are stored in this browser only.
- It deliberately shows live connections and bandwidth as unavailable until a real provider integration is connected.

IMPORTANT LIMITATION
There is no universal API shared by all SSH, DNS or V2Ray hosting websites. Each provider has its own authentication, API endpoints, permissions and data format. A website URL is not enough to read private user counts, traffic or to create/suspend accounts. This build does NOT claim to control arbitrary providers or show invented metrics.

HOW TO USE
1. Extract the ZIP.
2. Upload the contents of the NARU_SERVER_MANAGER folder to the root of a GitHub repository.
3. Enable GitHub Pages from Settings > Pages > Deploy from a branch > main > /(root).
4. Open the published site and add your providers. Do not put passwords, API tokens, SSH keys or private credentials in this browser page.

HOW TO ADD REAL PROVIDER INTEGRATIONS
For each provider, obtain its official API documentation and ask the provider whether your account is allowed to use the API. Then implement a separate server-side adapter (for example, a Supabase Edge Function) that:
- keeps API credentials in server-side secrets, never in index.html or browser storage;
- calls only the provider's documented endpoints;
- returns supported metrics such as online users, traffic and expiry;
- performs account actions only where the provider explicitly supports them;
- logs actions and handles API errors/rate limits.

To implement the first live integration, supply the provider's public website and official API documentation URL. Never send passwords, tokens, private keys or recovery codes.

VPNHACK PRESET
- VPNHack is pre-added to the provider directory.
- Public server status: https://vpnhack.com/server-status
- Public service pages include SSH and V2Ray listings.
- This preset does not connect to a private API and does not expose your personal account usage.
- DNS-specific provider integration is not confirmed from the public pages reviewed.
