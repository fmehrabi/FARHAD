---
layout: default
permalink: /learning/
---

<!-- Learning is intentionally separated by credential type. Skill chips are
     populated by assets/js/skill-explorer.js from its shared evidence registry. -->

<style>
  /* Subtle gold treatment for linked course completion records. */
  .learning-item a.learning-credential--gold,
  .learning-item a.learning-credential--gold:visited {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    padding: 5px 12px;
    border: 1px solid rgba(164, 129, 54, 0.28);
    border-radius: 999px;
    background: rgba(205, 163, 70, 0.10);
    color: #8b7137;
    font-size: 11px;
    font-weight: 600;
    line-height: 1.5;
    text-decoration: none;
    transition: background-color 180ms ease, border-color 180ms ease, transform 180ms ease;
  }

  .learning-item a.learning-credential--gold:hover {
    background: rgba(205, 163, 70, 0.17);
    border-color: rgba(164, 129, 54, 0.45);
    text-decoration: none;
    transform: translateY(-1px);
  }

  .learning-item a.learning-credential--gold:focus-visible {
    outline: 2px solid #b4944a;
    outline-offset: 3px;
  }

  html[data-theme="dark"] .learning-item a.learning-credential--gold,
  html[data-theme="dark"] .learning-item a.learning-credential--gold:visited {
    background: rgba(208, 171, 94, 0.12);
    border-color: rgba(208, 171, 94, 0.35);
    color: #dec38b;
  }

  html[data-theme="dark"] .learning-item a.learning-credential--gold:hover {
    background: rgba(208, 171, 94, 0.20);
  }
</style>

<div class="learning-intro">
  <h2>Learning &amp; Professional Development</h2>
  <p>Selected courses, workshops, and independent learning that complement my research and professional work. Completion records and audited or self-directed learning are identified separately.</p>
</div>

<div class="research-section learning-section">
  <h3 class="research-section-title">Certifications &amp; Courses</h3>

  <article class="research-project learning-item" data-skill-record="learning-peer-review">
    <h4 class="research-project-title">Certified Peer Reviewer Course</h4>
    <p class="research-project-meta">Elsevier Researcher Academy · 2026</p>
    <a class="learning-credential learning-credential--gold"
       href="{{ '/assets/certificates/certified-peer-reviewer-course-certificate.pdf' | relative_url }}"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="View Certified Peer Reviewer Course certificate (PDF, opens in a new tab)">Certificate <span aria-hidden="true">↗</span></a>
    <p class="research-project-summary">Completed training in scholarly peer review, including manuscript evaluation, research integrity and ethics, and the preparation of constructive reviewer reports.</p>
    <details class="expandable-details">
      <summary class="details-toggle">View details</summary>
      <div class="details-content">
        <p>The course covered peer-review models, editorial screening, reviewer responsibilities, conflicts of interest, confidentiality, and evidence-based recommendations for manuscript revision and publication.</p>
        <p><strong>Learning outcomes:</strong></p>
        <ul>
          <li>Assess manuscripts for scientific quality, methodological rigor, and consistency between findings and conclusions.</li>
          <li>Prepare clear, constructive peer-review reports, distinguishing major concerns from minor comments.</li>
          <li>Apply ethical peer-review principles, including confidentiality, conflict-of-interest disclosure, and professional communication with editors.</li>
        </ul>
        <p><a href="https://researcheracademy.elsevier.com/navigating-peer-review/certified-peer-reviewer-course" target="_blank" rel="noopener noreferrer">Official course overview ↗</a> <span class="learning-note">(course information; the linked certificate above is my completion record)</span></p>
      </div>
    </details>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-going-peer-review">
    <h4 class="research-project-title">Going through peer review</h4>
    <p class="research-project-meta">Elsevier Researcher Academy · 2026</p>
    <a class="learning-credential learning-credential--gold"
       href="{{ '/assets/certificates/going-peer-review-certificate_FarhadMehrabi.pdf' | relative_url }}"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="View Going through peer review certificate (PDF, opens in a new tab)">Certificate <span aria-hidden="true">↗</span></a>
    <p class="research-project-summary">Completed training on navigating the peer-review and editorial process, including manuscript preparation, editorial assessment, and responding effectively to reviewers’ comments.</p>
    <details class="expandable-details">
      <summary class="details-toggle">View details</summary>
      <div class="details-content">
        <p>The course covered how editors evaluate submitted manuscripts, what reviewers assess, and how authors can prepare effective responses to reviewer comments throughout the publication process.</p>
        <p><strong>Learning outcomes:</strong></p>
        <ul>
          <li>Evaluate a manuscript from an editor’s and reviewer’s perspective, considering journal scope, completeness, accuracy, and scientific quality.</li>
          <li>Prepare structured, evidence-based, and professional responses to reviewers’ comments.</li>
          <li>Address reviewer feedback systematically, including disagreements, revisions, and communication with journal editors.</li>
        </ul>
        <p><a href="https://researcheracademy.elsevier.com/navigating-peer-review/going-peer-review" target="_blank" rel="noopener noreferrer">Official course overview ↗</a> <span class="learning-note">(course information; the linked certificate above is my completion record)</span></p>
      </div>
    </details>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-becoming-peer-reviewer">
    <h4 class="research-project-title">Becoming a peer reviewer</h4>
    <p class="research-project-meta">Elsevier Researcher Academy · 2026</p>
    <a class="learning-credential learning-credential--gold"
       href="{{ '/assets/certificates/becoming-peer-reviewer-certificate_FarhadMehrabi.pdf' | relative_url }}"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="View Becoming a peer reviewer certificate (PDF, opens in a new tab)">Certificate <span aria-hidden="true">↗</span></a>
    <p class="research-project-summary">Completed training in scholarly peer review, including systematic manuscript evaluation, research integrity and ethics, and the preparation of constructive reviewer reports.</p>
    <details class="expandable-details">
      <summary class="details-toggle">View details</summary>
      <div class="details-content">
        <p>The course covered peer-review models, editorial screening, reviewer responsibilities, conflicts of interest, confidentiality, and evidence-based recommendations for manuscript revision and publication.</p>
        <p><strong>Learning outcomes:</strong></p>
        <ul>
          <li>Assess manuscripts for scientific quality, methodological rigor, originality, and consistency between findings and conclusions.</li>
          <li>Prepare clear, constructive, and evidence-based peer-review reports, distinguishing major concerns from minor comments.</li>
          <li>Apply ethical principles in peer review, including confidentiality, conflict-of-interest disclosure, and professional communication with editors.</li>
        </ul>
        <p><a href="https://researcheracademy.elsevier.com/navigating-peer-review/becoming-peer-reviewer" target="_blank" rel="noopener noreferrer">Official course overview ↗</a> <span class="learning-note">(course information; the linked certificate above is my completion record)</span></p>
      </div>
    </details>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-business-models">
    <h4 class="research-project-title">Business Models in Strategic Management</h4>
    <p class="research-project-meta">The Open University · OpenLearn · 2026</p>
    <a class="learning-credential learning-credential--gold"
       href="{{ '/assets/certificates/Business_models_in_strategic_management_statement_Farhad%20Mehrabi.pdf' | relative_url }}"
       target="_blank"
       rel="noopener noreferrer"
       aria-label="View Statement of Participation for Business models in strategic management (PDF, opens in a new tab)">Statement of Participation <span aria-hidden="true">↗</span></a>
    <p class="research-project-summary">Studied the theory and practice of business models in strategic management, including different business model types, e-commerce models, and business model design using the Business Model Canvas. The course also explored applications to professional development and career planning.</p>
    <details class="expandable-details">
      <summary class="details-toggle">View details</summary>
      <div class="details-content">
        <p>The course examined the emergence of the business model concept in strategy literature, classifications of business models, e-commerce business models, and methods for designing business models. It also introduced the use of business model thinking beyond organizations, particularly for professional development and career growth.</p>
        <p><strong>Learning outcomes:</strong></p>
        <ul>
          <li>Distinguish among different types of business models and understand their applications.</li>
          <li>Use the Business Model Canvas to structure and design a business model.</li>
          <li>Apply the Business Model Canvas to professional development and career planning.</li>
        </ul>

        <p><a href="https://www.open.edu/openlearn/money-business/business-models-strategic-management/content-section-0?active-tab=description-tab" target="_blank" rel="noopener noreferrer">Official course overview ↗</a> <span class="learning-note">(course information; the linked statement above is my completion record)</span></p>
      </div>
    </details>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-business-analysis">
    <h4 class="research-project-title">Career Essentials in Business Analysis</h4>
    <p class="research-project-meta">Microsoft &amp; LinkedIn Learning · 2025</p>
    <div class="learning-credential">Certificate</div>
    <p class="research-project-summary">Training in business analysis, requirements engineering, process modeling, project management, and data fundamentals.</p>
  </article>


  <article class="research-project learning-item" data-skill-record="learning-celonis">
    <h4 class="research-project-title">Celonis Process Mining Fundamentals</h4>
    <p class="research-project-meta">2023</p>
    <div class="learning-credential">Certificate</div>
    <p class="research-project-summary">Foundational study of process mining and process analytics using Celonis.</p>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-systems-thinking">
    <h4 class="research-project-title">Introduction to Systems Thinking with Practical Simulation Project</h4>
    <p class="research-project-meta">2023</p>
    <div class="learning-credential">Certificate</div>
    <p class="research-project-summary">An introductory systems thinking course that included a practical simulation project.</p>
  </article>
</div>

<div class="research-section learning-section">
  <h3 class="research-section-title">Workshops &amp; Training</h3>

  <article class="research-project learning-item" data-skill-record="learning-visual-paradigm">
    <h4 class="research-project-title">Visual Paradigm for BPMN 2.0 and Process Design</h4>
    <p class="research-project-meta">Workshop · 2025</p>
    <div class="learning-credential">Certificate</div>
    <p class="research-project-summary">Workshop on modeling and designing business processes with Visual Paradigm.</p>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-camunda">
    <h4 class="research-project-title">BPMN and Camunda Workshop</h4>
    <p class="research-project-meta">Sharif University of Technology · 2023</p>
    <div class="learning-credential">Certificate</div>
    <p class="research-project-summary">Workshop covering BPMN and Camunda for business process modeling and workflows.</p>
  </article>
</div>

<div class="research-section learning-section">
  <h3 class="research-section-title">Audited &amp; Independent Learning</h3>

  <article class="research-project learning-item" data-skill-record="learning-research-design">
    <h4 class="research-project-title">Advanced Research Design and Methodological Alignment</h4>
    <p class="research-project-meta">Prof. Sepehr Ghazinoory · Tarbiat Modares University · 2026</p>
    <div class="learning-credential">Audited course</div>
    <p class="research-project-summary">Audited advanced instruction in research design and the alignment of research questions, methods, and philosophical assumptions.</p>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-machine-learning">
    <h4 class="research-project-title">Foundations of Machine Learning</h4>
    <p class="research-project-meta">Prof. Ali Sharifi-Zarchi · Sharif University of Technology · 2025</p>
    <div class="learning-credential">Audited course</div>
    <p class="research-project-summary">Audited instruction introducing foundational concepts and approaches in machine learning.</p>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-methodology">
    <h4 class="research-project-title">Research Methodology and Proposal Development</h4>
    <p class="research-project-meta">Prof. Payam Hanafizadeh · Allameh Tabataba’i University · 2025</p>
    <div class="learning-credential">Audited doctoral seminar</div>
    <p class="research-project-summary">Audited a doctoral seminar on research methodology and proposal development.</p>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-tableau-powerbi">
    <h4 class="research-project-title">Data Visualization and Dashboarding with Tableau &amp; Power BI</h4>
    <p class="research-project-meta">2026</p>
    <div class="learning-credential">Self-directed learning</div>
    <p class="research-project-summary">Independent learning in data visualization and business intelligence, applied through two hands-on analytics projects.</p>
    <div class="details-content">
      <p><strong>Tableau — Global Superstore Story:</strong> An analysis of sales, profit, quantity, discount exposure, and shipping costs across product sub-categories to distinguish sales volume from economic value.</p>
      <p><a href="https://github.com/fmehrabi/Global-superstore-tableau-story" target="_blank" rel="noopener noreferrer">GitHub repository ↗</a></p>
      <p><strong>Power BI — PARAX Enterprise Management Intelligence:</strong> Five integrated dashboards covering sales, customers, finance, production, and inventory, using synthetic enterprise data, dimensional modeling, and DAX-based KPIs.</p>
      <p><a href="https://github.com/fmehrabi/parax-management-intelligence" target="_blank" rel="noopener noreferrer">GitHub repository ↗</a></p>
    </div>
  </article>

  <article class="research-project learning-item" data-skill-record="learning-data-science">
    <h4 class="research-project-title">Foundations of Data Science</h4>
    <p class="research-project-meta">2025</p>
    <div class="learning-credential">Self-directed learning</div>
    <p class="research-project-summary">Independent foundational study in data science.</p>
  </article>
</div>
