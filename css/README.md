# Asa Cívica design system

`humano.css` is the served, concatenated stylesheet. Edit the source modules, then regenerate in the repository root:

```sh
{ printf '/* Generated from css modules. */\n'; cat css/tokens.css css/typography.css css/layout.css css/components.css css/pages.css css/motion.css css/responsive.css; } > humano.css
```

The CSS uses semantic tokens for light/dark/high contrast, rem typography for scalable text, and reduced-motion support. Project imagery is local; the MapEdu+ captures originate from the project's presentation screenshots. K&T is labeled as a conceptual illustration.
