## Gradual Migration

We consider it essential that the migration from ERB to React is gradual. 

1. The first step should be similar to refactoring. We should swap the guts of the system without changing the functionality. Indeed, we should aim for a migration that the user doesn't even notice.
1. After the first step is completed, then we should take advantage of the new structure. The new structure should allow the front-end and back-end teams to work more independently and faster (or so the React advocates argue). It makes sense to innovate on the functionality of the website after we acquire the promised efficiency, rather than to try to create something new when everything else is in flux.

## Standardising the first step allows us to move quickly and provide generic tools

If we follow the steps above, then the requirements for the first step are easily defined and set in stone. Since we know how ERB sites are generally made, and since the abundance of helper functions and scaffolds in Rails has encouraged standard practices, it should be relatively straightforward to provide the generic components and helpers written in Next.js to enable a quick migration with minimal effort.

## Gradual deployment

Instead of a Big Bang style release, we consider it much better to release gradually, one page at a time. With a Big Bang release, you are likely to encounter large issues that may require rolling back many steps. On the other hand, if you release gradually, the issues that you encounter will be small and isolated, and you can start learning from your mistakes early on. By the time you reach the same stage as a Big Bang release, you will already be very experienced with the migration methodology, and all the technical issues will have been identified and solved long ago. There is no doubt that a gradual release is generally preferable.

If we maintain the same website structure with the same pages, the same URLs, the same authentication mechanism, only swapping out the underlying technology for rendering, then this is easily achievable. On the other hand, if we change any of the above, then gradual deployment won't work.

1. If we change the website structure, delete some pages and add others, then we have to deploy the site in segments. Careful planning is necessary to ensure that the deletion of one page for example, is compensated for by a new page or additional functionality on an existing one.
1. If we change the URLs, then we have to careful not to introduce broken links. Relevant links throughout the website have to be updated to point to the new URLs. If the number of URLs that you change is large, or if you have many pages in your website, then this can be a very stressful and burdensome task.
1. If you change the authentication system, for example, if you use a browser-based system that stores the token in localStorage, then you will end up with one token in localStorage and another one in an http-only cookie (which is where you store tokens in an ERB based app). This will mean that a user will have to login twice, first to store the token in localStorage and second to store it in an http-only cookie.

Hence our philosophy is to provide the methodology and tools to avoid the above situations, and to enable gradual deployment.

