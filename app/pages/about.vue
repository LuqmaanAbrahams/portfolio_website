<script setup lang="ts">
usePageSeo({
  title: "About — Luqmaan Abrahams",
  description:
    "Website developer in Florida, Roodepoort, Gauteng. Bachelor of Computer and Information Sciences from IIEMSA, freelancing since December 2024.",
});
</script>

<template>
  <main class="mx-auto max-w-page px-6 pt-16 pb-24 md:px-10 md:pt-[72px]">
    <PageHeader
      kicker="About"
      heading="A developer who'd rather your site just worked."
      :heading-ch="22"
      class="mb-12"
    />
    <AboutStory />
    <AboutSkills />
  </main>
</template>
