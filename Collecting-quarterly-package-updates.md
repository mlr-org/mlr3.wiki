To collect all mlr3 quarterly package updates, use the code in [this gist](https://gist.github.com/pat-s/0451f66ff35635ff054deaee1440617d).
The code outputs a file called `news-pkgs.md` which is sorted alphabetically by package name.

This file needs to be curated a bit:

- Only keep the releases which fall into this period (most often only the latest release)

- Check that all h1 lines have an empty line before (otherwise they won't render)

Next, open a Pull Request in [mlr-org/mlr3website](https://github.com/mlr-org/mlr3website) and create a new post called `"mlr3 package updates - <quarter>/<year>"`, e.g. `"mlr3 package updates - q3/2021"`. 

Then, update the *What's new* link under the *More* tab on the website to the latest blog post. 

You can orient yourself on the previous posts with respect to a short introduction and general formatting.
Each post in our blog will automatically appear on [R-Bloggers](https://www.r-bloggers.com/) and [RWeekly](https://rweekly.org/).



