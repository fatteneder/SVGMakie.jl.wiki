# Internal notes

## Resources

- Cairo can render to svg: https://cairographics.org/manual/cairo-SVG-Surfaces.html
- Agg extension for their svg parser: https://github.com/dov/agg-svg
- Agg: https://github.com/ghaerr/agg-2.6
- MDN tutorial: https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial
- More info on MDN: https://developer.mozilla.org/en-US/docs/Web/SVG
- SVG(1.1) standard: https://www.w3.org/Graphics/SVG/1.1/
- SVG(2) draft: https://www.w3.org/TR/SVG/

## SVG Notes

SVG 1.1 is the current standard which will be replace by SVG 2 at some point, but the latter
is still under development.

SVG coordinates are oriented like in Cairo: x increases towards right, y increases
towards bottom.

> The globally valid rule for SVG files is, that later elements are rendered atop previous
> elements. The further down an element is the more it will be visible.

SVG extension is `.svg`. Compressed SVGs have extension `.svgz` but they are more problematic
to get rendered propely on user agents. (not sure if this is only a issue for webservers...)

Text: https://www.w3.org/Graphics/SVG/1.1/text.html
SVG text is rendered the same way as other primitives. It can be entered with
`<text>, <tspan>, <tref>` elements. SVG does not compute line breaks.
Instead either split text into multiple `<text>` elements or
fill a `<text>` elements with multiple `<tspan>` childs. This requires manual positioning
of the first character of each new line.
The `<tspan>` approach has the benefit that it allows user text selection over multiple lines.

SVG allows to embed (possibly subsets of a) font or use web fonts to ensure that SVG
renders the same in different environments.
'object bounding box' coordinates can be useful when applying filters, masks, patterns etc
to text, because they can also translate to chiildren `<tspan>` elements inside a `<text>`.

## Other Notes

- `Makie.jl`: Shouldn't each backend add its defaults to `Makie.minimal_default` by itself?
- `XML.jl`: It should implement `Base.push!(el::Element, s::String)`.