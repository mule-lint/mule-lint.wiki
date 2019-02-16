The approach taken for the DSL, the rules file syntax, it was first thought of to keep the vocabulary small and allow it to be repeatable. But in trying to do this, some of the more simple checks (i.e. the `user-agent` header for all http requests) became rather large and unwieldy. With that it was decided to use specific language for specific cases.

Others might be frustrated with the use of a different and specific set of instructions just for linting. This is understandable and we will work together with the community to find a good mix that works well.

At the top of each `rules` file, is a version declaration. This is required and will help in determining in how to process the file once a more firm `1.0` release is delivered. There are not any plans in incrementing the version until a `1.0` release is made.

## Sharable
You will notice there are options to `mule-lint` along side a `rules` file. These are intended to be separate as we expect a single rules file to be shared across many teams and possibly even organizations. Ideally as the community agrees on what is _best practice_ or least patterns, then we would love to host the rules file so many people could reference the same principles.