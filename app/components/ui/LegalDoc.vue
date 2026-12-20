<script setup>
defineProps({
  title: { type: String, required: true },
  current: { type: String, required: true },
})
const updated = "20 December 2026"
</script>

<template lang="pug">
article.legal
  .legal-top
    NuxtLink.legal-back(to="/") Back to home
    nav.legal-cross(aria-label="Legal documents")
      NuxtLink(to="/privacy" :aria-current="current === 'privacy' ? 'page' : null") Privacy Policy
      NuxtLink(to="/terms" :aria-current="current === 'terms' ? 'page' : null") Terms of Service
  header.sec-head
    span.sec-idx ZZ
    h1 {{ title }}
  p.legal-meta Last updated {{ updated }} · ZeroZone and BurnGuard · Contact
    |
    |
    a(href="mailto:zerozone@mail.grokbot.com") zerozone@mail.grokbot.com
  .legal-body
    slot
</template>

<style lang="stylus" scoped>
.legal
  max-width 78rem
  margin 0 auto
  padding 6rem outlineSpace 4rem

.legal-top
  display flex
  flex-wrap wrap
  align-items center
  justify-content space-between
  gap 1rem 2rem
  margin-bottom 2.4rem

.legal-back
  labelPlate(1.05rem)
  transition background-color .25s ease, color .25s ease
  &:hover, &:focus-visible
    background-color colorPrimary
    color colorSecondary
    outline 1px solid colorSecondary
    &::before
      background-color colorSecondary

.legal-cross
  display flex
  flex-wrap wrap
  gap 1.2rem
  a
    font-weight 700
    text-decoration underline
    text-decoration-thickness 1px
    text-underline-offset .3em
    text-decoration-color colorMuted
    &:hover, &[aria-current="page"]
      text-decoration-color colorSecondary

.sec-head
  sectionHead()
  h1
    font-family fontDisplay
    font-size clamp(2.6rem, 5vw, 4rem)
    font-weight 900
    line-height 1
    letter-spacing .04em
    text-transform uppercase

.legal-meta
  margin-bottom 2.4rem
  color colorMuted
  line-height 1.7
  a
    color colorSecondary
    text-decoration underline
    text-decoration-thickness 1px
    text-underline-offset .25em

.legal-body
  max-width 46em
  :deep(h2)
    margin 2.4rem 0 .8rem
    font-family fontDisplay
    font-weight 900
    font-size 1.6rem
    letter-spacing .04em
    text-transform uppercase
  :deep(p), :deep(li)
    color colorSoft
    line-height 1.75
  :deep(p)
    margin-bottom 1rem
  :deep(ul)
    margin 0 0 1rem 1.2rem
  :deep(li)
    margin-bottom .4rem
  :deep(a)
    color colorSecondary
    text-decoration underline
    text-decoration-thickness 1px
    text-underline-offset .25em
  :deep(strong)
    color colorSecondary
    font-weight 700

@media (max-width: breakMobile)
  .legal
    padding 5rem outlineSpace 3rem
  .legal-back
    min-height 2.75rem
    padding-block .55em
  .legal-cross a
    padding .45rem 0
    min-height 2.75rem
    display inline-flex
    align-items center
</style>
