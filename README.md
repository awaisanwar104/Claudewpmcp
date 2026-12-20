# Claude WordPress MCP

**Connect Claude AI to your WordPress site via the Model Context Protocol (MCP) with OAuth 2.0.**

Claude WordPress MCP is a free, open-source WordPress plugin that turns any WordPress site into a fully-controllable MCP server for Claude. Install it, authenticate once with OAuth, and Claude can read, create, edit, and manage your entire site — posts, pages, media, menus, themes, plugins, Elementor pages, ACF fields, SEO audits, and more — all through natural conversation.

> **Why this exists:** WordPress powers ~43% of the web, but most WordPress users aren't engineers. This plugin gives every WordPress site owner, freelancer, and agency an open, self-hostable bridge to AI — without vendor lock-in, per-request SaaS fees, or handing their content to a third party.

---

## ✨ Features

- 🔐 **OAuth 2.0 authentication** — proper token-based auth, not API keys in URLs
- 🔒 **Hardened CORS allowlist** (claude.ai / anthropic.com only)
- ⚡ **Server-Sent Events (SSE)** transport for streaming responses
- 🚦 **Built-in rate limiting** (configurable per-token)
- 🧰 **60+ MCP tools** covering nearly every part of WordPress
- 🎨 **30+ ready-to-use Elementor section templates** (heroes, features, CTAs, pricing, footers, etc.)
- 🛡 **Permission system** — control what Claude can and can't do, per role/capability
- 📜 **Audit log** of every tool call
- 🔄 **Backup/restore** for posts before any destructive edit
- 🧹 **Daily cron cleanup** of expired tokens
- 📦 **Zero external dependencies** — pure PHP, works on shared hosting

---

## 🛠 What Claude Can Do With Your Site

### Content
`get_posts` · `get_post` · `create_post` · `update_post` · `delete_post` · `get_pages` · `backup_post` · `restore_post` · `search_replace`

### Media
`get_media` · `upload_media_from_url`

### Taxonomies & Comments
`get_categories` · `create_category` · `update_category` · `get_tags` · `create_tag` · `update_tag` · `get_comments` · `update_comment_status`

### Elementor (full page builder control)
`list_elementor_widgets` · `get_widget_schema` · `get_page_structure` · `get_elementor_data` · `set_elementor_data` · `init_elementor_page` · `append_elementor_section` · `finalize_elementor_page` · `update_elementor_widget` · `copy_elementor_section` · `qa_page`

### Template Library
`list_templates` · `get_template` · `apply_template` · `save_as_template`

### Themes, Plugins, Menus, Customizer
`list_plugins` · `install_plugin` · `activate_plugin` · `deactivate_plugin` · `list_themes` · `install_theme` · `activate_theme` · `get_menus` · `create_menu` · `update_menu` · `get_customizer_settings` · `update_customizer_settings`

### Developer tools
`read_theme_file` · `write_theme_file` · `read_plugin_file` · `write_plugin_file` · `list_plugin_files` · `get_error_log`

### ACF (Advanced Custom Fields)
`get_acf_fields` · `update_acf_fields` · `get_acf_field_groups`

### SEO & Site Health
`audit_seo` · `get_broken_links` · `get_site_info` · `context_summary` · `get_scheduled_posts`

### Utilities
`send_email` · `get_option` · `update_option`

---

## 🚀 Installation

### Option 1 — Upload the ZIP (easiest)

1. Download the latest release ZIP from the [Releases page](../../releases).
2. In your WordPress admin, go to **Plugins → Add New → Upload Plugin**.
3. Choose the ZIP file and click **Install Now**, then **Activate**.
4. Go to **Claude MCP** in the admin sidebar.

### Option 2 — Manual install

```bash
cd wp-content/plugins
git clone https://github.com/awaisanwar104/Claudewpmcp.git claude-wordpress-mcp
```

Then activate it under **Plugins** in the WordPress admin.

---

## 🔌 Connecting to Claude

1. In WordPress, go to **Claude MCP → Settings** and copy your MCP endpoint URL (looks like `https://yoursite.com/wp-json/claude-mcp`).
2. In Claude, open **Settings → Connectors → Add custom connector**.
3. Paste the endpoint URL.
4. Complete the OAuth flow — you'll be redirected back to your WordPress site to authorize.
5. Start a new Claude conversation. Claude now has access to your site.

**Try it:** ask Claude *"What's my site's context_summary?"* — you should get back a full overview of your pages, posts, plugins and theme in one call.

---

## 🧱 Example Prompts

- *"Create a new page called About Us with a hero section, 3 feature columns, and a CTA band. Use the hero-centered and features-4-col templates."*
- *"Audit the SEO of my last 20 blog posts and tell me the worst 5."*
- *"Find every post mentioning 'old brand name' and replace with 'new brand name'."*
- *"List all installed plugins and flag any that haven't been updated in a year."*
- *"Scan for broken links in my posts from the last 6 months."*

---

## 🔐 Security

- OAuth 2.0 with authorization code flow
- CORS requests locked to `claude.ai` and `anthropic.com`
- Rate limiting per token (default: 120 req/min)
- Whitelisted write access for sensitive options
- `html` / raw-shortcode widgets blocked by default on Elementor builds
- Automatic `.bak` backups before any theme/plugin file write
- Expired tokens and auth codes purged daily via cron
- Full audit log of every tool call

---

## ⚙️ Requirements

- WordPress 6.0+
- PHP 7.4+
- HTTPS (required for OAuth)
- Elementor (optional — only needed for Elementor-related tools)
- ACF (optional — only needed for ACF tools)

---

## 🗺 Roadmap

- [ ] Submit to the official WordPress.org plugin directory
- [ ] WooCommerce tools (products, orders, customers)
- [ ] Gutenberg block-builder tools
- [ ] Multi-site network support
- [ ] Granular per-tool permission UI
- [ ] Webhook / event streaming to Claude

---

## 🤝 Contributing

Contributions are welcome. Open an issue or PR. For larger changes, open a discussion first so we can agree on direction.

---

## 📝 License

GPL v2 or later — same as WordPress itself.

---

## 👤 Author

Built and maintained by **[Awais Anwar](https://github.com/awaisanwar104)** — founder of [Build Your Vision](https://buildyourvision.co), a web development agency specializing in WordPress, SEO, and custom integrations.

If this plugin helps you, consider ⭐ starring the repo, sharing it with other WordPress folks, or [sponsoring the project](../../sponsors).

---

## 🌐 Links

- Website: [claudewpmcp.com](https://claudewpmcp.com) *(coming soon)*
- Model Context Protocol: [modelcontextprotocol.io](https://modelcontextprotocol.io)
- Claude: [claude.ai](https://claude.ai)
