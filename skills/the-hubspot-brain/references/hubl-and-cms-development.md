# HubL and CMS development
As of 2026-11-02; verified against developers.hubspot.com. Items marked **(practice)** are established HubSpot developer
conventions not spelled out verbatim on the cited page; items marked **(verify)** could not be confirmed on the current
docs and must be checked before you rely on them. Tier gates not covered here live in `references/hubs-and-features.md`.

HubL is HubSpot's server-side templating language, derived from Jinja2 via the Java port **Jinjava**. It is NOT Jinja2: no custom
tags/extensions, no `{% with %}` scoping, no `break`/`continue`, limited Python semantics, a fixed set of filters/functions/tags, and per-page call limits on data functions.

## Table of contents
1. [How to answer HubL/CMS requests](#1-how-to-answer-hublcms-requests)
2. [Common tasks → recipes](#2-common-tasks--recipes): [HubDB listing module](#21-hubdb-driven-listing-module-with-a-filter) ·
   [programmable email](#22-programmable-email-with-crm_objects-and-fallbacks) · [recursive menu](#23-recursive-menu-macro) ·
   [blog listing](#24-blog-listing-with-pagination) · [dnd template](#25-drag-and-drop-page-template-skeleton) ·
   [serverless + fetch](#26-serverless-function-plus-fetch-from-a-module) · [theme.json + theme field](#27-themejson-and-a-theme-field-used-in-css)
3. [HubL language basics](#3-hubl-language-basics) · 4. [Filters](#4-filters) · 5. [Functions](#5-functions) · 6. [Templates](#6-templates)
7. [Modules and themes](#7-modules-and-themes) · 8. [HubDB, CRM data and dynamic pages](#8-hubdb-crm-data-and-dynamic-pages) ·
   9. [Serverless functions](#9-serverless-functions) · 10. [Multi-language](#10-multi-language)
11. [CLI, developer projects and UI extensions](#11-cli-developer-projects-and-ui-extensions) ·
    12. [Caching, prerendering and performance](#12-caching-prerendering-and-performance)
13. [Gotchas and anti-patterns](#13-gotchas-and-anti-patterns) · 14. [Debugging and pre-ship checklist](#14-debugging-and-pre-ship-checklist) ·
    15. [Sources](#15-sources)

## 1. How to answer HubL/CMS requests
1. **Ask which asset type** unless obvious: module, page template, theme, email template / programmable email, HubDB
   (dynamic) page, blog template, serverless function, UI extension. File layout, allowed tags and tier gate differ for
   each.
2. **Name the tier gate in one line.** HubDB and HubDB dynamic pages: Content Hub Professional/Enterprise. CRM-object
   dynamic pages: standard objects Pro/Enterprise, custom objects Enterprise. CRM data on *public* pages: only
   `product`, `marketing_event` and custom objects (custom objects need Content Hub Enterprise);
   contacts/companies/deals/tickets render only on password- or membership-protected pages. Programmable email:
   Marketing Hub Professional/Enterprise. Projects-based serverless with public endpoints: Content Hub Enterprise
   (Design-Manager `.functions` folders: verify tier in `hubs-and-features.md`). Memberships and multi-language: tier
   table in `hubs-and-features.md`.
3. **Ship complete files together**: module = `fields.json` + `module.html` (+ `module.css`, `module.js`, `meta.json`);
   template = annotations block + required includes; serverless = `serverless.json` + handler. Put the path above each
   snippet (`my-theme/modules/hero.module/module.html`).
4. **State the escaping policy**: HubL does not auto-escape; rich text prints raw HTML; everything from the CRM, HubDB
   text, query strings or contact properties is escaped by context (`|escape_html`, `|escape_attr`, `|escape_url`,
   `|escape_js`, `|sanitize_html`).
5. **Budget data calls**: 10 per function family per page/email, never inside loops, fetched once into a `set` and
   filtered in memory.
6. **Say what breaks caching**: `request.*`, `contact`, `request_contact`, `today()`, `local_dt`,
   `personalization_token()` make the page partially prerendered. Keep them in one small module.
7. **Give the test path**: `?hsDebug=true` on the live page (warnings, call limits, timing), Design Manager "Show
   output", module previewer with mock data, `hs cms lint`, `hs cms function logs --follow`.
8. Write HubL, not Jinja (section 13): no `break`, no `with`, dict printing is `{k=v}`, `~` concatenates, `set` inside a
   loop does not leak out.

## 2. Common tasks → recipes
Each recipe is runnable as written. Adjust field names and paths; keep the escaping and the call budget.
### 2.1 HubDB-driven listing module with a filter
Tier: Content Hub Professional/Enterprise. One `hubdb_table_rows` call, filter in memory. The optional URL filter
references `request.query_dict`, which turns off full prerendering (section 12).

`my-theme/modules/hubdb-listing.module/meta.json`
```json
{ "label": "HubDB listing", "content_types": ["SITE_PAGE", "LANDING_PAGE"], "is_available_for_new_content": true }
```
`my-theme/modules/hubdb-listing.module/fields.json`
```json
[
  { "name": "table", "label": "HubDB table", "type": "hubdbtable", "default": null, "required": true,
    "help_text": "Columns: name (text), category (select), summary (richtext), image (image), link (url), event_date (date)" },
  { "name": "category", "label": "Only show category (option name, empty = all)", "type": "text", "default": "" },
  { "name": "max_rows", "label": "Max rows", "type": "number", "display": "text", "min": 1, "max": 1000, "default": 12 },
  { "name": "allow_url_filter", "label": "Allow ?category= in the URL (disables full page caching)",
    "type": "boolean", "display": "toggle", "default": false },
  { "type": "group", "name": "styles", "label": "Styles", "tab": "STYLE", "children": [
      { "name": "columns", "label": "Columns", "type": "number", "display": "slider", "min": 1, "max": 4, "default": 3 } ] }
]
```
`my-theme/modules/hubdb-listing.module/module.html`
```jinja
{# One backend call; limit and ordering happen server-side in the query string (section 8.1). #}
{% set query = "orderBy=name&limit=" ~ module.max_rows %}
{% set rows = hubdb_table_rows(module.table, query) if module.table else [] %}
{% set wanted = module.category %}
{% if module.allow_url_filter and request.query_dict.category is defined %}
  {% set wanted = request.query_dict.category %}
{% endif %}
{% if is_in_editor and not module.table %}{% editor_placeholder %}{% endif %}   {# (practice) #}

<section id="{{ name }}" class="hubdb-listing" style="--cols: {{ module.styles.columns }}">
  {% if wanted %}<p class="hubdb-listing__filter">Filter: {{ wanted|escape_html }}</p>{% endif %}
  <ul class="hubdb-listing__grid">
  {% for row in rows %}
    {# select column: row.category.name / .label / .id; no break/continue in HubL, so guard with if #}
    {% if not wanted or (row.category and row.category.name == wanted) %}
    <li>
      {% if row.image.url %}<img src="{{ resize_image_url(row.image.url, 0, 0, 600)|escape_url }}" alt="{{ row.image.altText|escape_attr }}" loading="lazy">{% endif %}
      <h3>{% if row.link %}<a href="{{ row.link|escape_url }}">{{ row.name|escape_html }}</a>{% else %}{{ row.name|escape_html }}{% endif %}</h3>
      {% if row.event_date %}<time>{{ row.event_date|format_date("long", "Europe/Berlin", "de-DE") }}</time>{% endif %}
      <div>{{ row.summary|sanitize_html("FORMATTING") }}</div>   {# richtext column prints HTML: allowlist instead of raw #}
    </li>
    {% endif %}
  {% else %}
    <li>No entries yet.</li>
  {% endfor %}
  </ul>
</section>
{% require_css %}
<style>#{{ name }} .hubdb-listing__grid { display:grid; grid-template-columns:repeat(var(--cols),1fr); gap:1.5rem; list-style:none; padding:0; }</style>
{% end_require_css %}
```
`module.css`/`module.js` cannot contain HubL, so the field-driven column count goes through `{% require_css %}` plus
`#{{ name }}` **(practice)**. If the filter column is a known select, move the filter server-side: `"&category__eq=" ~
wanted` in the query string (section 8.1).
### 2.2 Programmable email with crm_objects and fallbacks
Tier: Marketing Hub Professional/Enterprise. Limits: 10 `crm_*` calls per email, max 100 objects per call (default 10).
Inline-safe CSS only; no JavaScript, no `dnd_area`, no `require_js`.

`marketing email → email template / body`
```jinja
{# 1 of max 10 data calls per email. formatting=false returns raw values so the filters get numbers. #}
{% set products = crm_objects("product", "limit=3&orderBy=-price", "name,price,description", false) %}
<table role="presentation" width="100%" cellpadding="0" cellspacing="0">
  <tr><td style="font-family:Arial,sans-serif;font-size:16px;">Hi {{ personalization_token("contact.firstname", "there") }},</td></tr>
  {% if products.results|length %}
    {% for p in products.results %}
    <tr><td style="font-family:Arial,sans-serif;padding:8px 0;">
      <strong>{{ p.name|escape_html }}</strong> – {{ p.price|default(0, true)|format_currency_value(locale="de-DE", currency="EUR", maxDecimalDigits=2) }}<br>
      {{ p.description|default("", true)|striptags|truncate(120) }}
    </td></tr>
    {% endfor %}
  {% else %}
    {# Fallback: empty query result or call limit exceeded (empty result + hsDebug warning) #}
    <tr><td style="font-family:Arial,sans-serif;">Browse our current catalogue on the website.</td></tr>
  {% endif %}
</table>
```
Recipient-specific data (e.g. their deals): `crm_associations(<contact id>, "HUBSPOT_DEFINED", 4, "limit=3",
"dealname,amount")` (contact→deal type ID 4). The record ID in email context is `contact.hs_object_id` **(verify)**;
wrap in `{% if contact and contact.hs_object_id %}` and give the `else` branch real content, because test sends and
previews may have no contact.
### 2.3 Recursive menu macro
`menu()` is a data call (10 per page). Node attributes: `label`, `url`, `pageId`, `contentGroupId`, `parentNode`,
`children`, `activeBranch`, `activeNode`, `level`, `pageTitle`, `slug`, `linkTarget`. Max macro recursion depth is 20.

`my-theme/modules/nav.module/fields.json`
```json
[ { "name": "menu_field", "label": "Menu", "type": "menu", "default": null } ]
```
`my-theme/modules/nav.module/module.html` **(practice)**
```jinja
{% macro render_menu(nodes) %}
<ul>
{% for node in nodes %}
  <li class="{{ 'active' if node.activeNode }} {{ 'active-branch' if node.activeBranch }}">
    <a href="{{ node.url|escape_url }}" {% if node.linkTarget %}target="{{ node.linkTarget|escape_attr }}"{% endif %}>{{ node.label|escape_html }}</a>
    {% if node.children %}{{ render_menu(node.children) }}{% endif %}
  </li>
{% endfor %}
</ul>
{% endmacro %}
{% set nav = menu(module.menu_field) %}     {# one call; menu("default") or menu(123456) also work #}
<nav id="{{ name }}" aria-label="Main">{{ render_menu(nav.children) }}</nav>
```
`menu(menu_id, root_type, root_key)` takes `root_type` = `site_root`, `top_parent`, `parent`, `page_id`, `page_name`,
`breadcrumb` to start the tree from a sub-node.
### 2.4 Blog listing with pagination
`my-theme/templates/blog-listing.html`
```jinja
<!-- templateType: blog_listing  isAvailableForNewContent: true  label: Blog listing -->
{% extends "./layouts/base.html" %}
{% block body %}
  <h1>{{ group.public_title }}</h1>
  {% if tag %}<p>Tag: {{ tag.name|escape_html }}</p>{% endif %}                        {# tag listing view #}
  {% if blog_author %}<p>Author: {{ blog_author.display_name|escape_html }}</p>{% endif %}
  {% for content in contents %}
    <article>
      {% if content.featured_image and group.use_featured_image_in_summary %}
        <img src="{{ content.featured_image|escape_attr }}" alt="{{ content.featured_image_alt_text|escape_attr }}" loading="lazy">
      {% endif %}
      <h2><a href="{{ content.absolute_url }}">{{ content.name|sanitize_html }}</a></h2>
      <time>{{ content.publish_date|format_date("long", local_time_zone, "de-DE") }}</time>
      <p>{{ content.post_list_content|striptags|truncate(160) }}</p>
    </article>
  {% endfor %}
  {% if contents.total_page_count > 1 %}
    <nav class="pagination">
      {% if current_page_num > 1 %}<a href="{{ blog_page_link(current_page_num - 1)|escape_url }}">Prev</a>{% endif %}
      <span>{{ current_page_num }} / {{ last_page_num }}</span>
      {% if current_page_num < last_page_num %}<a href="{{ blog_page_link(next_page_num)|escape_url }}">Next</a>{% endif %}
    </nav>
  {% endif %}
{% endblock %}
```
Listing variables: `contents`, `contents.total_count`, `contents.total_page_count`, `current_page_num`, `next_page_num`,
`last_page_num`, `simple_list_page`, `archive_list_page`, `tag`, `blog_author`, `group` (= `blog`). Post template:
section 6.7.
### 2.5 Drag-and-drop page template skeleton
A non-selectable base layout plus a page template that extends it. `dnd_area` is for page templates only (not blog post,
not email) and must never sit inside a module.

`my-theme/templates/layouts/base.html`
```jinja
<!-- templateType: page  isAvailableForNewContent: false -->
<!doctype html>
<html lang="{{ html_lang }}" {{ html_lang_dir }}>
<head>
  <meta charset="utf-8"><title>{{ page_meta.html_title }}</title><meta name="description" content="{{ page_meta.meta_description }}">
  {{ standard_header_includes }}        {# required: combined CSS, viewport meta, head HTML #}
</head>
<body class="{{ builtin_body_classes }}">
  {% global_partial path="../../partials/header.html" %}
  {% block body %}{% endblock body %}
  {% global_partial path="../../partials/footer.html" %}
  {{ standard_footer_includes }}        {# required: tracking code, module JS #}
</body></html>
```
`my-theme/templates/home.html`
```jinja
<!-- templateType: page  isAvailableForNewContent: true  label: Home  screenshotPath: ../images/template-previews/home.png -->
{% extends "./layouts/base.html" %}
{% block body %}
{% dnd_area "dnd_area" class="body-container" label="Main section" %}
  {% dnd_section full_width=false, max_width=1200, vertical_alignment="MIDDLE",
      padding={"top": 80, "bottom": 80, "left": "1em", "right": "1em"},
      background_color="#F7F7F7" %}                 {# one of background_color | background_image | background_linear_gradient #}
    {% dnd_column offset=0, width=6 %}
      {% dnd_row %}
        {% dnd_module path="../modules/hero.module", offset=0, width=12, horizontal_alignment="CENTER",
            heading="Default heading" %}            {# field defaults by name; reserved names via fields={...} #}
        {% end_dnd_module %}
      {% end_dnd_row %}
    {% end_dnd_column %}
    {% dnd_column offset=6, width=6 %}
      {% dnd_row %}
        {% dnd_module path="@hubspot/rich_text", offset=0, width=12 %}{% module_attribute "html" %}<h2>Hello</h2>{% end_module_attribute %}{% end_dnd_module %}
      {% end_dnd_row %}
    {% end_dnd_column %}
  {% end_dnd_section %}
{% end_dnd_area %}
{% endblock %}
```
Default content in the `dnd_area` body applies only when a page is created; later template changes do not update
existing pages.
### 2.6 Serverless function plus fetch from a module
Tier: section 1. Limits and CLI: section 9. Secrets via `hs secrets add HUBSPOT_PRIVATE_APP_TOKEN`; never log or return them.

`my-theme/my-functions.functions/serverless.json`
```json
{ "runtime": "nodejs20.x", "version": "1.0",
  "environment": { "GLOBAL_KEY": "value" }, "secrets": ["HUBSPOT_PRIVATE_APP_TOKEN"],
  "endpoints": { "events":        { "file": "events.js", "method": "GET" },
                 "events/update": { "file": "update.js", "method": ["POST"], "secrets": ["OTHER_SECRET"] } } }
```
`my-theme/my-functions.functions/events.js`
```js
// Preloaded: @hubspot/api-client, axios, request. Anything else must be bundled (webpack).
exports.main = async (context, sendResponse) => {
  const { accountId, params, body, headers, contact, limits } = context; // params: { key: [values] }
  const token = process.env.HUBSPOT_PRIVATE_APP_TOKEN;                   // secrets land in process.env
  const limit = Number((params.limit || ["5"])[0]);
  sendResponse({ statusCode: 200, headers: { "Content-Type": "application/json", "Cache-Control": "no-store" },
                 body: { ok: true, accountId, limit } });
};
```
`my-theme/modules/events.module/module.html`
```jinja
<div id="{{ name }}" class="events" data-endpoint="/_hcms/api/events?limit=5">Loading…</div>
{% require_js position="footer" %}
<script>
  (function () {
    var el = document.getElementById("{{ name }}");
    fetch(el.dataset.endpoint, { headers: { "Content-Type": "application/json" } }).then(function (r) { return r.json(); })
      .then(function (data) { el.textContent = data.ok ? "Loaded " + data.limit + " items" : "No data"; })
      .catch(function () { el.textContent = "Could not load events."; });
  })();
</script>
{% end_require_js %}
```
Full URL: `https://<connected-domain>/_hcms/api/events?portalid=<hubId>` (`portalid` needed in previews). POST:
`fetch("/_hcms/api/events/update", {method: "POST", headers: {"Content-Type": "application/json"}, body:
JSON.stringify({id: 1})})`. Same-origin only; HubSpot's CORS header cannot be changed.
### 2.7 theme.json and a theme field used in CSS
`theme.json` and the theme `fields.json` sit at the theme root. Theme fields are top-level groups (no STYLE tab) and are
read anywhere in the theme, CSS files included, as `{{ theme.<group>.<field> }}`.

`my-theme/theme.json`
```json
{ "label": "Cool Theme", "preview_path": "./templates/home.html", "screenshot_path": "./images/templates/homepage.jpg",
  "enable_domain_stylesheets": false, "version": "1.0",
  "author": { "name": "Your Agency", "email": "noreply@example.com", "url": "https://example.com/" },
  "documentation_url": "https://example.com/cool-theme/documentation", "example_url": "https://example.com/cool-theme/demo",
  "license": "./license.txt", "is_available_for_new_content": true }
```
`my-theme/fields.json`
```json
[
  { "type": "group", "name": "global_colors", "label": "Global colors", "children": [
      { "name": "primary", "label": "Primary", "type": "color", "default": { "color": "#26ff55", "opacity": 100 },
        "inherited_value": { "property_value_paths": { "color": "brand_settings.primaryColor" } } } ] },
  { "type": "group", "name": "typography", "label": "Typography", "children": [
      { "name": "h1_font", "label": "H1", "type": "font",
        "default": { "font": "Helvetica", "font_set": "DEFAULT", "size": 40, "size_unit": "px", "color": "#000000", "styles": { "font-weight": "700" } } } ] }
]
```
`my-theme/css/theme-overrides.css` (CSS files in a theme are rendered through HubL)
```css
:root { --primary: {{ theme.global_colors.primary.color }}; }
h1 { font-family: {{ theme.typography.h1_font.font }}; font-size: {{ theme.typography.h1_font.size }}{{ theme.typography.h1_font.size_unit }};
     color: {{ theme.typography.h1_font.color }}; font-weight: {{ theme.typography.h1_font.styles.font-weight }}; }
```
Module fields can inherit from theme fields: `"inherited_value": {"property_value_paths": {"color":
"theme.global_colors.primary.color"}}`. Brand settings (read-only): `brand_settings.primaryColor.hex`,
`.secondaryColor.hex`, `.accentColor1.hex`, `.colors[0..19].hex`, `.primaryLogo.src/.alt/.width`, `brand_settings.logo`
(domain logo, falls back to primary). Favicon brand variables cannot be used in `fields.json`.

## 3. HubL language basics
Source: https://developers.hubspot.com/docs/reference/cms/hubl/variables-macros-syntax (plus the overview,
if-statements, loops and operators pages listed in section 15).
### 3.1 Delimiters, variables, `do`
```jinja
{{ variable }}   {% set x = 1 %}   {# comment – never rendered; do not nest comments #}
{% set string_var = "a string" %}  {% set bool_var = True %}  {% set int_var = 53 %}
{% set seq_var = ["Item 1", "Item 2"] %}  {% set dict_var = {"name": "Item Name", "price": "$20"} %}
{{ dict_var.price }}  {{ dict_var["price"] }}  {{ seq_var[0] }}
{% set slug = content.name|lower|replace(" ", "-") %}
{% do seq_var.append("Item 3") %}  {% do dict_var.update({"ebook": "yes"}) %}   {# mutate without printing #}
```
- Variable names: single words or `snake_case`; **hyphens are not allowed**.
- Printing a dict outputs Java-style `{name=Item Name, price=$20}`, not JSON. Use `|tojson`.
- Undefined variables render as empty string (no error). Use `|default()` or `is defined`.
- List methods: `append`, `extend`, `insert`, `pop`, `clear`, `copy`, `count`, `index`, `reverse`. Dict methods:
  `update`, `put`, `items()`, `keys()`, `values()`.
### 3.2 Conditionals
```jinja
{% if number <= 2 %}small{% elif number <= 4 %}medium{% else %}large{% endif %}
{% unless module.html %}<h1>Under construction</h1>{% endunless %}   {# inverse of if; else yes, elif no #}
{% set color = "Blue" if is_blue is truthy else "Red" %}
<a href="x.pdf" {{ "download" if dl }}>Download</a>                  {# inline if without else #}
{{ is_blue is truthy ? "blue" : "red" }}                              {# ternary #}
```
Gotcha: a bare `{% if my_var %}` on a module exported with `export_to_template_context=True` tests whether the **module
is defined**, not whether it has a value. Use `widget_data.my_module.value`.
### 3.3 Operators, tests, truthiness
| Category | Operators |
|---|---|
| Math | `+ - * / % // **` (`+` is numeric; use `~` to concatenate strings) |
| Comparison | `== != > >= < <=` (also `eq ne gt gte lt lte`) |
| Logic / other | `and`, `or`, `not`, `is`, `( )`, `? :` ternary, `in` (membership), `~` (concat), `|` (filter) |

Expression tests (`is …`): `boolean`, `containing`, `containingall`, `defined`, `undefined`, `divisibleby`, `equalto`,
`even`, `odd`, `float`, `integer`, `number`, `iterable`, `sequence`, `mapping`, `string`, `lower`, `upper`, `none`,
`sameas`, `string_containing`, `string_startingwith`, `truthy`, `within`.
```jinja
{% if my_var is defined and my_var is not none %}…{% endif %}
{% if request.path is string_startingwith "/de/" %}…{% endif %}
{% if 2 is within [1, 2, 3] %}…{% endif %}   {% if loop.length is divisibleby 3 %}…{% endif %}
```
Falsy: `false`, `0`, `""`, empty list/dict, `none`/`null`, undefined. `is truthy` forces boolean evaluation;
`"false"|bool` converts strings.
### 3.4 Loops
```jinja
{% for item in items %}{{ loop.index }} {{ item }}{% endfor %}
{% for key, val in dict_var.items() %}{{ key }}: {{ val }}{% endfor %}   {# dicts: .items() #}
{% for x in range(0, 5) %}{{ loop.index }}{% endfor %}                   {# range max 1,000 values #}
{% for content in contents %}<div class="{% cycle "odd","even" %}">…</div>{% endfor %}
{% for p in contents|selectattr("featured_image") %}…{% endfor %}        {# filter instead of continue #}
{% for p in posts[:3] %}…{% endfor %}                                    {# slice instead of break #}
```
`loop.index` (1-based), `loop.index0`, `loop.first`, `loop.last`, `loop.length`, `loop.revindex`, `loop.revindex0`,
`loop.depth`, `loop.depth0`, `loop.cycle`.
- **No `break`/`continue`.** Filter the sequence first or guard with `if`.
- **Scope**: `set` inside a loop is not visible outside. Mutate an outer dict instead: `{% set obj = {val: 0} %}{% for i
  in range(0, 10) %}{% do obj.update({val: obj.val + i}) %}{% endfor %}{{ obj.val }}` or use `namespace()` (section
  5.5).
- HubL tags inside loops need `unique_in_loop=True`: `{% icon name="{{ item.name }}", unique_in_loop=True %}`.
### 3.5 Macros, call blocks, import, include, raw, whitespace
```jinja
{% macro trans(value) -%}-webkit-transition: {{ value }}; transition: {{ value }};{%- endmacro %}
a { {{ trans("all .2s ease-in-out") }} }
{% macro render_dialog(title, class) %}
<div class="{{ class }}"><h2>{{ title }}</h2><div class="contents">{{ caller() }}</div></div>
{% endmacro %}
{% call render_dialog("Hello World", "greeting") %}<p>Body</p>{% endcall %}
{% import "../partials/my_macros.html" as mc %}{{ mc.header("h1", "My page title") }}
{% from "../partials/my_macros.html" import footer %}{{ footer("h2", "info") }}
{% include "../partials/sidebar.html" %}        {# relative or Design-Manager-absolute path #}
{% raw %}{{ not parsed – for Vue/Handlebars }}{% endraw %}
{%- set x = 1 -%}  {{- x -}}  {#- comment -#}   {# "-" trims whitespace on that side #}
```
Max macro recursion depth: 20. A macro's output is a string; it is auto-escaped if printed inside an attribute context,
usually fine for HTML. Debug values with `{{ var|pprint }}` (shows the type) or `{{ module|tojson }}`.

## 4. Filters
Source: https://developers.hubspot.com/docs/reference/cms/hubl/filters Syntax `{{ value|filter(arg1, arg2) }}`, chained
left to right; keyword args where the doc shows them (`format_currency_value(locale='en-GB', currency='EUR')`).
### 4.1 Strings
| Filter | Purpose / example | Note |
|---|---|---|
| `capitalize`, `lower`, `upper`, `title`, `trim` | case and whitespace | |
| `truncate(length, breakword=false, end="...")` | cut by characters, `{{ s|truncate(40) }}` | default 255 **(verify)** |
| `truncatehtml(length, end, breakword)` | cut HTML keeping tags balanced | |
| `striptags`, `wordcount`, `wordwrap(width)` | remove tags; count words (strip tags first); wrap | |
| `replace("old", "new", count)`, `regex_replace("[^a-zA-Z]", "")`, `cut(" substring")` | replace / RE2 regex / remove | |
| `split(";", limit)`, `join("|")`, `join(delimiter, attribute)` | string ↔ list | |
| `format(a, b)`, `center`, `indent(width, first)` | printf-style `"Hi %s %s"`; padding | |
| `urlize(length, nofollow, target)` | linkify URLs | |
| `string`, `md5`, `convert_rgb` | to string; hash; `"#ffffff"` → `255, 255, 255` | |
| `render` | evaluate HubL inside a string, then continue the chain | |

### 4.2 Escaping and safety
HubL does **not** auto-escape printed variables; rich text fields print HTML as-is. Escape user, CRM and query data by
context. HubSpot's own default modules use `|sanitize_html`, `|escape_attr`, `|escape_url`.

| Filter | Context |
|---|---|
| `escape_html` | HTML text (`<` → `&lt;`); `|escape` is the older alias **(verify)**, prefer `escape_html` |
| `escape_attr` | inside HTML attributes: `alt="{{ s|escape_attr }}"` |
| `escape_js` | inside `<script>` strings |
| `escape_url` | `href="{{ s|escape_url }}"`, sanitizes `javascript:` etc. |
| `escapejson`, `escape_jinjava` | inside a JSON string value; turns `{`/`}` into safe sequences |
| `forceescape`, `unescape_html` | escape even if marked safe; entities → characters |
| `sanitize_html("IMAGES")` | allowlist: `FORMATTING`, `BLOCKS`, `STYLES`, `LINKS`, `TABLES`, `IMAGES`, `STRIP` |
| `safe` | mark as safe, no escaping (`{{ content.post_list_content|safe }}`) |
| `xmlattr` | `<div {{ attrs_dict|xmlattr }}>` |

### 4.3 Numbers, JSON, URLs, misc
Numbers: `abs`, `add(n)`, `divide(n)`, `multiply(n)`, `root(n)`, `log(base)`, `round(precision, "common"|"ceil"|"floor")`,
`int(default)`, `float(default)`, `bool`, `divisible(n)`, `filesizeformat(binary)`, `format_number(locale, maxDecimalDigits)`,
`format_currency_value(locale, currency, minDecimalDigits, maxDecimalDigits)` (`format_currency` is deprecated),
`sum(attribute, return_if_nothing)`. Misc: `tojson`, `fromjson`, `urlencode`, `urldecode`, `pprint`,
`default(value, truthy=false)`, `ipaddr`, `geo_distance(lat, lng, "mi"|"km")`.
```jinja
{{ 52.5|round(0, "floor") }}  {{ "12"|int + 17 }}  {{ 1000|format_number("de-DE") }}
{{ 100|format_currency_value(locale="de-DE", currency="EUR", maxDecimalDigits=2) }}  {{ items|sum(attribute="price") }}
{{ module.data|tojson }}   {% set obj = '{"a":1}'|fromjson %}   {{ row.location|geo_distance(37.34, -122.03, "mi") }}
{{ my_var|default("fallback") }}   {# replaces UNDEFINED only #}     {{ my_var|default("fallback", true) }}   {# also falsy/empty #}
```
### 4.4 Dates and times
Timestamps in HubSpot (`publish_date`, date fields, HubDB dates) are **milliseconds**. Compare with `|unixtimestamp`.
`today()`, `local_dt`, `unixtimestamp()` are functions (section 5.5).

| Filter | Example |
|---|---|
| `format_date(format, timeZone, locale)` | `{{ content.publish_date|format_date("long", "Europe/Berlin", "de-DE") }}` |
| `format_datetime(format, timeZone, locale)`, `format_time(...)` | format = `short|medium|long|full` or a Java DateTimeFormatter pattern (`"dd.MM.yyyy HH:mm"`) |
| `datetimeformat("%B %e, %Y")` | **deprecated** strftime-style; replace with `format_datetime` |
| `unixtimestamp`, `strtotime("yyyy-MM-dd'T'HH:mm:ssZ")`, `strtodate("M/d/yy")` | ms since epoch; string → datetime / date |
| `plus_time(n, "days")`, `minus_time(n, "months")`, `between_times(end, "days")` | units: seconds, minutes, hours, days, weeks, months, years; `{{ begin|between_times(end, "days") }}` |

### 4.5 Lists, dicts, sequences
| Filter | Example |
|---|---|
| `length`, `first`, `last`, `reverse`, `list`, `unique(attr)` | `{{ items|length }}` (also strings/dicts) |
| `sort(reverse, case_sensitive, attribute)` | `{% for p in posts|sort(False, False, "name") %}` |
| `dictsort(case_sensitive, sort_by)` | yields (key, value); `sort_by` = `"key"` or `"value"` |
| `batch(linecount, fill_with)`, `slice(slices, filler)` | `{% for row in rows|batch(3, " ") %}`; split into N lists |
| `groupby("attribute")` | `{% for g in contents|groupby("blog_post_author") %}{{ g.grouper }} {{ g.list }}{% endfor %}` |
| `map("filter")`, `map(attribute="x")`, `select("test")`, `reject("test")` | `{{ posts|map(attribute="name") }}`, `{{ nums|select("even") }}` |
| `selectattr("attr", "test", value)`, `rejectattr(...)` | `{{ rows|selectattr("make", "equalto", "tesla") }}`, `{{ posts|selectattr("featured_image") }}` |
| `shuffle`, `random` | evaluated at serve time → page partially prerendered |
| `union`, `intersect`, `difference`, `symmetric_difference`, `attr("name")` | set operations on lists; `{{ content|attr("absolute_url") }}` |

## 5. Functions
Source: https://developers.hubspot.com/docs/reference/cms/hubl/functions Data functions hit backend services and have
per-page/per-email call limits. Exceeding a limit returns an empty result and logs a warning visible with
`?hsDebug=true`.
### 5.1 Blog
| Function | Purpose | Limit |
|---|---|---|
| `blog_recent_posts(blog, limit)` | `blog_recent_posts("default", 5)`; blog = `"default"` or ID | 200 posts, 10 calls/page |
| `blog_popular_posts(blog, limit=10, tag_slugs=[], time_frame, logical_operator)` | time frames `popular_all_time`, `popular_past_year`, `popular_past_six_months`, `popular_past_month` | 200 posts, cached 6 h |
| `blog_recent_tag_posts(blog, tag_slug_or_list, limit, logical_operator)` | up to 10 tags, `"AND"`/`"OR"` | 100 posts |
| `blog_recent_author_posts(blog, author_slug, limit)` | `blog_recent_author_posts("default", content.blog_post_author.slug, 5)` | 200 |
| `blog_authors(blog, limit)`, `blog_tags(blog, limit)`, `blog_by_id(id)`, `blog_total_post_count(blog)` | authors; tags sorted by post count; blog object; count | 250 / 10 calls |
| `blog_all_posts_url`, `blog_author_url(blog, slug)`, `blog_tag_url(blog, slug)`, `blog_page_link(n)`, `blog_post_archive_url(blog, y, m, d)` | URL builders | |

There is no `blog_post_by_id`; use `content_by_id(id)`.
### 5.2 Content, menus, assets
| Function | Purpose | Limit |
|---|---|---|
| `content_by_id(id)`, `content_by_ids([ids])` | page/post object; dict keyed by ID, up to 100 IDs | 10 calls/page, 20/email |
| `menu(menu_id, root_type, root_key)` | navigation tree (recipe 2.3) | 10 calls |
| `get_asset_url("../css/main.css")`, `module_asset_url(name)` | Design Manager path → CDN URL with cache-busting; file attached to the module | |
| `resize_image_url(url, width, height, length, upscale, upsize)` | File Manager images only; >4096 px not resized; at least one dimension | |
| `get_public_template_url_by_id(id)`, `file_by_id(id)`, `files_by_ids([ids])` | template URL; File Manager metadata | 10 calls |
| `cta(guid, align)` | legacy CTA, `cta("ccd39b7c-…", "justifycenter")` | 10 calls |
| `personalization_token("contact.firstname", "there")`, `require_personalization_properties(contact_properties=[...])` | token with fallback (disables full prerender); signed personalization URL | |
| `follow_me_links()`, `include_default_custom_css(True)`, `oembed({url:..., max_width:...})` | social links from settings; legacy primary CSS; oembed (emails only) | |
| `topic_cluster_by_content_id(content.id)`, `flag_content_for_access_check(content.id)` | pillar/topic data; memberships | 10 calls |

### 5.3 HubDB (Content Hub Professional/Enterprise)
| Function | Example |
|---|---|
| `hubdb_table_rows(table_id_or_name, query)` | `hubdb_table_rows(1546258, "years_at_company__gt=3&orderBy=count&limit=1500")` |
| `hubdb_table_row(table, row_id)` | `hubdb_table_row(1548264, 6726439331)` |
| `hubdb_table(table)`, `hubdb_table_column(table, column_id_or_name)` | metadata `id, name, columns, row_count, published_at, updated_at`; column `label, type, options, foreignIds` |

Limits: 10 `hubdb_table_rows` calls/page; default max 1,000 rows per call (raise with `limit=`); 10,000 rows/table; 250
columns; 1,000 tables/account; 10 dynamic pages per table. Query syntax: section 8.1.
### 5.4 CRM
Source also: https://developers.hubspot.com/docs/cms/start-building/features/data-driven-content/crm-objects

| Function | Signature |
|---|---|
| `crm_object(object_type, query_or_id, properties, formatting)` | `crm_object("contact", 123)`, `crm_object("product", "name=Widget", "name,price")` – first match |
| `crm_objects(object_type, query_or_ids, properties, formatting)` | `crm_objects("contact", "firstname__not_null=&limit=3", "firstname,lastname")` – returns `{total, results}` |
| `crm_associations(id, category, type_id, query, properties, formatting)` | `crm_associations(847943847, "HUBSPOT_DEFINED", 2, "limit=3&orderBy=email", "firstname,email", false)` |
| `crm_property_definition(object_type, property)`, `crm_property_definitions(object_type, "a,b")` | `.label`, `.type`, `.options` |

- Limits: 10 calls per page and per email; max 100 objects per `crm_objects`/`crm_associations` call (default 10).
- Object type names are **case-sensitive**: `contact`, `company`, `deal`, `ticket`, `quote`, `line_item`, `product`,
  `marketing_event`, or a custom object FQN like `p12345678_car` (or `2-123456` objectTypeId).
- **Public pages** may only query `product`, `marketing_event` and custom objects (Content Hub Enterprise). `contact`,
  `company`, `deal`, `ticket`, `quote`, `line_item` return data **only on password-protected or membership pages**; on
  public pages they return nothing.
- Query string: `property__operator=value` (`__eq`, `__ne`, `__gt`, `__gte`, `__lt`, `__lte`, `__contains`,
  `__not_null`, `__is_null`, `__in`) plus `limit=`, `offset=`, `orderBy=` (`-` for desc).
- Records expose properties directly (`record.firstname`), not under `.properties`. `formatting=true` (default) formats
  dates and enumeration labels; pass `false` for raw values.
- Association type IDs (HUBSPOT_DEFINED): contact→company 1, company→contact 2, deal→contact 3, contact→deal 4,
  deal→company 5, company→deal 6 (confirm via the Associations API). Custom labels: `"USER_DEFINED"`.
### 5.5 Dates, colors, misc
| Function | Purpose |
|---|---|
| `today(timezone="UTC")` | start of day, `today("Europe/Berlin")`; disables full prerender |
| `unixtimestamp(datetime)`, `to_local_time(ts)`, `format_datetime(date, format, tz, locale)` | `unixtimestamp(local_dt)`; function form of the filter |
| `range(start, stop, step)`, `type(x)` | max 1,000 values; `"Blog"`, `"str"`, `"list"`, `"dict"`, `"PyishDate"` … |
| `namespace({"k": v})` | mutable object: `{% set ns = namespace(count=0) %}{% set ns.count = ns.count + 1 %}` |
| `color_variant("#1EB6C3", -80)`, `color_contrast("#FFFFFF", "#273749", "AA")` | lighten/darken by offset (−255..255); WCAG check → true/false |
| `truncate(str, len, killwords, end)`, `locale_name("es", "en")`, `load_translations("../_locales", "fr", "en")` | function form of the filter; "Spanish"; map from `_locales/<lang>/messages.json` |
| `format_name`, `format_company_name`, `format_address`, `postal_location("02139", "US")` | i18n formatting; lat/long for US/CA/GB |
| `geo_distance(point, lat, lng, units)` | inside HubDB queries: `"geo_distance(loc,1.233,-5.678,mi)__lt=50"` |
| `require_css(url, {async: true})`, `require_js(url, "footer")`, `super()` | function forms (section 6.5); parent block content inside `{% block %}` |

`request_contact` is a **variable** (not a function): dict of the requesting contact, disables caching.

## 6. Templates
Source: https://developers.hubspot.com/docs/guides/cms/content/templates/overview (plus html-hubl-templates, dnd-areas,
standard-tags, variables pages; section 15).
### 6.1 Annotations (top of file, inside an HTML comment)
```html
<!--
  templateType: page
  isAvailableForNewContent: true
  enableDomainStylesheets: false
  label: Homepage
  screenshotPath: ../images/template-previews/home.png
-->
```
`templateType`: `page`, `email`, `blog_listing`, `blog_post`, `blog` (combined, discouraged), `error_page` (404/500),
`password_prompt_page`, `search_results_page`, `email_subscription_preferences_page`, `email_backup_unsubscribe_page`,
`email_subscriptions_confirmation_page`, `membership_login_page`, `membership_register_page`, `membership_reset_page`,
`membership_reset_request_page`, `global_partial`. Partials/layouts that must not be selectable: `templateType: page` +
`isAvailableForNewContent: false` (required variables are then not enforced). Reusable sections: `templateType: section` **(verify current docs)**.
### 6.2 Required includes, layouts, partials
Every selectable page/blog/system template must contain `{{ standard_header_includes }}` in `<head>` and `{{
standard_footer_includes }}` before `</body>` (with `<body class="{{ builtin_body_classes }}">`), or publishing fails.
Email templates do not use these (6.6). `{{ css_assets }}` **(verify)** is not in the current standard-tags docs; use
`standard_header_includes`. Layouts: `{% extends "./layouts/base.html" %}` + `{% block body %}…{% endblock %}` (recipe
2.5). Partials: `{% include "../partials/sidebar.html" %}` (editable per page), `{% global_partial
path="../partials/header.html" %}` (`templateType: global_partial`, shared content), `{% include
"/path/global_header.template.json" %}` (legacy global group).
### 6.3 Drag-and-drop areas
Page templates only (not blog post, not email). Nesting: `dnd_area > dnd_section > (dnd_column > dnd_row > …) |
dnd_module`. 12-column grid; HubSpot emits `row-fluid`, `span12` etc. and loads `@hubspot/theme/layout.css` via
`standard_header_includes`. Skeleton: recipe 2.5.
- `dnd_section` params: `full_width`, `max_width`, `vertical_alignment`, `padding`, `margin`, and exactly one of
  `background_color` (`"#FFF"`, `"rgba(0,0,0,.25)"` or `{r,g,b,a}`), `background_image={"backgroundPosition":
  "MIDDLE_CENTER", "backgroundSize": "cover", "imageUrl": "https://…"}`, `background_linear_gradient={"direction": "to
  bottom", "colors": ["#1EB6C3", "#2A2859"]}`.
- `dnd_module` params: `path`, `offset`, `width`, `horizontal_alignment` (`flexbox_positioning` deprecated). Field
  defaults by name; a field colliding with a reserved param (e.g. `width`) goes via `fields={width: "90"}`; style-tab
  values via `styles={...}`; nested defaults `fields={ "img": {"src": "https://…/a.jpg", "alt": "x"} }`.
- A `dnd_area` must not be placed inside a module. Default content applies only at page creation.
### 6.4 Module tags
```jinja
{% module "job_title" path="@hubspot/text", label="Job Title", value="Chief Morale Officer" %}
{% module "faqs" path="../modules/faq.module", label="FAQ", faq_group_title="Questions" %}
{% module_block module "rich" path="@hubspot/rich_text", label="Rich text" %}
  {% module_attribute "html" %}<p>Large default HTML</p>{% end_module_attribute %}
{% end_module_block %}
{% module "slides" path="../modules/slideshow.module", slides=[{"caption": "A", "image_url": "https://…/1.jpg"}] %}  {# repeater defaults #}
{% module "social" path="@hubspot/social_sharing", email={"default": true, "enabled": false} %}
{% module "product_names" path="@hubspot/text", value="all", export_to_template_context=True %}
{% if widget_data.product_names.value %}{{ widget_data.product_names.value }}{% endif %}   {# or content.widgets.product_names.body.value #}
```
- Default module paths start with `@hubspot/` (`rich_text`, `text`, `image`, `linked_image`, `logo`, `menu`,
  `simple_menu`, `form`, `cta`, `button`, `header`, `divider`, `video`, `blog_comments`, `blog_subscribe`,
  `post_listing`, `post_filter`, `social_sharing`, `language_switcher`, `search_input`, `search_results`,
  `membership_login`, …). Custom paths are relative to the file or absolute from the Design Manager root.
- Module names must be unique per template; modules cannot be nested inside modules.
- Legacy: `{% widget_block %}`/`{% widget_attribute %}`, `{% widget_container "flex" %}` (flexible column), standalone
  tags `{% text %}`, `{% rich_text %}`, `{% image_src %}`, `{% header %}`, `{% choice %}`, `{% boolean %}`, `{% color
  %}`, `{% logo %}`, `{% menu %}`, `{% form %}`, `{% cta %}` (`no_wrapper=True` strips the wrapper div). New work uses
  modules with fields.
- `{% related_blog_posts limit=3, tags="x,y" %}` works in any template.
### 6.5 Loading CSS/JS
```jinja
{{ require_css(get_asset_url("../css/main.css")) }}
{{ require_css("https://cdn.example.com/x.css", { async: true }) }}
{{ require_js(get_asset_url("../js/main.js"), "footer") }}                       {# "head" or "footer" (default) #}
{{ require_js(get_asset_url("../js/x.js"), { position: "head", defer: true, type: "module" }) }}
{% require_css %}<style>.hero{color:{{ module.color.color }}}</style>{% end_require_css %}   {# inline into <head>, deduped #}
{% require_js position="footer" %}<script>…</script>{% end_require_js %}
{% require_head %}<meta name="x" content="y"><link rel="preload" …>{% end_require_head %}
```
`require_css`/`require_js` dedupe identical URLs across modules; output lands in `standard_header_includes` /
`standard_footer_includes`. Module assets can also be declared in `meta.json` `css_assets`/`js_assets` (loaded only when
the module is on the page).
### 6.6 Email templates
Source: https://developers.hubspot.com/docs/guides/cms/content/templates/types/email-template-markup
```html
<!-- templateType: email -->
<!doctype html>
<html><head>
  <meta charset="utf-8"><title>{{ content.subject }}</title>
  <style type="text/css" id="hs-inline-css">td { font-family: Arial, sans-serif; }</style>   /* ONE #hs-inline-css block: rules are inlined */
  <style type="text/css">@media screen and (max-width: 650px) { .column { width: 100% !important; } }</style>   /* media queries: separate block */
</head>
<body style="margin:0;background:{{ background_color }}">
  <div id="preview_text" style="display:none!important">{% text "preview_text" label="Preview Text", value="", no_wrapper=True %}</div>
  {% if content.create_page %}<a href="{{ view_as_page_url }}">View in browser</a>{% endif %}
  <table width="{{ email_body_width }}"><tr><td class="column">
    {% content_attribute "email_body" %}{{ content.email_body }}{% end_content_attribute %}
  </td></tr></table>
  <p id="footer">{{ site_settings.company_name }}, {{ site_settings.company_street_address_1 }}, {{ site_settings.company_city }} {{ site_settings.company_zip }} {{ site_settings.company_country }}<br>
    <a href="{{ unsubscribe_link }}">Update email preferences</a> | <a href="{{ unsubscribe_link_all }}">Unsubscribe</a></p>
  {{ standard_footer_includes }}
</body></html>
```
Rules: CAN-SPAM footer variables (`site_settings.company_name`, `company_street_address_1`, `company_city`,
`company_state`, `office_location_name`) plus an unsubscribe link (`unsubscribe_link`, `unsubscribe_link_all`,
`unsubscribe_section` or `unsubscribe_anchor`). Any `<td>` whose class contains "column" is made responsive
automatically. No `dnd_area`, no `require_js`, no JavaScript. Email-only variables: `content.subject`,
`content.from_name`, `content.reply_to`, `content.email_body`, `view_as_page_url`, `subscription_name`,
`subscription_confirmation_url`, colour/font settings without the `site_settings.` prefix (`{{ primary_font }}`, `{{
primary_accent_color }}`). Modules used in emails need `"EMAIL"` in `content_types`. Personalization: `{{
contact.firstname }}` or `{{ personalization_token("contact.firstname", "there") }}`. `oembed()` works only in email.
Programmable email requires Marketing Hub Professional/Enterprise (recipe 2.2).
### 6.7 Blog post template
Source: https://developers.hubspot.com/docs/cms/start-building/building-blocks/templates/blog
```jinja
<!-- templateType: blog_post  label: Blog post -->
{% extends "./layouts/base.html" %}
{% block body %}
  <article>
    <h1>{{ content.name|sanitize_html }}</h1>
    {% for author in content.blog_author_list %}<a href="{{ blog_author_url(group.id, author.slug) }}">{{ author.display_name }}</a>{% if not loop.last %}, {% endif %}{% endfor %}
    {% for tag in content.tag_list %}<a href="{{ blog_tag_url(group.id, tag.slug) }}">{{ tag.name }}</a>{% endfor %}
    <div class="post-body">{{ content.post_body }}</div>
    {% if content.previous_post_slug %}<a href="{{ group.absolute_url }}/{{ content.previous_post_slug }}">{{ content.previous_post_name }}</a>{% endif %}
    {% if group.allow_comments %}{% module "comments" path="@hubspot/blog_comments" %}{% endif %}
  </article>
  {% set related = blog_recent_posts(group.id, 4)|rejectattr("id", "equalto", content.id) %}
  {% for post in related[:3] %}<a href="{{ post.absolute_url }}">{{ post.name }}</a>{% endfor %}
{% endblock %}
```
Post variables: `content.post_body`, `.post_summary`, `.post_list_content`, `.featured_image`,
`.featured_image_alt_text`, `.blog_post_author` (first author), `.blog_author_list`, `.tag_list` (`.name`, `.slug`),
`.comment_count`, `.next_post_slug/name`, `.previous_post_slug/name`, `.publish_date`. Blog post templates cannot
contain `dnd_area`. Combined `templateType: blog` uses `{% if is_listing_view %}` (discouraged). Listing template:
recipe 2.4.
### 6.8 System templates
| templateType | Required tag |
|---|---|
| `error_page` | none; used for 404 and 500 (`{{ error_code }}` **(verify)**) |
| `search_results_page` | `{% module "search_input" path="@hubspot/search_input" %}` + `{% module "search_results" path="@hubspot/search_results" %}` |
| `password_prompt_page` | `{% password_prompt "my_password_prompt" submit_button_text="Submit", bad_password_message="<p>Sorry, please try again.</p>" %}` |
| `email_subscription_preferences_page` | `{% email_subscriptions "email_subscriptions" %}` |
| `email_subscriptions_confirmation_page` | `{% email_subscriptions_confirmation "email_subscriptions_confirmation" %}` |
| `email_backup_unsubscribe_page` | `{% email_simple_subscription "email_simple_subscription" %}` |
| `membership_login_page` / `membership_register_page` | `{% member_login "my_login" %}` / `{% member_register "my_register" %}` |
| `membership_reset_request_page` / `membership_reset_page` | `{% password_reset_request "my_reset_request" %}` / `{% password_reset "my_reset" %}` |

`?hsDebug=true` is not supported on system pages.
### 6.9 Key variables (all templates)
`content` (`.name`, `.absolute_url`, `.slug`, `.publish_date`, `.updated`, `.created`, `.author_name`,
`.language.languageTag`, `.template_path`, `.campaign`, `.id`), `page_meta.html_title`, `page_meta.meta_description`,
`page_meta.canonical_url`, `site_settings.*`, `hub_id`/`portal_id`, `local_dt`, `local_time_zone`, `year`,
`favicon_link`, `company_domain`, `html_lang`, `html_lang_dir`, `contact`/`account` (known visitor, disables caching),
`request_contact.is_logged_in`, `request_contact.list_memberships`, `request.path`, `.domain`, `.full_url`,
`.query_dict`, `.query`, `.cookies`, `.headers`, `.referrer`, `.remote_ip`, `.scheme`, `is_in_editor`,
`is_in_previewer`, `is_in_page_editor`, `is_in_hs_app`, `is_in_module_previewer`, `dynamic_page_hubdb_row`,
`dynamic_page_hubdb_table_id`, `dynamic_page_route_level`, `dynamic_page_crm_object`,
`dynamic_page_crm_object_type_fqn`.

## 7. Modules and themes
Source: https://developers.hubspot.com/docs/reference/cms/modules/configuration (plus module-theme-fields, fields
overview, using-modules-in-templates, brand-and-settings-inheritance; section 15).
### 7.1 Module folder and meta.json
```
my-theme/modules/hero.module/
  meta.json (config) · fields.json (array of field definitions) · module.html (HubL + HTML, uses {{ module.<field> }})
  module.css (static CSS, NO HubL; loaded once per page if module present) · module.js (static JS, NO HubL; footer)
  _locales/de/messages.json   # optional field label translations
```
```json
{ "label": "Hero", "icon": "https://…/icon.svg", "global": false, "module_id": 123456789,
  "content_types": ["SITE_PAGE", "LANDING_PAGE", "BLOG_POST", "BLOG_LISTING", "EMAIL", "KNOWLEDGE_BASE", "QUOTE_TEMPLATE", "CUSTOMER_PORTAL", "WEB_INTERACTIVE", "SUBSCRIPTION", "MEMBERSHIP"],
  "is_available_for_new_content": true, "inline_help_text": "Shown in editor", "categories": ["media"], "content_tags": [{ "name": "BUTTONS", "source": "USER" }],
  "css_assets": [{ "path": "../path/to/file.css" }], "js_assets": [{ "path": "../path/to/file.js" }],
  "css_render_options": { "async": false }, "js_render_options": { "position": "footer", "async": false, "defer": false },
  "placeholder": { "show_module_icon": true, "title": "Hero", "description": "Add content" } }
```
`content_types` replaces the legacy `host_template_types` (`PAGE`, `BLOG_POST`, `BLOG_LISTING`, `EMAIL`…; still
accepted). `[]` hides the module everywhere. `global: true` = one shared content instance. Editor placeholder: `{% if
is_in_editor and not module.image.src %}{% editor_placeholder %}{% endif %}` **(practice)**.
### 7.2 fields.json: common properties and field types
Every field: `name` (snake_case, used as `module.<name>`), `label`, `type`, `default`, `required`, `locked`,
`help_text`, `inline_help_text`, `id`, `display_width` (`"half_width"`), `visibility`, `alias_mapping`, `occurrence`
(repeater), `inherited_value`.

| type | key properties | access in module.html |
|---|---|---|
| `text` | `validation_regex`, `allow_new_line`, `show_emoji_picker` | `{{ module.title }}` |
| `richtext` | `default` (HTML), `enabled_features` | `{{ module.body }}` (prints HTML) |
| `number` | `display` text/slider, `min`, `max`, `step`, `prefix`, `suffix` | `{{ module.cols }}` |
| `boolean` | `display` checkbox/toggle | `{% if module.show %}` |
| `choice` | `choices: [["val","Label"],…]`, `multiple`, `display` select/radio/checkbox/buttons, `preset`, `reordering_enabled` | `{{ module.layout }}`; multiple → list |
| `color` | `default: {"color":"#fff","opacity":100}`, `show_opacity`, `limited_options` | `.color`, `.opacity`, `.css` (rgba) |
| `font` | `default: {font, font_set:"GOOGLE", size, size_unit, color, styles}`, `load_external_fonts`, `variant` | `.font`, `.size`, `.size_unit`, `.color`, `.styles.font-weight`, `.css` |
| `image` | `default: {src, alt, loading, width, height, size_type}`, `responsive`, `resizable`, `show_loading` | `.src`, `.alt`, `.width`, `.height`, `.loading` |
| `backgroundimage` | `default: {src, background_position, background_size}` | `{{ module.bg.css }}` |
| `link` | `supported_types` [EXTERNAL, CONTENT, FILE, EMAIL_ADDRESS, BLOG, CALL_TO_ACTION, PHONE_NUMBER, WHATSAPP_NUMBER, PAYMENT], `show_advanced_rel_options` | `.url.href`, `.url.type`, `.url.content_id`, `.open_in_new_tab`, `.no_follow`, `.rel`, `.sponsored`, `.user_generated_content` |
| `url` / `cta` | `supported_types` / `default` (CTA ID) | `.href`, `.type`, `.content_id` / `{{ cta(module.cta) }}` |
| `form` | `default: {response_type, message, redirect_id, redirect_url}`, `embed_versions`, `disable_inline_form_editing`, `required_property_types` | `{% form form_to_use="{{ module.form.form_id }}", response_response_type="{{ module.form.response_type }}", response_message="{{ module.form.message }}", response_redirect_id="{{ module.form.redirect_id }}", response_redirect_url="{{ module.form.redirect_url }}" %}` |
| `menu` / `simplemenu` | `default` (menu ID or null) / `default: [{linkLabel, linkUrl, type, children}]` | `{% set nav = menu(module.menu) %}` / loop `module.toc_menu` |
| `blog` / `page` | `default` | `blog_recent_posts(module.blog, 5)` / `content_by_id(module.page)` |
| `email` / `file` | `allow_custom_email_addresses` / `picker`: file/document/image/video/audio | list of strings / URL string |
| `date` / `datetime` | `default` (ms timestamp), `step` | `{{ module.date|format_date("long") }}` |
| `logo` | `default: {override_inherited_src, src, alt, loading}`, `show_loading` | `.src`, `.alt`, `.link` |
| `icon` | `icon_set` fontawesome-6.4.2/5.14.0/5.0.10, `default: {name, unicode, type}` | `{% icon name="{{ module.icon.name }}", style="{{ module.icon.type }}", unicode="{{ module.icon.unicode }}", icon_set="fontawesome-6.4.2", purpose="decorative" %}` |
| `videoplayer` | `default: {player_id, …}`, `show_advanced_options` | `{% video_player "v" player_id="{{ module.video.player_id }}" %}` |
| `embed` | `supported_source_types` oembed/html/media_bridge | `{{ module.embed.oembed_response.html }}` / `{{ module.embed.html }}` **(practice)** |
| `hubdbtable` / `hubdbrow` | `default` (table ID) / `table_name_or_id`, `columns_to_fetch`, `display_columns`, `display_format` | `hubdb_table_rows(module.table)` / `module.row.name` for fetched columns **(practice)** |
| `crmobject` / `crmobjectproperty` | `object_type`, `properties_to_fetch`, `default: {id}` / `object_type`, `default: {property}` | `module.obj.id`, `module.obj.properties.name` / `module.p.property`, `.property_definition.label` |
| `alignment` / `textalignment` | `alignment_direction` HORIZONTAL/VERTICAL/BOTH / `default: {text_align}` | `.horizontal_align`, `.vertical_align` (LEFT/CENTER/RIGHT) / `.text_align` (…/JUSTIFY) |
| `spacing` | `limits`, `default: {padding:{top:{value,units}}, margin:{…}}` | `{{ module.sp.css }}` or `.padding.top.value` |
| `border` / `gradient` | per side `{width:{value,units}, opacity, style, color}`, `allow_custom_border_sides` / `colors` (max 5 rgba stops), `side_or_corner` | `{{ module.b.css }}` / `{{ module.g.css }}` |
| `group` | `children`, `display` accordion/drilldown/inline, `expanded`, `tab` | `module.group.child` |
| `followupemail`, `payment`, `sfdccampaign`, `salesforcecampaign` | legacy/special | |

### 7.3 Groups, repeaters, style tab
```json
[
  { "type": "group", "name": "content", "label": "Content", "tab": "CONTENT", "children": [ { "name": "heading", "label": "Heading", "type": "text", "default": "Hello" } ] },
  { "name": "slides", "label": "Slides", "type": "group",
    "occurrence": { "min": 1, "max": 8, "default": 2, "sorting_label_field": "slides.caption" },
    "children": [
      { "id": "slides.caption", "name": "caption", "label": "Caption", "type": "text", "default": "" },
      { "name": "image", "label": "Image", "type": "image", "default": { "src": "", "alt": "" } } ],
    "default": [ { "caption": "One", "image": { "src": "", "alt": "" } } ] },
  { "name": "tags", "label": "Tags", "type": "text", "occurrence": { "min": 0, "max": null, "default": 1 }, "default": ["a"] },
  { "type": "group", "name": "styles", "label": "Styles", "tab": "STYLE", "children": [
      { "name": "bg", "label": "Background", "type": "color", "default": { "color": "#ffffff", "opacity": 100 } },
      { "name": "spacing", "label": "Spacing", "type": "spacing", "default": { "padding": { "top": { "value": 40, "units": "px" } } } } ] }
]
```
```jinja
<section id="{{ name }}" style="background:{{ module.styles.bg.css }}; {{ module.styles.spacing.css }}">
  <h2>{{ module.content.heading }}</h2>
  {% for slide in module.slides %}<figure><img src="{{ slide.image.src }}" alt="{{ slide.image.alt }}" loading="lazy"><figcaption>{{ slide.caption }}</figcaption></figure>{% endfor %}
  {% for t in module.tags %}<span>{{ t }}</span>{% endfor %}
</section>
```
- Groups nest up to 3 levels. Exactly one `"tab": "STYLE"` group holds style fields.
- Repeater group default is an array of objects; `occurrence.max: null` = unlimited.
- `{{ name }}` inside module.html is the unique instance name (`widget_1234…`): use it for scoped IDs/CSS.
- `module.css`/`module.js` cannot contain HubL. Field-driven CSS: `{% require_css %}` with `#{{ name }}` selectors,
  inline `style=""`, or CSS custom properties on the wrapper **(practice)**.
- Image sizing **(practice)**: `<img src="{{ module.img.src }}" {% if module.img.size_type == 'auto'
  %}style="max-width:100%;height:auto"{% elif module.img.size_type == 'auto_custom_max' %}width="{{ module.img.max_width
  }}"{% else %}width="{{ module.img.width }}" height="{{ module.img.height }}"{% endif %}>`
- Responsive srcset: `{% set sizes = [480, 768, 1024] %}srcset="{% for w in sizes %}{{ resize_image_url(module.img.src,
  w) }} {{ w }}w{% if not loop.last %}, {% endif %}{% endfor %}"`.
### 7.4 Visibility and inherited values
```json
{ "name": "redirect_url", "type": "page", "visibility": { "controlling_field_path": "link_type", "controlling_value_regex": "redirect", "operator": "EQUAL" } }
{ "name": "cta_text", "type": "text", "visibility": { "controlling_field_path": "image", "property": "src", "operator": "NOT_EMPTY" } }
{ "name": "count_note", "type": "text", "visibility": { "controlling_field_path": "slides.caption", "occurrence_options": { "count": 2, "operator": "GREATER_THAN_OR_EQUAL" } } }
{ "name": "icon", "type": "group", "visibility_rules": "ADVANCED", "advanced_visibility": { "boolean_operator": "AND", "criteria": [
      { "controlling_field_path": "payment", "controlling_value_regex": "\\d+", "operator": "MATCHES_REGEX" },
      { "controlling_field_path": "add_icon", "controlling_value_regex": "true", "operator": "EQUAL" } ] } }
{ "name": "color", "type": "color", "visibility": { "hidden_subfields": { "opacity": true } } }
{ "name": "h1_font", "type": "font", "default": {}, "inherited_value": { "default_value_path": "module.body_font",
      "property_value_paths": { "font": "module.body_font.font", "font_set": "module.body_font.font_set" } } }
```
Operators: `EQUAL`, `NOT_EQUAL`, `EMPTY`, `NOT_EMPTY`, `MATCHES_REGEX`. Older modules use `controlling_field` (name)
instead of `controlling_field_path`; still works. Nested fields use dot paths. `inherited_value` paths can reference
`module.*`, `theme.*` or `brand_settings.*`.
### 7.5 Themes and translations
`theme.json`, theme fields, brand settings and CSS usage: recipe 2.7. Field translations:
`modules/x.module/_locales/de/messages.json` → `{ "fields": { "heading": { "label": "Überschrift", "help_text": "…",
"default": "Hallo" } } }` **(practice)**; theme-level `_locales/<lang>/messages.json` likewise;
`load_translations("../_locales", content.language.languageTag, "en")` returns a map for template strings.

## 8. HubDB, CRM data and dynamic pages
Source: https://developers.hubspot.com/docs/cms/start-building/features/storage/hubdb (plus hubdb overview, multilevel
dynamic pages, crm-data-in-cms-pages; section 15). Tier: Content Hub Professional/Enterprise; custom objects on public
pages and CRM-object dynamic pages for custom objects: Enterprise.
### 8.1 HubDB query syntax (`hubdb_table_rows` and the Rows API)
Filter pattern `column__operator=value`, joined with `&` (AND only; no OR): `eq` (default when omitted), `ne`,
`contains` (text/multiselect), `icontains`, `startswith`, `like`, `in` (comma list), `gt`, `gte`, `lt`, `lte`
(number/date), `is_null`, `not_null`. Sorting `orderBy=column`, `orderBy=-column` (desc), `orderBy=random()`, multiple
`orderBy=col1,-col2`; `limit=`, `offset=`. Dates as ms timestamps: `event_date__gte={{ today()|unixtimestamp }}`. Geo:
`geo_distance(loc_column, lat, lng, mi|km)__lt=50`.

Column access (`row.<name>`, case-insensitive): text/richtext/number/url/currency/checkbox plain; `select` →
`row.cat.name`, `.label`, `.id`; `multiselect` → list of option dicts; `image` → `row.img.url`, `.altText`, `.width`,
`.height`; `date`/`datetime` → ms timestamp (`|format_date`); `foreignId` → list of rows (`{% for r in row.related %}{{
r.name }}{% endfor %}`); `location` → `.lat`, `.lon`; `video` → `.player_id`. Built-ins: `hs_id`, `hs_name`, `hs_path`,
`hs_created_at`, `hs_child_table_id`, `hs_parent_row`.
### 8.2 HubDB dynamic pages
1. Table settings → **Enable creation of dynamic pages using row data** (adds `hs_name`, `hs_path`, optional meta
   columns); paths must be lowercase; publish the table.
2. Page → Settings → Advanced → Dynamic pages → Data source = the table. Page URL = listing path (`/team`).
3. The template handles both views:
```jinja
{% if dynamic_page_hubdb_row %}
  <h1>{{ dynamic_page_hubdb_row.hs_name }}</h1>
  <h3>{{ dynamic_page_hubdb_row.role }}</h3>{{ dynamic_page_hubdb_row.bio }}
{% elif dynamic_page_hubdb_table_id %}
  <ul>{% for row in hubdb_table_rows(dynamic_page_hubdb_table_id, "orderBy=hs_name") %}
    <li><a href="{{ request.path }}/{{ row.hs_path }}">{{ row.hs_name }}</a></li>
  {% endfor %}</ul>
{% endif %}
```
Multilevel (up to 5 levels): child tables via `hs_child_table_id`, `dynamic_page_route_level` (0 = top),
`row.hs_parent_row`. Up to 10 dynamic pages per table. Via Pages API: `dynamicPageDataSourceType` (1 = HubDB **(verify enum)**, 2 = CRM object), `dynamicPageDataSourceId`, `dynamicPageHubDbTableId`.
### 8.3 CRM object dynamic pages
Page Settings → Advanced → Dynamic pages → Data source = object; slug = a single-line text property with
`hasUniqueValue: true`; map title/meta/featured image to properties. Standard objects: Content Hub Pro/Ent; custom
objects: Enterprise. 10 pages per data source; 10,000 records indexed.
```jinja
{% if dynamic_page_crm_object %}
  {% set car = dynamic_page_crm_object %}<h1>{{ car.year }} {{ car.make }} {{ car.model }}</h1>
{% elif dynamic_page_crm_object_type_fqn %}
  {% set cars = crm_objects(dynamic_page_crm_object_type_fqn, "limit=200", "vin,price,model") %}
  {% for car in cars.results %}<a href="{{ request.path }}/{{ car.vin }}">{{ car.model }}</a>{% endfor %}
{% endif %}
```

## 9. Serverless functions
Source: https://developers.hubspot.com/docs/cms/data/serverless-functions/reference Files, `serverless.json`, handler
signature, URL and fetch from a module: recipe 2.6.

- Limits: 10 s execution, 128 MB memory, 6 MB payload, 600 execution-seconds/account/minute (HTTP 429 beyond), 100
  endpoints/account, 50 secrets/account, logs 90 days. `Content-Type: application/json` required.
- Preloaded: `@hubspot/api-client`, `axios`, `request`; everything else bundled (webpack).
- CLI: `hs secrets add|update|delete|list <name>`, `hs cms function create <name> <dest>`, `hs cms function logs
  <endpoint> --follow`. Secrets take about a minute to propagate.
- Projects-based serverless (`appFunctions`, `/hs/serverless/…`, async return instead of `sendResponse`) requires
  Content Hub Enterprise for public endpoints.

## 10. Multi-language
Source: https://developers.hubspot.com/docs/cms/start-building/features/multi-language-content
```jinja
<html lang="{{ html_lang }}" {{ html_lang_dir }}>        {# or content.language.languageTag / content.language.textDirection.value #}
{% if content.translated_content.values()|selectattr("published")|length || is_listing_view && group.translations %}
  {% module "language-switcher" path="@hubspot/language_switcher", label="Language switcher", display_mode="localized" %}
{% endif %}
{{ locale_name(content.language.languageTag, content.language.languageTag) }}
{% set t = load_translations("../_locales", content.language.languageTag, "en") %}{{ t.read_more }}
```
HubSpot emits `hreflang` links automatically for multi-language groups. Blog languages via `group.language`. Avoid
hard-coded UI strings in templates: make them fields or `_locales` entries. Pass an explicit locale and timezone to
`format_date`/`format_datetime` on multi-language sites.

## 11. CLI, developer projects and UI extensions
Source: https://developers.hubspot.com/docs/developer-tooling/local-development/hubspot-cli/commands/cms-commands ,
https://developers.hubspot.com/docs/developer-tooling/local-development/hubspot-cli/project-commands ,
https://developers.hubspot.com/docs/apps/developer-platform/add-features/ui-extensions/overview
### 11.1 HubSpot CLI (v8+: CMS commands live under `hs cms`; legacy `hs upload` etc. deprecated)
```bash
npm install -g @hubspot/cli
hs init                                   # creates hubspot.config.yml (personal access key auth)
hs account auth | hs account list | hs account use <name> | hs account info
hs cms theme create <dest>                # boilerplate theme (legacy: hs create website-theme <name>)
hs cms module create <name> <dest> --module-label --content-types --global
hs cms function create <name> <dest> --endpoint-path --endpoint-method
hs cms upload --account=<name> <src> <dest> [--clean] [--cms-publish-mode=draft|publish]
hs cms fetch  --account=<name> <src> [dest] [--overwrite]
hs cms watch  --account=<name> <src> <dest> --initial-upload --remove --notify=<path>
hs cms ls [path] | hs cms mv <src> <dest> | hs cms delete <path> | hs cms lint <path>
hs cms theme preview <src> <dest> --port=3000     # local proxy preview of a theme
hs cms module marketplace-validate <src> | hs cms theme marketplace-validate <path> | hs cms lighthouse-score --theme-path=<path> --target=mobile
hs cms convert-fields --src=fields.js | hs cms get-react-module <name> <dest>     # JS-generated fields.json; React module
hs hubdb create <src> | hs hubdb fetch <tableId> <dest> | hs hubdb clear <tableId> | hs hubdb delete <tableId>
hs filemanager fetch <src> [dest] | hs filemanager upload <src> <dest> | hs sandbox create | hs sandbox delete
```
`.hsignore` excludes files from upload/watch. Keep `hubspot.config.yml` out of git. The VS Code extension provides HubL
linting and snippets.
### 11.2 Developer projects and UI extensions (app cards)
```bash
hs project create --name my-app --dest my-app --platform-version 2026.03 --project-base app --distribution private --auth static
hs project add              # add a card / home page / settings page (*-hsmeta.json)
hs project upload [--skip-auto-deploy]
hs project dev [--testing-account --project-account --port 4828]   # local dev server, hot reload (watch is deprecated)
hs project deploy --build <n> | hs project list-builds | hs project logs --project <p> --app <a> | hs project open
hs project lint | hs project validate | hs project migrate
```
```
my-app/hsproject.json       # { "name": "my-app", "srcDir": "src", "platformVersion": "2026.03" }
my-app/src/app/app-hsmeta.json   # app config (uid, type "app", config: name, description, auth, scopes…)
my-app/src/app/cards/example-card-hsmeta.json   # { "uid": "example-card", "type": "card", "config": { "name": "…", "location": "crm.record.tab", "entrypoint": "/app/cards/ExampleCard.jsx", "objectTypes": ["contacts"] } }
my-app/src/app/cards/ExampleCard.jsx, package.json (@hubspot/ui-extensions)
```
```jsx
import React from "react";
import { hubspot, Text, Button, Flex } from "@hubspot/ui-extensions";
import { CrmPropertyList } from "@hubspot/ui-extensions/crm";
hubspot.extend(({ context, actions }) => <Extension context={context} actions={actions} />);
const Extension = ({ context, actions }) => (
  <Flex direction="column" gap="small">
    <Text>Hello {context.user.firstName}</Text><CrmPropertyList properties={["firstname", "email"]} />
    <Button onClick={() => actions.addAlert({ message: "Saved", type: "success" })}>Save</Button>
  </Flex>);
```
Locations: `crm.record.tab`, `crm.record.sidebar`, `crm.preview`, `helpdesk.sidebar`, `home`, `settings`. Only HubSpot's
UI components render (no raw HTML/CSS); external data via `hubspot.fetch()` (allowlisted URLs in the app config) or app
serverless functions (`runServerlessFunction` on older platform versions). Legacy private-app format used `"type":
"crm-card"`; migrate with `hs project migrate`.

## 12. Caching, prerendering and performance
Source: https://developers.hubspot.com/docs/cms/best-practices/testing-staging-performance/prerendering
Query strings: `{% set q = request.query_dict.q|default("") %}` (dict of strings; repeated keys → list), `{% if request.query_dict.utm_source is defined %}`.
- Referencing `request.*`, `contact`, `account`, `company`, `owner`, `request_contact`, `local_dt`,
  `personalization_token()`, `today()` makes the page **not fully prerenderable**: it is partially prerendered (served
  from HubSpot's renderer, not CDN/browser cached). Keep such logic in a small module or move it client-side (JS +
  serverless/API). `|random`, `|shuffle` and `year` are also serve-time.
- `?hsDebugOnly=true` lists blockers with file and line; `?hsPrcDebug=true` shows partial-prerender details; response
  header `X-HS-Prerendered` confirms caching; `?hsCacheBuster=<anything>` **(verify, widely used)** forces a fresh
  render bypassing the CDN cache.
- HubDB/CRM data in prerendered pages refreshes when the table is published or the content republished; blog popular
  posts cache 6 h.
- Each `hubdb_table_rows`, `crm_objects`, `blog_*`, `menu`, `content_by_id` call is a backend request. Hard limit 10
  calls per function family per page; exceeding returns empty + warning (`?hsDebug=true`). Fetch once, then filter in
  memory: `{% set rows = hubdb_table_rows(id) %}{% set teslas = rows|selectattr("make","equalto","tesla") %}`; request
  only needed properties (`crm_objects(type, q, "name,price")`), limit rows (`limit=`).
- Use `resize_image_url` or responsive image fields; HubSpot serves WebP automatically for File Manager images.

## 13. Gotchas and anti-patterns
### 13.1 HubL vs Jinja2 (write HubL, not Jinja)
- Undefined variables/attributes print as empty string; no `StrictUndefined`. Test with `is defined`, `is none`,
  `|default`, `|length`.
- No `break`/`continue`; no `{% with %}` blocks (use `set`); no custom tags, filters or extensions; no `{% set %}` block
  form with multi-line body **(verify)**; no `loop.previtem/nextitem`; no `recursive` loops (use a macro).
- Booleans: `true`/`True` both parse. `none`/`null`/`None` are accepted. `==` compares values, not identity.
- Dict printing uses `{k=v}`; `|tojson` for JSON. Dict keys in literals may be unquoted (`{val: 0}`).
- `+` on strings may fail or coerce; use `~` for concatenation.
- Strings are Java strings: `|length` counts UTF-16 units; `|truncate` default length 255 **(verify)**.
- `{% set %}` inside `{% for %}` does not leak out; mutate a dict with `do … update()` or use `namespace()`.
- Only one `{% else %}` per if; `unless` has no `elif`.
- Printing a HubL function that returns a dict/list prints the Java repr; loop it instead.
- `{{ }}` inside HubL tag attributes (`{% icon name="{{ item.name }}" %}`) is allowed and evaluated.
- Whitespace: HubSpot does not minify HTML by default; use `-` trimming inside macros used for CSS/JS.
### 13.2 Anti-patterns the consultant calls out
- `crm_objects("contact", …)` on a public page: returns nothing by design; needs a private page or a serverless function
  with a Private App token. `crm_objects` in a global partial loaded on every page: only if cheap and prerenderable.
- Printing query strings, CRM or HubDB text without escaping; double-escaping rich text with `|escape_html`.
- HubL inside `module.css`/`module.js` (ignored; use `{% require_css %}` or custom properties).
- `dnd_area` in a module, in a blog post template or in an email; `require_js` or JavaScript in email.
- Expecting template default content to update already-created pages. The rest is the pre-ship checklist (section 14).

## 14. Debugging and pre-ship checklist
Source: https://developers.hubspot.com/docs/guides/cms/debugging/troubleshooting ,
https://developers.hubspot.com/docs/cms/best-practices/testing-staging-performance/prerendering

| Technique | What it does |
|---|---|
| `?hsDebug=true` | Live page: unminified, uncombined CSS/JS, no cache; appends an HTML comment with prerender status, timing breakdown and **HubL warnings/errors** (function limits, missing files). Not on system pages. |
| `?hsDebugOnly=true` / `?hsPrcDebug=true` / `?hsCacheBuster=123` | Prerender/blocker report with file + line numbers / partial-prerender report / bypass CDN cache for one request **(verify)**. |
| `?developerMode=true` (page editor URL) | Copy sections as HubL, open module code from the sidebar, Contents > Reset content. |
| Sprocket menu → **Developer Info** | JSON dump of the page's render context (`content`, `page_meta`, `widgets`…). |
| `{{ var|pprint }}` / `{{ var|tojson }}` / `{% raw %}` | value + type (`PyishDate`, `LazyDict`) / JSON view (`<pre>{{ module|tojson }}</pre>`) / isolate client-side template syntax. |
| Design Manager **Show output** | transpiled output; fatal errors (missing `standard_header_includes`) block publish, warnings don't. |
| Module editor preview / `is_in_module_previewer` | preview with mock field data; `is_in_editor` guards editor-only placeholders. |
| `hs cms lint`, VS Code HubSpot extension / `hs cms function logs <endpoint> --follow` | pre-upload HubL lint / serverless execution logs, 90 days. |
| Response header `X-HS-Prerendered` | confirms CDN prerender (value = time, or `partial`). |

Common error messages: `max recursion limit of 20 reached for macro` (recursive macro), `Function limit exceeded` (10
calls), `Unknown tag`, `Undefined variable` (warning, only with hsDebug), `fields.json: Field name must be unique`,
email `Missing required variable: unsubscribe_link` (add `unsubscribe_section` or set `isAvailableForNewContent:
false`).
### Pre-ship checklist
1. `standard_header_includes` / `standard_footer_includes` present; annotations correct.
2. Data function calls ≤ 10 per family, outside loops, results cached in `set`.
3. User/CRM/query data escaped by context; rich text not double-escaped.
4. No `request.*`/`contact` in global partials unless personalization is intended (kills caching).
5. Module names unique; `unique_in_loop=True` for tags in loops; `{{ name }}` for scoped IDs.
6. Dates compared as ms timestamps; `format_date` with explicit timezone/locale.
7. Email templates: inline CSS block `#hs-inline-css`, CAN-SPAM footer, no JS/dnd.
8. Tier gate stated (HubDB, CRM data, dynamic pages, programmable email, serverless) and tested on a page of the right
   visibility (public vs. private) with `?hsDebug=true`.

## 15. Sources
All verified 2026-11-02 against developers.hubspot.com.

- HubL basics: https://developers.hubspot.com/docs/reference/cms/hubl/variables-macros-syntax , https://developers.hubspot.com/docs/cms/reference/hubl/overview , https://developers.hubspot.com/docs/reference/cms/hubl/if-statements , https://developers.hubspot.com/docs/reference/cms/hubl/loops , https://developers.hubspot.com/docs/reference/cms/hubl/operators-and-expression-tests
- Filters: https://developers.hubspot.com/docs/reference/cms/hubl/filters · Functions: https://developers.hubspot.com/docs/reference/cms/hubl/functions , https://developers.hubspot.com/docs/cms/start-building/features/data-driven-content/crm-objects
- Templates: https://developers.hubspot.com/docs/guides/cms/content/templates/overview , https://developers.hubspot.com/docs/guides/cms/content/templates/types/html-hubl-templates , https://developers.hubspot.com/docs/reference/cms/hubl/tags/dnd-areas , https://developers.hubspot.com/docs/reference/cms/hubl/tags/standard-tags , https://developers.hubspot.com/docs/reference/cms/hubl/variables , https://developers.hubspot.com/docs/guides/cms/content/templates/types/email-template-markup , https://developers.hubspot.com/docs/cms/start-building/building-blocks/templates/blog
- Modules and themes: https://developers.hubspot.com/docs/reference/cms/modules/configuration , https://developers.hubspot.com/docs/reference/cms/fields/module-theme-fields , https://developers.hubspot.com/docs/cms/reference/fields/overview , https://developers.hubspot.com/docs/cms/reference/modules/using-modules-in-templates , https://developers.hubspot.com/docs/cms/start-building/building-blocks/overview , https://developers.hubspot.com/docs/cms/start-building/building-blocks/fields/brand-and-settings-inheritance
- HubDB, CRM data, dynamic pages: https://developers.hubspot.com/docs/cms/start-building/features/storage/hubdb , https://developers.hubspot.com/docs/cms/start-building/features/data-driven-content/hubdb/overview , https://developers.hubspot.com/docs/cms/guides/dynamic-pages/hubdb/multilevel , https://developers.hubspot.com/docs/cms/start-building/features/data-driven-content/crm-data-in-cms-pages
- Serverless: https://developers.hubspot.com/docs/cms/data/serverless-functions/reference · Prerendering/performance: https://developers.hubspot.com/docs/cms/best-practices/testing-staging-performance/prerendering · Multi-language: https://developers.hubspot.com/docs/cms/start-building/features/multi-language-content
- CLI and projects: https://developers.hubspot.com/docs/developer-tooling/local-development/hubspot-cli/commands/cms-commands , https://developers.hubspot.com/docs/developer-tooling/local-development/hubspot-cli/project-commands , https://developers.hubspot.com/docs/apps/developer-platform/add-features/ui-extensions/overview
- Debugging: https://developers.hubspot.com/docs/guides/cms/debugging/troubleshooting
