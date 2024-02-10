Markdown pages are powered by nuxt/content
# Create a markdown page
1. Go into content/
2. Create a .md file, the name represents the route  
_e.g. partners.md would create example.com/partners_
3. Add title frontmatter
```
---
title: 'Our Partners'
---
```

# Adding components
To add a component, simply make sure that it is in the components/ folder.
```
::partnersCard
---
image: '/partners/bettersg.svg'
title: Better.sg
description: A volunteer-run charity that build open source products that is free anyone to use.
---
::
```
You can nest components as well
```
::partners
:::partnersCard
---
image: '/partners/aisg.png'
title: AI Singapore
description: AISG is a government-driven organization dedicated to accelerating the adoption of artificial intelligence in Singapore.
---
:::
::
```
Refer to the full usage at https://content.nuxt.com/usage/markdown#vue-components