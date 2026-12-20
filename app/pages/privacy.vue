<script setup>
useSeoMeta({
  title: "Privacy Policy — ZeroZone",
  description: "Privacy Policy for ZeroZone and BurnGuard, including account data, usage metadata, Creem billing, retention, and contact.",
})
useHead({ htmlAttrs: { lang: "en" } })
</script>

<template lang="pug">
LegalDoc(title="Privacy Policy" current="privacy")
  p This Privacy Policy explains how ZeroZone (“we”, “us”) collects, uses, and protects information when you visit
    |
    |
    a(href="https://zerozone.dev") zerozone.dev
    |  or use BurnGuard, our AI and Cloud API spend monitoring and runaway-cost alerting micro-SaaS.

  h2 Who we are
  p ZeroZone is operated by ZhaoHou Lin. BurnGuard is a ZeroZone product. For privacy questions, deletion requests, or other support, email
    |
    |
    a(href="mailto:zerozone@mail.grokbot.com") zerozone@mail.grokbot.com
    | .

  h2 Data we collect
  p We collect only what we need to operate the store, the website, and BurnGuard:
  ul
    li
      strong Account details
      |  such as name, email address, and login identifiers when you create or use a BurnGuard account.
    li
      strong API usage and spend metadata
      |  such as provider name, timestamps, token or request counts, cost amounts, budget settings, and alert events. BurnGuard does not require raw prompt or response content to provide monitoring and alerting.
    li
      strong Billing records
      |  needed to fulfil a purchase. Payment card data is collected and processed by Creem, our Merchant of Record, not stored by ZeroZone.
    li
      strong Support correspondence
      |  when you email us.
    li
      strong Technical logs
      |  such as IP address, browser type, and pages requested, used for security and to keep the site available.

  h2 How we use data
  p We use this information to provide BurnGuard, show usage and spend, enforce budget caps, send alerts you configure, process subscriptions, respond to support requests, prevent abuse, and meet legal obligations. We do not sell personal data.

  h2 Third-party processors
  p We use service providers who process data on our behalf:
  ul
    li
      strong Creem
      |  acts as Merchant of Record for checkout, payments, invoices, and applicable taxes on paid BurnGuard plans.
    li
      strong Hosting and infrastructure providers
      |  that serve zerozone.dev, BurnGuard, and related application services.
    li
      strong Alert destinations you choose
      |  such as email, Slack, or a webhook URL. Those destinations receive the alert content you configure.

  h2 Cookies
  p The public ZeroZone website uses only what is needed to deliver pages and remember basic interface state. BurnGuard may use essential cookies or similar storage for sign-in and session security. We do not use advertising cookies on this site.

  h2 Retention and deletion
  p We keep account and usage metadata for as long as your BurnGuard account is active and as needed to provide the service, resolve disputes, and meet legal duties. Billing records retained by Creem follow Creem’s own legal and tax retention rules. You may request access, correction, or deletion of personal data we hold by emailing
    |
    |
    a(href="mailto:zerozone@mail.grokbot.com") zerozone@mail.grokbot.com
    | . We will respond within a reasonable period and delete or anonymise data unless we must keep it by law.

  h2 Security
  p We use reasonable technical and organisational measures to protect personal data, including encrypted transport and access limited to people who need it to operate the service. No method of transmission or storage is completely secure.

  h2 International processing
  p ZeroZone, BurnGuard, Creem, and our hosting providers may process data in more than one country. We take steps appropriate to the service to protect that data.

  h2 Children
  p BurnGuard is not directed at children under 16. We do not knowingly collect personal data from children.

  h2 Changes
  p We may update this policy. The “Last updated” date at the top of this page will change when we do. Continued use of the site or BurnGuard after an update means you accept the revised policy.

  h2 Contact
  p ZeroZone · BurnGuard ·
    |
    |
    a(href="mailto:zerozone@mail.grokbot.com") zerozone@mail.grokbot.com
    |
    |  · See also our
    |
    |
    NuxtLink(to="/terms") Terms of Service
    | .
</template>
