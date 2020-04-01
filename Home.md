Welcome to the hanarecafe-gatsby wiki!

## Gatsby Image

Using `gatsby-image`, we can automatically serve optimized images with lazy loading and reduced file sizes. 
The image is loaded using a `useStaticQuery`, which allows us to load the image from directly within a
component, rather than having to pass the image data down from pages.
 
For more information, see the docs:
- `gatsby-image`: https://gatsby.dev/gatsby-image
- `useStaticQuery`: https://www.gatsbyjs.org/docs/use-static-query/

## i18n 

- It is a good idea to make a dedicated template when a page needs to have dynamic contents such as translation.

### `XMLHttpRequest is not defined`

- TL;DR: `i18next-xhr-backend` tries to fetch all locales via http request and at this moment neither a http server running nor XMLHttpRequest are available.
- https://www.gitmemory.com/issue/raulfdm/site/32/479299701

## Netlify

- Netlify CMS official example app: https://github.com/netlify-templates/gatsby-starter-netlify-cms

## MDX

- MDX pages don't load layout for some reason so as a workaround I redundantly use Layout inside those MDX files.

## ENV

- Env vars did not loaded in `gatsby-config` for some reason.

## Suspence

- React Suspence causes an error in server side rendering as of March 31, 2020 at 9:54:56 PM EDT
