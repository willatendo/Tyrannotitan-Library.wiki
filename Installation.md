# Overview:
Installing Tyrannotitan Library into your mod should be a relatively simple task. Tyrannotitan Library can be added via Cursemaven. Using Cursemaven, you can add it really simply.

## Stating:
In your repositories (Not in the buildscript) the following to it. This accesses the repository for Cursemaven.

`repositories {`
    `maven {`
        `url "https://cursemaven.com"`
        `content {`
            `includeGroup "curse.maven"`
        `}`
    `}`
`}`
