# Shopify Liquid Extension for Zed

This extension adds syntax highlighting for Liquid to Zed.

More work is needed to bring this extension in line with vscode plugin, so
contributions are welcome!

The template content of a Liquid file is highlighted as HTML, except for
`*.js.liquid` and `*.css.liquid` files, which are highlighted as JavaScript
and CSS. They are registered as the `JS+Liquid` and `CSS+Liquid` languages,
so use those names when configuring them under `"languages"` in your settings.

> [!CAUTION]
> Other base file types (for example `*.scss.liquid`) are still highlighted
> as HTML.

## Configure Prettier formatting and Tailwind LSP
``` json
"lsp": {
  "tailwindcss-language-server": {
    "settings": {
      "includeLanguages": {
        "liquid": "html"
      }
    }
  }
},
"languages": {
  "Liquid": {
    "prettier": {
      "allowed": true,
      "plugins": [
        "@shopify/prettier-plugin-liquid",
        "prettier-plugin-tailwindcss"
      ]
    },
    "language_servers": ["tailwindcss-language-server", "..."]
  }
}
```

## Credits

This extension uses [grammar](https://github.com/hankthetank27/tree-sitter-liquid) and queries from [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter/tree/master/queries/liquid)
