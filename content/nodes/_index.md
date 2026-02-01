---
title: "Global Nodes"
description: "HTGAA-affiliated Global Nodes."
weight: 600
---


<!-- this is the page area where the switcher images get displayed -->
<div id="image-switcher-wrapper" style="margin: 1.5rem 0; text-align: center;">
  <!-- for the initial state make a montage of all, and all are clickable! -->
  <table style="border:0 !important;">
    <tr>
      <td><a href="#bioclub-slide.webp"><img src="bioclub-slide.webp-slide.webp"></a></td>
      <td><a href="#biopunk-slide.webp"><img src="biopunk-slide.webp-slide.webp"></a></td>
      <td><a href="#bugss-slide.webp"><img src="bugss-slide.webp-slide.webp"></a></td>
      <td><a href="#chitownbio-slide.webp"><img src="chitownbio-slide.webp-slide.webp"></a></td>
    </tr><tr>
      <td><a href="#designercells-slide.webp"><img src="designercells-slide.webp-slide.webp"></a></td>
      <td><a href="#genspace-slide.webp"><img src="genspace-slide.webp-slide.webp"></a></td>
      <td><a href="#hartnell-slide.webp"><img src="hartnell-slide.webp-slide.webp"></a></td>
      <td><a href="#lifefabs-slide.webp"><img src="lifefabs-slide.webp-slide.webp"></a></td>
    </tr><tr>
      <td><a href="#ottawabiosci-slide.webp"><img src="ottawabiosci-slide.webp-slide.webp"></a></td>
      <td><a href="#synbiogen-slide.webp"><img src="synbiogen-slide.webp-slide.webp"></a></td>
      <td><a href="#vicmake-slide.webp"><img src="vicmake-slide.webp-slide.webp"></a></td>
      <td><a href="#williammary-slide.webp"><img src="williammary-slide.webp-slide.webp"></a></td>
    </tr>
  </table>
  <div id="image-switcher-caption"
       style="margin-top: 0.5rem; font-size: 0.9rem; color: #666;">
    Click to see more details
  </div>
</div>


<!-- info from https://docs.google.com/spreadsheets/d/e/2PACX-1vSi6-EBI6oVwAAsamtniIwANq7miTYJFqUgR7rtfVvz28TxXK6pfc8bgSbIzy-bzUkNdUDpXikfRhmK/pubhtml -->
<!-- uvx csv2md in.csv > out.md -->


<!-- can have a node-caption="" attribute in the <a class="img-select"... to give text to appear under the image -->

| | Open to non-affiliated students? | In-person Global Recitations? | Online Global Recitations? | Global Recitation days & times | In-person HTGAA Labs? | Online HTGAA Labs? | Fee for HTGAA Labs? | Lab days & times | Open lab space available? |
| --- | :---: | :---: | :---: | --- | :---: | :---: | :---: | --- | :---: |
| <a href="#" class="img-select" id="mitharvard">MIT / Harvard (Cambridge, USA)</a>| No | YES | YES | Class Recitations: We 5-6pm ET<br>Office Hours: on request | YES | YES | No | typically Th & Fr | No |
| <a href="#" class="img-select" id="bugss">BUGSS (Baltimore)</a>| | | | Homework Reviews: Th 6-8pm ET | YES | | | In-person labs: Su 1-5pm ET | |
| <a href="#" class="img-select" id="bioclub">BioClub Tokyo</a>| YES | | YES | Class Reviews: Th 21:00 JST<br>Homework Reviews: Mo 21:00 JST | | | | In-person labs: TBD | YES |
| <a href="#" class="img-select" id="biopunk">Biopunk Labs (San Francisco, USA)</a>| YES | | | Global Recitations: Mo, We, Th 18:00-21:00 PT | YES | YES | | Open Lab Days: Su 16:00-18:00 PT | YES |
| <a href="#" class="img-select" id="chitownbio">ChiTownBio (Chicago, USA)</a>| | YES | YES | Global Recitations & Office Hours: Sa 3-7pm CT | | | | | |
| <a href="#" class="img-select" id="designercells">Designer Cells Lab (Korea)</a>| | | YES | Global Recitations: Fr 4-5:30 KST | YES | YES | | In-person labs: Mo & Tu 5pm KST | |
| <a href="#" class="img-select" id="duke">Duke University (NC, USA)</a>| | | | | | | | | |
| <a href="#" class="img-select" id="genspace">Genspace (NYC, USA)</a>| YES | No | YES | Homework Reviews: Fr 6-7pm ET | YES | | | In-person labs: Tu 6-9pm ET | |
| <a href="#" class="img-select" id="hartnell">Hartnell College (CA, USA)</a>| | YES | | Homework Reviews: Th 15:00-17:00 PT | YES | | | In-person labs: Th 13:00-15:00 PT | |
| <a href="#" class="img-select" id="iowa.webp">Iowa State (IA, USA)</a>| | | | | | | | | |
| <a href="#" class="img-select" id="lifefabs">LifeFabs Institute (London)</a>| YES | | YES | Global Recitations: Th 9:00-10:00 & Th 21:00-22:00 BST (GMT+1) | YES | YES | | | |
| <a href="#" class="img-select" id="ottawabiosci">Ottawa Bio Science (Canada)</a>| YES | | YES | Global Recitations: Th 2-3pm ET<br>Office Hours: We 2:00-3:30pm ET | YES | | | In-person labs: On demand, Fi 5pm ET | |
| <a href="#" class="img-select" id="synbiogen">SynBioGenetics (Ecuador)</a>| YES | YES | YES | Global Recitations: Sa 08:00-09:00 ECT<br>Office Hours: We 15:00-16:00 ECT | YES | | | In-person labs: Thursdays 2-5pm ET | |
| <a href="#" class="img-select" id="vicmake">Victoria Makerspace (Canada)</a>| YES | | | Homework Reviews: Mo 6pm PT<br>Global Recitations: We 6pm PT | YES | YES | | In-person labs: Sa 10:00-13:00 ECT | |
| <a href="#" class="img-select" id="williammary">William & Mary (VA, USA)</a>| | | | Global Recitations: Mo 4-6pm ET<br>Office Hours: Tu 1-2pm & Fr 2-3pm ET | YES | | | Open lab hours: TBA | |


<!-------------------------------------------------------------------------------------------------------------------------------->

<style>
  .image-switcher-wrapper table tr td { /* for the initial image montage */
    border:0;
    padding:0;
    background:none;
  }
</style>


<script>
(function () {
  // cache the wrapper and all selector links
  var wrapper = document.getElementById('image-switcher-wrapper');
  if (!wrapper) return;

  var links = document.querySelectorAll('a.img-select');
  if (!links.length) return;

  // attach click handler to each table link
  for (var i = 0; i < links.length; i++) {
    links[i].addEventListener('click', function (e) {
      e.preventDefault();

      var id = this.id;
      if (!id) return;

      var label = this.textContent || '';

      // replace wrapper contents with clickable image + caption
      wrapper.innerHTML =
        '<a href="#' + id + '">' +
          '<img' +
            ' src="' + id + '-slide.webp"' +          // build filename from id
            ' alt="' + label.replace(/"/g, '&quot;') + '"' +
            ' style="max-width:100%;height:auto;box-sizing:border-box;"' +
          ' />' +
        '</a>' +
        '<div style="margin-top:0.5rem;font-size:0.9rem;color:#666;">' +
          label +
        '</div>';

      // on click scroll to image
      wrapper.scrollIntoView({ behavior: 'smooth', block: 'start' });
    });
  }
})();
</script>
