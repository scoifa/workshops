# Preview and publish a one-file website

Edit a sample project page and check it locally before deciding whether to
publish it. You will change the browser title and visible heading, update a
section, and verify a link using the keyboard.

Allow about 20 minutes for the offline exercise. You need a browser, a plain
text editor and internet access to download the starter. The offline steps
were tested with Chromium on x86-64 Linux. Publishing is optional and uses
a sample repository you control.

## Edit the starter

1. Open the [project publishing guide](https://scoifa.github.io/website/publish/)
   and select **Download index.html**. Save the file in a new practice
   folder, then open it in both your browser and your text editor. The browser
   should display **Campus Tree Guide**.
2. In the editor, replace `Campus Tree Guide` inside both `<title>` and `<h1>`
   with a sample name such as `Neighborhood Tree Guide`. The title appears
   in the browser tab and the heading appears on the page.
3. In the **Try it** section, replace the paragraph below `<h2 id="try">`
   with a sample instruction, such as `Sketch one leaf and label its edges.`
   Keep the heading's `id="try"` and the **Try the project** link's
   `href="#try"` so the link can still find its target.
4. Keep the license comment at the end of the file. Save the file, then
   reload it from disk. The address should start with
   `file:`. Confirm that the tab, heading and instruction show your changes.
   If the browser displays HTML source as text, check that the file is named
   exactly `index.html`, including its extension.

## Check the page offline

With the browser showing your local file, disconnect from the network or use
the browser's offline mode. Reload the page and verify that the styling and
your new text still appear. Press Tab until **Try the project** has a visible
focus indicator, then press Enter. The address should end in `#try` and the
**Try it** section should come into view. Narrow the browser window and
check that you can still read the new instruction without horizontal scrolling.

## Optionally publish the sample

Reconnect and follow the [publishing guide](https://scoifa.github.io/website/publish/)
using the `index.html` you edited. Use a repository in your own account and
keep the content synthetic. After deployment, open the site from a browser
window signed out of GitHub. Check for your new heading and verify that **Try
the project** still goes to the updated instruction.

## Clean up

Keep the practice folder if you want to reuse the sample. Otherwise, close
the page and remove the folder. If you published it, follow GitHub's
[unpublishing steps](https://docs.github.com/en/pages/getting-started-with-github-pages/unpublishing-a-github-pages-site),
then check the old site URL signed out. Unpublishing the site leaves the
source repository available in your account.

## Further reading

- [SCOIFA's project publishing guide](https://scoifa.github.io/website/publish/)
  covers deployment and recovering a working revision.
- [MDN's introduction to HTML links](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)
  explains how links can jump to a section within a page.
