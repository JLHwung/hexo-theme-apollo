![hexo-theme-apollo](https://cloud.githubusercontent.com/assets/9530963/13026956/08e76eca-d277-11e5-8bfc-2e80cea20a0d.png)

## Enable

Go to `_config.yml` and change the `theme` property to `apollo` value:

```yaml
theme: apollo

# Show all posts in archive page using hexo-generator-archive
archive_generator:
    per_page: 0
    yearly: false
    monthly: false
    daily: false
```

## Update

``` bash
cd themes/apollo 
git pull
```

The theme requires Dart Sass 1.79.0 or later; older versions fail to compile the stylesheet with `Undefined function`. After updating the theme, upgrade the renderer and the Sass it uses, from the blog's root directory:

``` bash
npm install hexo-renderer-sass@latest
npm update sass
```

The first command also replaces a hexo-renderer-sass older than 0.5.0, which uses LibSass (node-sass), with one that uses Dart Sass. Upgrading the renderer alone keeps the Sass version already in your lockfile, so the second command is needed too.

## Meta Description

If you want to set meta description information, please set `desc` property and value to each post — the better method is setting default `desc` property to your scaffolds files, just like:

```md
title: Lorem ipsum dolor
date: 2015-12-31 14:49:13
desc: Lorem ipsum dolor sit amet, consectetur.
---

Lorem ipsum dolor sit amet, consectetur adipisicing elit. Totam, non numquam saepe ex ut. Deleniti culpa inventore consectetur nam saepe!
```

result:

```html
<meta name="description" content="Lorem ipsum dolor sit amet, consectetur.">
```

If there is no `desc` property or value, hexo-theme-apollo will use `page.title` and `page.author` instead of it. 

## Theme color

Edit `source/scss/_partial/_variable.scss`
```scss
$theme-hue: 20;
```
to any integer ranging from 0 to 359. The color palette is auto generated from [color theory](http://tallys.github.io/color-theory/). A visual relationship between hue and the color is available [here](https://en.wikipedia.org/wiki/Hue#/media/File:HueScale.svg).

Regenerate the blog to take effect
```bash
hexo clean && hexo g
```
## H1~H6 Title

In fact, Hexo-theme-apollo only supoort two kinds of titles: h1~h3 belongs to what i called `big title`, and h4~h6 belongs to `small title`, this means that `#` and `###` have the same styles。

Why i do this? I support that an article should be short and clean, dont let visitors spend much time to recognise the blog post structure.

Another reason is that: i don't have met a great styles to distinguish between different kinds of headers.If you have gread idea about it, please let me know.

## post excerpt

If you want to show excerpt(core content of article) to your visitors, do add HTML comment tag `<!--more-->` before else content，and finally the tag will be parsed to be a variable which represents post excerpt by Hexo:

![https://cloud.githubusercontent.com/assets/9530963/14064341/0fa3c754-f432-11e5-8ad7-5d063d4a0886.png](https://cloud.githubusercontent.com/assets/9530963/14064341/0fa3c754-f432-11e5-8ad7-5d063d4a0886.png)

## Math

MathJax 4 is loaded only where it is needed. Add `mathjax: true` to the front matter of a post that contains math:

```md
title: Lorem ipsum
mathjax: true
---
```

Write TeX between `$$…$$` or `\[…\]` for display math and `\(…\)` for inline math. Markdown is rendered before MathJax runs, including inside these delimiters:

- A backslash before punctuation is a Markdown escape and disappears, so double it: type `\\(` and `\\[` for the delimiters, `\\{` and `\\}` for braces, and `\\\\` for a TeX line break. A backslash before letters, as in `\frac`, needs no change.
- `*` and `_` can turn into emphasis: `$$a*b*c$$` renders as `$$a<em>b</em>c$$`, which MathJax cannot match. Escape them as `\*` and `\_`. Subscripts such as `x_1` and `a_{i}` are usually safe.

If the post's title or excerpt contains math, the home page and the other listing pages load MathJax too.

Coming from MathJax 2: only TeX input is loaded. Rewrite hand-written `<script type="math/tex">` elements with the delimiters above (`<script type="math/tex; mode=display">` becomes `$$…$$`). AsciiMath is not loaded; in Markdown, backtick-delimited AsciiMath becomes inline code, which MathJax never typesets.

## Comment Plugin

Hexo-theme-apollo support two comment plugins: Disqus and Duoshuo. please set like this in your `theme/_config.yml`:

```yaml
disqus: seansun
```

## Danger Block

Use html tag with special class property to render block:

```html
<div class="tip">
    预处理器很强大，但它只是编写 CSS 的辅助工具。出于对扩展和维护等方面的考虑，在大型项目中有必要使用预处理器构建 CSS；但是对于小型项目，原生的 CSS 可能是一种更好的选择。不要肆意使用预处理器！
</div>
```

![danger](https://cloud.githubusercontent.com/assets/9530963/11359678/489a510c-92b9-11e5-9256-341cef6999b6.png)

## Legends

This may lead to disappointed: i don't have spacial tool to create diagrams，but just Microsoft Powerpoint。

## Last but not Least

Focus on blog posts, not blog's styles. Have fun :) !
