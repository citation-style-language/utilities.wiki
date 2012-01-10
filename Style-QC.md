In addition to validating styles against the CSL schema, there are a few more quality control steps that should be taken when adding styles to the style repository. A proper QC workflow would consist of:

1) Validate all styles against the CSL schema. If a validator is used that doesn't support embedded Schematron rules (like Jing), the Schematron rules should be extracted and used separately for additional validation. https://github.com/citation-style-language/utilities/blob/master/update-styles.sh contains code showing how to do this. The Schematron rules catch styles that call undefined macros.

2) Check naming of styles

*Titles*: journal titles and names of publishers should preferably be written out in full. Commonly used acronyms can be included between parentheses, e.g. "American Society for Microbiology (ASM)". Additional descriptors can also be added between parentheses, such as style variants and localizations, e.g. "Chicago Manual of Style (author-date, German)". Diacritics may be used ("Associação Brasileira de Normas Técnicas (ABNT)").

*File Names*: should be based on the style title, with the following modifications:

* drop text between parentheses, along with any bordering spaces ("American Society for Microbiology (ASM)" becomes "American Society for Microbiology")
* drop diacritics ("Kölner Zeitschrift für Soziologie und Sozialpsychologie" becomes "Kolner Zeitschrift fur Soziologie und Sozialpsychologie")
* replace spaces with hyphens ("Kolner-Zeitschrift-fur-Soziologie-und-Sozialpsychologie")
* lowercase letters ("kolner-zeitschrift-fur-soziologie-und-sozialpsychologie")
* replace ampersands with "and" ("energy-&-fuels" becomes "energy-and-fuels")

After these changes, the style file name should consist solely of lowercase roman letters (a-z), digits (0-9), single hyphens, and a ".csl" extension.

3) Match file names, IDs, self-links

The style ID must match the concatenation of the string "http://www.zotero.org/styles/" and the style file name without ".csl" extension, e.g. "http://www.zotero.org/styles/energy-and-fuels". This string must also be used for the value of the href attribute on cs:link if the rel attribute is set to "self" (a "self" link is required for independent styles, but not for dependent styles).

4) Dependent styles need a parent, and templates must exist

For dependent styles, the value of the href attribute on cs:link with the rel attribute set to "independent-parent" must match the "self" link of an independent style. For independent styles, the value of the href attribute on cs:link with the rel attribute set to "template" must match the "self" link of another independent style.

4b) The value of "citation-format" on cs:category must be the same between an independent style and its parent.

5) Dependent and independent styles may not share the same file name.

As dependent and independent styles are stored in separate directories, name conflicts can occur and must be resolved.

6) The rights element must be present, and have the value "This work is licensed under a Creative Commons Attribution-Share Alike 3.0 License: http://creativecommons.org/licenses/by-sa/3.0/".

7) There should be a "documentation" link.

8) The citation-format attribute is used only once. If citations render the "citation-number" variable, its value must be "numeric", and vice versa.

9) The style should be (re)indented with 2 spaces per indentation level.