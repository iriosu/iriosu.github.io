---
layout: page
permalink: /research/
title: research
description: Research papers and working papers.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<div class="publications">

<!-- Filter buttons -->
<div class="text-center mb-4">
  <button class="btn btn-sm btn-secondary filter-btn active" data-filter="all">All</button>
  <button class="btn btn-sm btn-outline-secondary filter-btn" data-filter="published">Published / Accepted</button>
  <button class="btn btn-sm btn-outline-secondary filter-btn" data-filter="under-review">Under Review</button>
  <button class="btn btn-sm btn-outline-secondary filter-btn" data-filter="working-paper">Working Paper</button>
  <button class="btn btn-sm btn-outline-secondary filter-btn" data-filter="work-in-progress">Work in Progress</button>
</div>

<div id="bibliography-list">
{% bibliography %}

<!-- Research-only entry: the shared bibliography also renders on the CV. -->
<ol class="bibliography">
  <li>
    <div class="row">
      <div class="col-xs-2 col-sm-2 col-md-2 text-center" style="min-width: 90px;">
        <table class="table-cv">
          <tbody>
            <tr>
              <td><span class="badge font-weight-bold info-color-dark text-uppercase align-middle" style="min-width: 75px;">2026</span></td>
            </tr>
          </tbody>
        </table>
      </div>
      <div id="which-schools-to-close" class="col-xs-10 col-sm-10 col-md-10 mt-2 mt-md-0">
        <div class="title"><a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7846661">Which Schools to Close? Stable Assignment with Closure-Dependent Priorities</a></div>
        <span class="badge badge-pill badge-secondary publication-category" data-category="working-paper">Working Paper</span>
        <div class="author"><em>Ignacio Rios</em></div>
      </div>
    </div>
  </li>
</ol>
</div>

</div>

<script>
document.addEventListener('DOMContentLoaded', function() {
  const filterButtons = document.querySelectorAll('.filter-btn');
  const publications = document.querySelectorAll('.bibliography > li');

  filterButtons.forEach(button => {
    button.addEventListener('click', function() {
      const filter = this.getAttribute('data-filter');
      
      // Update active button
      filterButtons.forEach(btn => {
        btn.classList.remove('active');
        btn.classList.add('btn-outline-secondary');
        btn.classList.remove('btn-secondary');
      });
      this.classList.add('active');
      this.classList.remove('btn-outline-secondary');
      this.classList.add('btn-secondary');
      
      // Filter publications
      publications.forEach(pub => {
        if (filter === 'all') {
          pub.style.display = '';
        } else {
          const categoryBadge = pub.querySelector('.publication-category[data-category="' + filter + '"]');
          if (categoryBadge) {
            pub.style.display = '';
          } else {
            pub.style.display = 'none';
          }
        }
      });
    });
  });
});
</script>
