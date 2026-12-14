{%- comment -%}
The Markdown of one page, read from its source file at build time:
include page-markdown.md with source="team.md".
Front matter, HTML wrappers and kramdown attribute lists ({: …}) are removed;
site-relative links become absolute. Used by the markdown layout and llms-full.txt;
the source path is relative to the page being built, so both live at the site root.
{%- endcomment -%}
{%- capture raw %}{% include_relative {{ include.source }} %}{% endcapture -%}
{%- assign parts = raw | split: "
---
" -%}
{%- assign body = parts | shift | join: "
---
" -%}
{%- assign lines = body | split: "
" -%}
{%- assign absolute = "](" | append: site.url | append: "/" -%}
{%- assign was_blank = true -%}
{%- capture out -%}
{%- for source_line in lines -%}
{%- assign line = source_line -%}
{%- assign start = source_line | strip | slice: 0, 6 -%}
{%- assign start2 = start | slice: 0, 2 -%}
{%- assign start4 = start | slice: 0, 4 -%}
{%- if start2 == "{:" or start4 == "![](" -%}{%- continue -%}{%- endif -%}
{%- comment %}A leading <span> is a label shown above its text: keep it apart with a colon{% endcomment -%}
{%- if start == "<span>" -%}{%- assign line = line | replace_first: "</span> ", ": " -%}{%- endif -%}
{%- assign line = line | replace: "<h2", "## <h2" | replace: "<h3", "### <h3" | strip_html | replace: "&nbsp;", " " -%}
{%- if line contains "{:" -%}
{%- assign bits = line | split: "{:" -%}
{%- assign kept = bits.first -%}
{%- for bit in bits offset: 1 -%}
{%- assign tail = bit | split: "}" | shift | join: "}" -%}
{%- assign kept = kept | append: tail -%}
{%- endfor -%}
{%- assign line = kept -%}
{%- endif -%}
{%- assign line = line | replace: "](/", absolute | rstrip -%}
{%- comment %}Wrappers leave empty lines behind: keep at most one in a row{% endcomment -%}
{%- if line == "" -%}{%- if was_blank -%}{%- continue -%}{%- endif -%}{%- assign was_blank = true -%}{%- else -%}{%- assign was_blank = false -%}{%- endif -%}
{{ line }}
{% endfor -%}
{%- endcapture -%}
{{ out | strip }}
