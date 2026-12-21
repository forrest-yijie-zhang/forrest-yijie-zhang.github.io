# forrest-yijie-zhang.github.io

Source for https://forrest-yijie-zhang.github.io, built with Jekyll and served by GitHub Pages.

## Where things live

| What | File |
| --- | --- |
| Name, links, photo, bio | `_data/profile.yml` |
| News (newest first) | `_data/news.yml` |
| Publications, one file per paper | `_publications/*.md` |
| Education, internships, service | `_data/cv.yml` |
| Styles | `assets/css/global.css` |
| Visitor statistics (Statcounter ID) | `_config.yml` |
| Page structure | `index.html`, `_includes/pub.html`, `_layouts/default.html` |

In a publication file, `status` is `preprint` or `published`, `date` only sets the order, and `link` is what the title links to. Your own name is bolded automatically.

## Local preview

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

Originally based on [academic-homepage](https://github.com/luost26/academic-homepage) (MIT).
