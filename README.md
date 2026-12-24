# sign-sheet

A single static page for collecting handwritten signatures on a tablet or phone.

- Sign on screen, or attach a picture of a signature (PNG / JPG; the paper is removed and the picture is trimmed).
- Nothing is stored in this repository. The list of people and the signatures live in a separate **private** repository,
  and the page can read and write there only with a key that the owner creates for it
  (a fine-grained personal access token limited to that one repository, Contents: read and write).
- Without a key the page shows a key box and nothing else.
- The key is kept in the browser of the device that entered it and is sent to `api.github.com` only.

`index.html` is the whole page: no build step, no external scripts.
