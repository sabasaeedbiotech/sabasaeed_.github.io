---
title: "Global Nodes"
description: "HTGAA-affiliated Global Nodes."
weight: 600
---


<!-- can have a node-caption="" attribute to define text to appear under the image -->

| number | Node |
|------|-------------|
| 1 | <a href="#" class="img-select" node-image="node1.png">Node 1</a> |
| 2 | <a href="#" class="img-select" node-image="node2.png">Node 2</a>   |
| 3 | <a href="#" class="img-select" node-image="node3.png">Node 3</a>      |


<!-- this is where the images get displayed -->
<div id="image-switcher-wrapper" style="margin: 1.5rem 0; text-align: center;">
  <img
    id="image-switcher-imagearea"
    src="nodes-intro-slide.png" alt="node intro slide"
    style="max-width: 100%; height: auto; border: 1px solid #ccc; padding: 4px; box-sizing: border-box;"
  />
  <div id="image-switcher-caption"
       style="margin-top: 0.5rem; font-size: 0.9rem; color: #666;">
    <!-- default caption text can go here -->
  </div>
</div>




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
