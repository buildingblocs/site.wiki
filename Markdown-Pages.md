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
# Creating an Event page
Event pages are the type that is used for conferences (for now). You can apply the template by using this boilerplate code. Some example content is in the boilerplate code, just change it and you're ready to go! :)
> Note that clickable things like the FAQ section will not work in dev for some reason. Use `npm run build` then `npm run start` to preview your code in production mode.
```
---
title: March Conference
---

::events
:::EventsContent1
# {{ $doc.title }}
## Key Details
* Dates: 12th - 13th March for workshops, 16th March for Starvation competition
* Venue: Online
* Email contact for queries: hello@buildingblocs.sg

Hihi
::::EventsFaq
---
faqs:
 - question: hi 
   answer: hi
 - question: bye
   answer: be
---
::::
:::
:::EventsContent2
::::EventsSwiper{:images='["/march/1.webp", "/march/2.webp"]'}
::::
::::EventsTimeline
---
timeline:
- date: 12th March
- events:
  - time: 10:00 AM - 12:00 PM
    title: Introduction to Python
    author: John
    desc: Python learning
    youtube: https://www.youtube.com/watch?v=6YR2nG5Zg9Y
  - time: 10:00 AM - 12:00 PM
    title: Introduction to Python
    author: John
    desc: Python learning
    youtube: https://www.youtube.com/watch?v=6YR2nG5Zg9Y
- date: 132th March
- events:
  - time: 10:00 AM - 12:00 PM
    title: Introduction to Python
    author: John
    desc: Python learning
    youtube: https://www.youtube.com/watch?v=6YR2nG5Zg9Y
---
::::
:::
::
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