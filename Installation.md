# Overview:
Installing Tyrannotitan Library into your mod should be a relatively simple task. Tyrannotitan Library can be added via Cursemaven. Using Cursemaven, you can add it really simply.

## How To Install:
In your repositories (Not in the buildscript) the following to it. This accesses the repository for Cursemaven.

`r

   repositories {
      maven {
         url "https://cursemaven.com"
         content {
            includeGroup "curse.maven"
         }
      }
   }

r`

Next, in the dependencies of your build.gradle, add the following.

implementation fg.deobf("curse.maven:tyrannotitan-library-forge-425570:?")

The ? marks where you you will fill in your wanted version. Release 1.0.0 is 3454023. You can find this id by going to the curse page, clicking on the wanted version, and going to the url and the last numbers will be want you want

Build the file and you're done! Now you've got Tyrannotitan Library!