---
title: "Global Nodes"
description: "HTGAA-affiliated Global Nodes."
weight: 600
---


<!-- this is the page area where the switcher images get displayed -->
<div id="image-switcher-wrapper" style="margin: 1.5rem 0; text-align: center;">
  <img
    id="image-switcher-imagearea"
    src="1pixel-transparent.png" alt="node intro slide"
    style="max-width: 100%; height: auto; border: 1px solid #ccc; padding: 4px; box-sizing: border-box;"
  />
  <div id="image-switcher-caption"
       style="margin-top: 0.5rem; font-size: 0.9rem; color: #666;">
    <!-- default caption text can go here -->
  </div>
</div>


<!-- info from https://docs.google.com/spreadsheets/d/e/2PACX-1vSi6-EBI6oVwAAsamtniIwANq7miTYJFqUgR7rtfVvz28TxXK6pfc8bgSbIzy-bzUkNdUDpXikfRhmK/pubhtml -->
<!-- uvx csv2md in.csv > out.md -->


<!-- can have a node-caption="" attribute in the <a class="img-select"... to give text to appear under the image -->

|                      | Open to non-affiliated students? | In-person Global Recitations? | Online Global Recitations? | Global Recitation days & times                                          | In-person HTGAA Labs? | Online HTGAA Labs? | Fee for HTGAA Labs? | Lab days & times                     | Open lab space available? |
| -------------------- | -------------------------------- | ----------------------------- | -------------------------- | ----------------------------------------------------------------------- | --------------------- | ------------------ | ------------------- | ------------------------------------ | ------------------------- |
| <a href="#" class="img-select" node-image="../htgaa-2026spring-banner.png">MIT / Harvard</a>| No                               | YES                           | YES                        | Class Recitations: We 5-6pm ET<br>Office Hours: on request                 | YES                   | YES                | No                  | typically Th & Fr                    | No                        |
| <a href="#" class="img-select" node-image="bugss-slide.png">BUGSS (Baltimore)</a>|                                  |                               |                            | Homework Reviews: Th 6-8pm ET                                           | YES                   |                    |                     | In-person labs: Su 1-5pm ET          |                           |
| <a href="#" class="img-select" node-image="bioclub-slide.png">BioClub Tokyo</a>| YES                              |                               | YES                        | Class Reviews: Th 21:00 JST<br>Homework Reviews: Mo 21:00 JST              |                       |                    |                     | In-person labs: TBD                  | YES                       |
| <a href="#" class="img-select" node-image="biopunk-slide.png">Biopunk Labs</a>| YES                              |                               |                            | Global Recitations: Mo, We, Th 18:00-21:00 PT                           | YES                   | YES                |                     | Open Lab Days: Su 16:00-18:00 PT     | YES                       |
| <a href="#" class="img-select" node-image="chitownbio-slide.png">ChiTownBio (Chicago)</a>|                                  | YES                           | YES                        | Global Recitations & Office Hours: Sa 3-7pm CT                          |                       |                    |                     |                                      |                           |
| <a href="#" class="img-select" node-image="designercells-slide.png">Designer Cells Lab</a>|                                  |                               | YES                        | Global Recitations: Fr 4-5:30 KST                                       | YES                   | YES                |                     | In-person labs: Mo & Tu 5pm KST      |                           |
| <a href="#" class="img-select" node-image="1pixel-transparent.png">Duke University</a>|                                  |                               |                            |                                                                         |                       |                    |                     |                                      |                           |
| <a href="#" class="img-select" node-image="genspace-slide.png">Genspace</a>| YES                              | No                            | YES                        | Homework Reviews: Fr 6-7pm ET                                           | YES                   |                    |                     | In-person labs: Tu 6-9pm ET          |                           |
| <a href="#" class="img-select" node-image="hartnell-slide.png">Hartnell College</a>|                                  | YES                           |                            | Homework Reviews: Th 15:00-17:00 PT                                     | YES                   |                    |                     | In-person labs: Th 13:00-15:00 PT    |                           |
| <a href="#" class="img-select" node-image="1pixel-transparent">Iowa State</a>|                                  |                               |                            |                                                                         |                       |                    |                     |                                      |                           |
| <a href="#" class="img-select" node-image="lifefabs-slide.png">LifeFabs Institute</a>| YES                              |                               | YES                        | Global Recitations: Th 9:00-10:00 & Th 21:00-22:00 BST (GMT+1)          | YES                   | YES                |                     |                                      |                           |
| <a href="#" class="img-select" node-image="ottawabiosci-slide.png">Ottawa Bio Science</a>| YES                              |                               | YES                        | Global Recitations: Th 2-3pm ET<br>Office Hours: We 2:00-3:30pm ET         | YES                   |                    |                     | In-person labs: On demand, Fi 5pm ET |                           |
| <a href="#" class="img-select" node-image="synbiogen-slide.png">SynBioGenetics</a>| YES                              | YES                           | YES                        | Global Recitations: Sa 08:00-09:00 ECT<br>Office Hours: We 15:00-16:00 ECT | YES                   |                    |                     | In-person labs: Thursdays 2-5pm ET   |                           |
| <a href="#" class="img-select" node-image="vicmake-slide.png">Victoria Makerspace</a>| YES                              |                               |                            | Homework Reviews: Mo 6pm PT<br>Global Recitations: We 6pm PT               | YES                   | YES                |                     | In-person labs: Sa 10:00-13:00 ECT   |                           |
| <a href="#" class="img-select" node-image="williammary-slide.png">William & Mary</a>|                                  |                               |                            | Global Recitations: Mo 4-6pm ET<br>Office Hours: Tu 1-2pm & Fr 2-3pm ET    | YES                   |                    |                     | Open lab hours: TBA                  |                           |



<!-------------------------------------------------------------------------------------------------------------------------------->

<script>
(function() {
  var mainImage = document.getElementById('image-switcher-imagearea');
  if (!mainImage) return;

  var captionEl = document.getElementById('image-switcher-caption');

  var links = document.querySelectorAll('a.img-select');
  for (var i = 0; i < links.length; i++) {
    links[i].addEventListener('click', function(e) {
      e.preventDefault();

      var newSrc = this.getAttribute('node-image');
      if (newSrc) {
        mainImage.setAttribute('src', newSrc);
      }

      if (captionEl) {
        var newCaption = this.getAttribute('node-caption') || this.textContent || '';
        captionEl.textContent = newCaption;
      }
    });
  }
})();
</script>
