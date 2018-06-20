This guide describes how to leverage [Contentful's](https://www.contentful.com/) resources to create/populate content in the community app. If this is **first time working with Contentful** in community app then please read [Environment Setup](https://github.com/topcoder-platform/community-app/wiki/Contentful-CMS/#environment-setup) first and complete the listed steps there.

# Linking content
We are using the unique `name` field of the Content model to link/find content from `Contentful -> Community App`. Therefore it is important to use some system to name the created content. We suggest:
`<Community> - <Page> - <Name>` or some more explicit convention as there will come a time when it is difficult to find content with growing entry count.

We have following linked `name` fields:
- `'Blockchain Community - Home'` - viewport home page Blockchain Community
- `'Mobile Community - Home'` - viewport home page Mobile Community
- `'Mobile Community - Learn'` - viewport Learn page (`/learn`) for Mobile Community
- `'Iot Community - Home'` - viewport home page IoT Community
- `'Iot Community - Get Started'` - viewport Get Started page IoT Community
- `'Iot Community - About'` - viewport About page IoT Community

we will try to keep this reference up to date.

**For example:** If one needs to create content for the Mobile Community home page a `Viewport` content type named `'Mobile Community - Home'` should be created in Contentful. Then when published it will be rendered by the community app.

Such type of linking we call "manual" as it is needed to create component for the matching route first and then link it via `name` field for instance. As example:
- Mapping Learn to `/learn` route first - https://github.com/topcoder-platform/community-app/blob/new-develop/src/shared/routes/Communities/Mobile/Routes.jsx#L10
- Then linking `name` to viewport - https://github.com/topcoder-platform/community-app/blob/new-develop/src/shared/components/tc-communities/communities/mobile/Learn/index.jsx#L7

# Preview content
The community app implements examples for all Contentful types. Those are accessible under: `/examples/contentful/{COMPONENT_NAME}/{COMPONENT_ID}` route URL. Currently implemented are:

- `/examples/contentful/banner/:id`
- `/examples/contentful/contentblock/:id`
- `/examples/contentful/viewport/:id`

We try to keep those up-to-date to be able to use the preview API to demo content. This could be very useful and used when creating/updating content to preview it.

**For example:** When creating/updating content click on the "Info" button on the right sidebar and note the `Content type ID` and `Entry ID`. Then you can use the corresponding route to preview it directly in the community app and get feel of how it looks. Say we want to see the `'Mobile Community - Home'` page and we have `56DJ8zVHSgK6AceCqKqmqY` as viewport id then we can use:

`http://local.topcoder-dev.com:3000/examples/contentful/viewport/56DJ8zVHSgK6AceCqKqmqY`

This copy/paste can be made easier with the Contentful's [content preview](https://www.contentful.com/r/knowledgebase/setup-content-preview/) functionality. Just setup it using the links as described above. Then You will be able to just click the "Open preview" button and see the changes.