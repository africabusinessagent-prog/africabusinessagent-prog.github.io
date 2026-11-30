# Voynich manuscript pages (Beinecke MS 408)

Page images of the **Cipher manuscript (Voynich manuscript), Beinecke MS 408**, held by
the Beinecke Rare Book and Manuscript Library, Yale University, from Yale's published PDF:
https://collections.library.yale.edu/pdfs/2002046.pdf. The catalogue record is at
https://collections.library.yale.edu/catalog/2002046.

- **Source PDF:** 118,428,581 bytes, SHA-256
  `b048d09835c66522cc7a6d93e3edf4693edacc403aa79f738c47a421d840f761`. That's the same file
  the VIGOR reader uses as its original.
- **Pages:** `p002.jpg` … `p214.jpg` are PDF pages 2–214. Each one is the page's embedded
  JPEG, copied byte for byte with no resizing or re-encoding. PDF page 1 is Yale's
  information page and isn't included.
- **`manifest.json`:** for each page, the PDF page number, the folio label (from Yale's IIIF
  manifest), the size, the byte count, the SHA-256, and the image's placement on the PDF
  page in points. Apps verify each image's SHA-256 against it before use.
- **Coordinates:** `placementPt` is `[x, y, width, height]` in PDF points, with the origin at
  the bottom left. A pixel `(px, py)` with the origin at the top left is at
  `x = x0 + px/width·w`, `y = y0 + (1 − py/height)·h`.

To check every file:
`python3 -c "import json,hashlib;m=json.load(open('manifest.json'));print(all(hashlib.sha256(open(p['image'],'rb').read()).hexdigest()==p['sha256'] for p in m['pages']))"`
(run inside this folder).

Images courtesy of the Beinecke Rare Book and Manuscript Library, Yale University. Yale makes
images of public-domain collection items available under its open-access policy. Check that
policy for your intended use.
