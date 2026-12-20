<script setup>
// 04 BurnGuard：ZeroZone 的 micro-SaaS 產品說明與公開價目。價目用細線表格，不用卡片網格
const features = [
  { k: "Track", v: "Real-time usage and spend tracking across providers such as OpenAI, Anthropic, Google, and AWS." },
  { k: "Cap", v: "Configurable daily and monthly budget caps, with spike and anomaly detection before costs run away." },
  { k: "Alert", v: "Instant alerts by Email, Slack, or Webhook when spend crosses a cap or usage spikes." },
]
const tiers = [
  {
    name: "Free",
    price: "$0",
    period: "/ month",
    desc: "Starter monitoring, basic budget cap and email alerts.",
    cta: "Get Started Free",
    href: "https://burndguard.apps.grok.bot",
  },
  {
    name: "Pro",
    price: "$19",
    period: "/ month",
    desc: "Multi-provider real-time spend tracking, anomaly and spike detection, Slack and webhook alerts, and priority email support at zerozone@mail.grokbot.com.",
    cta: "Upgrade to Pro",
    href: "https://www.creem.io/product/prod_7QNE5ohFAF8l7P19VNEFlN",
  },
  {
    name: "Team",
    price: "$49",
    period: "/ month",
    desc: "Everything in Pro, plus multiple workspaces and projects, team alert routing, higher event quotas, and priority support.",
    cta: "Start Team Plan",
    href: "https://www.creem.io/product/prod_1yIFTgfLR74EEcvE3Kgiap",
  },
]
</script>

<template lang="pug">
section.burndguard#burndguard
  .sec-head
    span.sec-idx 04
    h2 BurnGuard
    span.sec-count ZeroZone
  p.bg-lead BurnGuard by ZeroZone is an AI and Cloud API spend monitoring and runaway-cost alerting micro-SaaS. It tracks real-time usage and spend across providers such as OpenAI, Anthropic, Google, and AWS; lets you set daily and monthly budget caps with spike and anomaly detection; and sends instant alerts by Email, Slack, or Webhook.
  ol.bg-features
    li(v-for="f in features" :key="f.k")
      span.bg-feature-k {{ f.k }}
      p.bg-feature-v {{ f.v }}
  h3.bg-sub Pricing
  p.bg-note Public plans. No login is required to view pricing. Checkout and billing are handled securely by Creem as Merchant of Record.
  ol.bg-table
    li.bg-row(v-for="t in tiers" :key="t.name")
      span.bg-plan {{ t.name }}
      span.bg-price
        strong {{ t.price }}
        span.bg-period {{ t.period }}
      p.bg-desc {{ t.desc }}
      a.bg-cta(:href="t.href" target="_blank" rel="noopener" data-cursor="open") {{ t.cta }}
</template>

<style lang="stylus" scoped>
.burndguard
  max-width 78rem
  margin 0 auto
  padding 6rem outlineSpace 9rem

.sec-head
  sectionHead()

.bg-lead
  max-width 42em
  font-size clamp(1.15rem, 2vw, 1.45rem)
  font-weight 500
  line-height 1.8
  letter-spacing .02em
  color colorSoft

.bg-features
  list-style none
  margin-top 3rem
  border-top 1px solid colorLine
  li
    display grid
    grid-template-columns 8rem minmax(0, 1fr)
    gap 1.2rem
    align-items start
    padding 1.1rem .8rem
    border-bottom 1px solid colorLine
    transition background-color .25s ease, color .25s ease
    &:hover
      background-color colorSecondary
      color colorPrimary
      .bg-feature-v
        color colorMutedOnPaper

.bg-feature-k
  labelPlate(1.15rem)
  justify-self start

.bg-feature-v
  color colorSoft
  line-height 1.7

.bg-sub
  margin-top 4rem
  font-family fontDisplay
  font-weight 900
  font-size 1.6rem
  letter-spacing .04em
  text-transform uppercase

.bg-note
  margin-top .8rem
  max-width 46em
  color colorMuted
  line-height 1.7

.bg-table
  list-style none
  margin-top 1.4rem
  border-top 1px solid colorLine

.bg-row
  display grid
  grid-template-columns 8rem 8rem minmax(0, 1.6fr) minmax(12rem, auto)
  gap 1.2rem
  align-items center
  padding 1.2rem .8rem
  border-bottom 1px solid colorLine
  transition background-color .25s ease, color .25s ease
  &:hover
    background-color colorSecondary
    color colorPrimary
    .bg-period, .bg-desc
      color colorMutedOnPaper
    .bg-cta
      background-color colorPrimary
      color colorSecondary
      &::before
        background-color colorSecondary

.bg-plan
  font-family fontDisplay
  font-weight 900
  font-size 1.8rem
  letter-spacing .04em
  text-transform uppercase
  line-height 1

.bg-price
  display grid
  gap .15rem
  strong
    font-family fontDisplay
    font-weight 900
    font-size 2.4rem
    line-height 1
    letter-spacing .04em
    font-variant-numeric tabular-nums
  .bg-period
    font-family fontMono
    font-size .72rem
    letter-spacing .08em
    color colorMuted
    font-variant-numeric tabular-nums

.bg-desc
  color colorSoft
  line-height 1.65

.bg-cta
  labelPlate(1.05rem)
  justify-self end
  white-space nowrap
  transition background-color .25s ease, color .25s ease
  &:hover, &:focus-visible
    background-color colorPrimary
    color colorSecondary
    outline 1px solid colorSecondary
    &::before
      background-color colorSecondary

@media (max-width: 960px)
  .bg-row
    grid-template-columns 7rem minmax(0, 1fr)
    gap .5rem 1rem
    align-items start
  .bg-desc, .bg-cta
    grid-column 1 / -1
  .bg-cta
    justify-self start
    min-height 2.75rem
    padding-block .55em

@media (max-width: breakMobile)
  .burndguard
    padding-block 4rem 6rem
  .bg-features li
    grid-template-columns 1fr
    gap .6rem
</style>
