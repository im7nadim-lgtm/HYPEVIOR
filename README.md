# HYPEVIOR website

A simple static site: `index.html` + `logo.png`. No install or build needed.

## Try it on your computer
Double-click `index.html`.

## Put it on GitHub (free hosting with GitHub Pages)
1. Create a new repository on github.com (for example `hypevior`), set to Public.
2. Click **Add file > Upload files** and drag in `index.html`, `logo.png` and `README.md`.
3. Click **Commit changes**.
4. Go to **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. After about a minute your site is live at `https://YOUR-USERNAME.github.io/hypevior/`.

## Add products (name, price and image)
1. Put your photo in the `photos` folder (on GitHub: open `photos`, then Add file > Upload files). Use simple file names with no spaces, like `black-tee.jpg`. Photos that are 4:5 (slightly taller than wide) look best.
2. Open `index.html` on GitHub and click the pencil icon to edit.
3. Find `const products=[` and add or change a line:
   `{name:"Black tee", price:"$35", img:"photos/black-tee.jpg"},`
4. Click **Commit changes**. The site updates in about a minute.

To remove a product, delete its line. The file name in `img` must match your photo exactly, including capital letters.

## Other edits
- Fonts: the `<link>` at the top and the `--display` / `--body` lines in the `<style>`.
- Colours: the `--black`, `--white`, `--red` values at the top of the `<style>`.
