# Preprint catalogue maintenance

This directory is an English-language personal preprint catalogue. The site is public, but only manuscripts explicitly approved for public release are listed. Existing research evidence links are separate from the preprint catalogue. Do not upload nonpublic papers, private notes, or private discussion records to this repository.

## Add an approved manuscript

1. Assign an internal stable slug such as `xg-2027-001`. Do not treat this identifier as a DOI or an external repository identifier.
2. Create `xg-2027-001/index.html`, a crawlable manuscript landing page with title, actual authors, abstract, subject, keywords, initial public release date, and current version. Add scholarly citation metadata (`citation_title`, one `citation_author` per author, `citation_publication_date`, `citation_pdf_url`) for the actual publicly released manuscript. Use the stable canonical URL.
3. Store each approved PDF in `xg-2027-001/v1/paper.pdf`, `v2/paper.pdf`, etc., or use an immutable version-specific filename such as `paper-v1.pdf` in the paper directory. Record publication dates, SHA-256 and version notes. Retain all previous files. If proof evidence was public earlier, give its original date, source and fixed commit or version DOI separately.
4. Add a static `<article>` to the `#papers` container in `preprints/index.html`. Use `data-subject` (one of ame, qmoa, hadamard, block, subspace, qls, other), `data-title`, `data-first` and `data-updated` (ISO date), and optional `data-keywords`. Include a stable page link, exact authors, version, abstract snippet and links to the actual released PDF, proof records and verified identifiers. The index works without JavaScript; the controls filter only the listed, released entries.
5. Add the manuscript page to the root `sitemap.xml`, dated with the actual last update. Validate the PDF and source links, desktop/mobile layout, metadata, version history, and citation. Keep archive licenses and third-party attributions intact.
6. Add Hexagon, arXiv, Zenodo DOI or journal references only when they exist and their version matches. Never present a platform submission as accepted or a DOI that has not been assigned. Confirm all appropriate coauthors and distribution rights before publication.

As of 31 December 2026, the catalogue contains 8 public preprint records. This document is a maintenance guide, not a paper or an academic publication.
