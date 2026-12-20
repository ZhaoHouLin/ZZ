<script setup>
useSeoMeta({
  title: "Terms of Service — ZeroZone",
  description: "Terms of Service for ZeroZone and BurnGuard, including Free, Pro, and Team plans billed through Creem.",
})
useHead({ htmlAttrs: { lang: "en" } })
</script>

<template lang="pug">
LegalDoc(title="Terms of Service" current="terms")
  p These Terms of Service govern your use of the ZeroZone website at
    |
    |
    a(href="https://zerozone.dev") zerozone.dev
    |  and the BurnGuard micro-SaaS. By using the site or BurnGuard, you agree to these terms.

  h2 Service scope
  p ZeroZone is the studio and storefront operated by ZhaoHou Lin. BurnGuard is a ZeroZone product: an AI and Cloud API spend monitoring and runaway-cost alerting service. Features may include real-time usage and spend tracking across providers such as OpenAI, Anthropic, Google, and AWS; configurable daily and monthly budget caps; spike and anomaly detection; and alerts by Email, Slack, or Webhook. We may improve, change, or discontinue features with reasonable notice when practical.

  h2 Accounts
  p You are responsible for the accuracy of account information, for keeping credentials confidential, and for activity under your account. You must connect only API keys and workspaces you are authorised to monitor. Notify us promptly at
    |
    |
    a(href="mailto:zerozone@mail.grokbot.com") zerozone@mail.grokbot.com
    |  if you suspect unauthorised access.

  h2 Subscriptions and billing
  p BurnGuard is offered in these public tiers:
  ul
    li
      strong Free — $0/month
      | : starter monitoring, basic budget cap and email alerts.
    li
      strong Pro — $19/month
      | : multi-provider real-time spend tracking, anomaly and spike detection, Slack and webhook alerts, and priority email support.
    li
      strong Team — $49/month
      | : everything in Pro, plus multiple workspaces and projects, team alert routing, higher event quotas, and priority support.
  p Paid plans are billed through
    |
    |
    strong Creem
    | , which acts as Merchant of Record for checkout, payment collection, invoices, and applicable taxes. Prices are in US dollars unless checkout shows otherwise. Subscription fees are charged in advance for each billing period until you cancel.

  h2 Cancellation and refunds
  p You may cancel a paid subscription at any time. Cancellation stops future renewals; access to paid features continues until the end of the period already paid, unless we state otherwise. If you are not satisfied, you may request a refund within
    |
    |
    strong 14 days
    |  of the charge by emailing
    |
    |
    a(href="mailto:zerozone@mail.grokbot.com") zerozone@mail.grokbot.com
    | . Approved refunds are processed through Creem.

  h2 Acceptable use
  p You may not misuse BurnGuard or the ZeroZone site. Prohibited conduct includes attempting to access accounts or systems without authorisation, interfering with the service, sending unlawful or harmful alert content, scraping the service in a way that degrades it, or using BurnGuard to monitor APIs or spend you are not allowed to access.

  h2 Intellectual property
  p ZeroZone, BurnGuard, the site design, and related materials belong to ZhaoHou Lin or their licensors. These terms do not transfer ownership. You keep ownership of your account data and of the provider credentials you connect. You grant us a limited licence to process that data solely to operate the service.

  h2 Third-party services
  p BurnGuard depends on third-party AI and cloud providers, alert destinations, hosting, and Creem for payments. Those services have their own terms. We are not responsible for third-party outages, pricing changes, or data practices outside our control.

  h2 Disclaimers
  p The site and BurnGuard are provided “as is” and “as available”. Spend figures and alerts depend on provider APIs and the credentials and settings you supply. We do not warrant that monitoring will catch every cost event or that the service will be uninterrupted or error-free.

  h2 Limitation of liability
  p To the fullest extent permitted by law, ZeroZone and ZhaoHou Lin are not liable for indirect, incidental, special, consequential, or punitive damages, or for lost profits, lost data, or runaway third-party API charges. Our total liability for any claim relating to the site or BurnGuard is limited to the fees you paid for BurnGuard in the three months before the claim, or USD $50 if you used only the Free plan.

  h2 Termination
  p You may stop using the service at any time. We may suspend or close an account that violates these terms, creates risk, or remains unpaid. Provisions that should survive termination, including intellectual property, disclaimers, and liability limits, will survive.

  h2 Changes
  p We may update these terms. The “Last updated” date on this page will change when we do. Continued use after an update means you accept the revised terms.

  h2 Contact
  p ZeroZone · BurnGuard ·
    |
    |
    a(href="mailto:zerozone@mail.grokbot.com") zerozone@mail.grokbot.com
    |
    |  · See also our
    |
    |
    NuxtLink(to="/privacy") Privacy Policy
    | .
</template>
