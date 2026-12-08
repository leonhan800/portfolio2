# Engineering portfolio

Upload the contents of this folder (not the enclosing folder) to a GitHub repository. In Settings > Pages choose Deploy from a branch, main, / (root), then Save. GitHub Pages builds Jekyll automatically. No local installation needed.

## Add a project
1. Copy PROJECT-TEMPLATE.md into _projects/ and rename it, e.g. gearbox.md.
2. Edit its title, category, order, summary and Markdown content. Lower order numbers appear first.
3. Upload photographs to assets/images, GLB models to assets/models, PDFs to assets/reports.
4. Uncomment the relevant thumbnail/model/report field and set its path. Commit changes. The homepage and project page are generated automatically.

## Edit personal content
- _data/profile.yml: biography, photo, contact links, résumé path and skills. Keep unused fields empty.
- _data/experience.yml: experience entries.
- _config.yml: name and subtitle.
- assets/css/style.css: design variables.

To add a résumé, upload assets/resume.pdf and set resume: /assets/resume.pdf in profile.yml. To add a portrait, upload assets/images/profile.jpg and set photo: /assets/images/profile.jpg.

For images inside Markdown use the Liquid relative_url filter shown in the template so paths work on repository-based GitHub Pages. Only publish employer-approved material. Starter project entries need your actual results and images. The optional model viewer requires an internet connection to its external library.
