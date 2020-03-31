Welcome to the hanarecafe-gatsby wiki!

## Memo

- MDX pages don't load layout for some reason so as a workaround I redundantly use Layout inside those MDX files.
- It is a good idea to make a dedicated template when a page needs to have dynamic contents such as translation.
- Netlify CMS official example app: https://github.com/netlify-templates/gatsby-starter-netlify-cms

## Gatsby Image

Using `gatsby-image`, we can automatically serve optimized images with lazy loading and reduced file sizes. 
The image is loaded using a `useStaticQuery`, which allows us to load the image from directly within a
component, rather than having to pass the image data down from pages.
 
For more information, see the docs:
- `gatsby-image`: https://gatsby.dev/gatsby-image
- `useStaticQuery`: https://www.gatsbyjs.org/docs/use-static-query/
