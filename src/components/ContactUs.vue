<template>
  <section id="contact" class="mt-20 border-t border-dashed border-term-line-strong pt-8">
    <SectionHeading command="echo &quot;let's chat&quot;" title="Contact" />
    <ul class="flex flex-wrap gap-x-8 gap-y-1 text-[15px]">
      <li v-for="link in links" :key="link.href">
        <a
          :href="link.href"
          :target="link.href.startsWith('mailto:') ? undefined : '_blank'"
          rel="noopener noreferrer"
          class="inline-block break-all py-2 hover:text-term-green"
        >
          {{ link.label }}
        </a>
      </li>
    </ul>
  </section>
</template>

<script setup>
import SectionHeading from "./SectionHeading.vue";

const links = [
  { label: "siengvathana1@gmail.com", href: "mailto:siengvathana1@gmail.com" },
  { label: "telegram", href: "https://t.me/VATHANA1234" },
  { label: "linkedin", href: "https://www.linkedin.com/in/vathana-sieng-307599350/" },
  { label: "facebook", href: "https://www.facebook.com/vathana1234" },
  { label: "github", href: "https://github.com/VathanaProgrammer" },
];
</script>
