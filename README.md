# Unitec Study Spots

An independent student guide to study spaces at Unitec’s Mt Albert and Waitākere campuses. Search for a space or filter by campus and study type. Listings link to Unitec’s floor plans, directions, opening hours, and booking guidance.

## Open the site locally

Extract the ZIP and double-click `index.html` to open it in your browser. The website uses HTML, CSS, and JavaScript in one file. It runs without installing dependencies.

## Upload to GitHub

1. Create a repository called `unitec-study-spots` on GitHub.
2. Open the repository and choose **Add file > Upload files**. If the repository is empty, use the **uploading an existing file** link on its setup page.
3. Drag the extracted `index.html` and `README.md` into GitHub and commit the changes. Place both files at the repository root.

## Publish with GitHub Pages

1. Open the repository’s **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then click **Save**.
4. Once deployment completes, open the website link on the **Pages** settings screen.

[GitHub Docs on configuring a Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Add a study spot

Open `index.html` in VS Code and find `const spots = [`. Each entry contains a name, campus, location, study types, description, source URL, and link label. Optional fields mark a room as bookable and add photo details.

The Outdoor filter is ready for verified benches and tables outside classrooms. Record the campus, building number, and a nearby classroom or entrance. If you have a photo of the seating, save it in a `photos/` folder and use a relative path such as `photos/building-180-table.webp`. The photo fields are `file`, `alt`, `credit`, and `url`.

After editing, reload the page and check the listing, filters, and links before committing.
