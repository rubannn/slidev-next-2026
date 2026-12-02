---
# try also 'default' to start simple
theme: seriph
# force light theme regardless of system/browser preference or toggle
colorSchema: light
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# apply any windi css classes to the current slide
class: 'text-center'
# https://sli.dev/custom/highlighters.html
highlighter: shiki
# show line numbers in code blocks
lineNumbers: false
# some information about the slides, markdown enabled
info: |
  Відділ підтримки програмного забезпечення
# persist drawings in exports and build
drawings:
  persist: false
---

# Відділ підтримки програмного забезпечення

<div @click="$slidev.nav.next" class="mt-10 py-1" hover:bg="white op-10">
  Натисніть Space, щоб перейти далі <carbon:arrow-right />
</div>

<div class="absolute left-4 top-4 z-20 opacity-80">
  <img src="/images/logo.png" class="h-10 object-contain" />
</div>

---
src: ./pages/01.md
---

---
src: ./pages/02.md
---

---
src: ./pages/03.md
---

---
src: ./pages/04.md
---


---
src: ./pages/last.md
---

