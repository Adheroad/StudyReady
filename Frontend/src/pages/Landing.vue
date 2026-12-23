<template>
  <div class="landing">
    <section class="hero container">
      <div>
        <p class="eyebrow">CBSE QUESTION PAPER GENERATOR</p>
        <h1>Build a better <em>practice paper.</em></h1>
        <p class="intro">Set the class, subject and marks. StudyReady creates a question paper you can download and share.</p>
        <RouterLink class="btn btn--primary" to="/generate">Create a paper <ArrowRight :size="18" /></RouterLink>
      </div>

      <div class="preview glass-card">
        <article class="sheet" aria-label="Sample exam layout">
          <div class="sheet-label"><FileText :size="17" /> SAMPLE PAPER</div>
          <h2>Commercial Art</h2>
          <div class="sheet-details"><span>Class XII</span><span>36 marks</span></div>
          <h3>Section A</h3>
          <p>Objective questions</p>
          <div class="rule"></div>
          <h3>Section B</h3>
          <p>Written responses</p>
        </article>
      </div>
    </section>

    <section class="workflow container">
      <h2>From setup to print</h2>
      <div class="steps">
        <article class="glass-card"><SlidersHorizontal /><h3>Set your requirements</h3><p>Choose a subject, class and marks for your paper.</p></article>
        <article class="glass-card"><Languages /><h3>Choose a language</h3><p>Generate in English, Hindi or both.</p></article>
        <article class="glass-card"><Download /><h3>Download your paper</h3><p>Print a PDF or edit the paper in Word.</p></article>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ArrowRight, Download, FileText, Languages, SlidersHorizontal } from 'lucide-vue-next'
</script>

<style scoped>
.hero { display: grid; grid-template-columns: 1.08fr 1fr; gap: clamp(2rem, 6vw, 6rem); align-items: center; padding-block: clamp(3rem, 8vw, 7rem); }
.eyebrow, .sheet-label { color: var(--brand-ink); font-size: .75rem; font-weight: 800; letter-spacing: .12em; }
h1, h2 { font-family: var(--font-display); font-weight: 600; }
h1 em { display: block; color: var(--brand-ink); font-style: normal; }
h1 { font-size: clamp(3rem, 6vw, 6rem); line-height: .99; letter-spacing: -.065em; margin-block: 1rem; }
.intro { color: var(--text-muted); max-width: 33ch; margin-bottom: 1.75rem; font-size: 1.1rem; }
.preview { display: grid; place-items: center; padding: clamp(1.25rem, 4vw, 3.5rem); background: radial-gradient(ellipse at 18% 18%, #a287ff70, transparent 70%), radial-gradient(ellipse at 100% 100%, #54ccf567, transparent 68%), var(--surface); border-radius: 32px; }
.sheet { width: min(100%, 340px); padding: clamp(1.25rem, 4vw, 2.25rem); background: var(--paper); color: var(--paper-text); border: 1px solid var(--glass-border-color); box-shadow: 0 22px 60px #26145830; border-radius: 16px; transform: rotate(-3deg); }
.sheet-label { display: flex; align-items: center; gap: .6rem; }
.sheet h2 { font-size: clamp(1.5rem, 3vw, 2rem); margin-top: .75rem; }
.sheet-details { display: flex; justify-content: space-between; border-bottom: 1px solid #d7c9f1; padding-bottom: .9rem; margin-bottom: .9rem; }
.sheet p { color: var(--paper-text); }
.steps p { color: var(--text-muted); }
.rule { height: 1px; background: #ded3f2; margin-block: .8rem; }
.workflow { padding-bottom: 4rem; }
.workflow h2 { font-size: 2.25rem; margin-bottom: 1.2rem; }
.steps { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; }
.steps article { padding: 1.5rem; }
.steps svg { color: var(--brand-ink); margin-bottom: .8rem; }
@media (max-width: 720px) {
  .hero, .steps { grid-template-columns: 1fr; }
}
</style>
