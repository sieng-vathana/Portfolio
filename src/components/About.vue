<template>
  <section id="about" class="mt-20">
    <SectionHeading command="cat about.md" title="About me" />
    <div class="max-w-3xl space-y-4 border-l-2 border-term-line pl-6 text-[15px] text-term-soft">
      <p>
        I'm <span class="text-white">Staff of Middleware at ACLEDA Bank Plc.</span>, with a Computer Science
        background and an earlier internship at ACLEDA University of Business. I've built full-stack web and
        desktop applications using Vue.js, Laravel, Spring Boot, Django, ASP.NET Core and C#.
      </p>
      <p>
        I enjoy creating <span class="text-white">clean, responsive interfaces</span> and developing
        <span class="text-white">reliable backend systems</span>. During my internship, I worked closely with teams
        to plan, build, and deploy real-world projects.
      </p>
      <p>
        I'm a <span class="text-white">team player</span> who values communication, learning, and problem-solving,
        whether it's fixing bugs, integrating APIs, or optimizing database performance. My goal is to grow as a
        developer and build software that's both functional and enjoyable to use.
      </p>
    </div>
  </section>
</template>

<script setup>
import SectionHeading from "./SectionHeading.vue";
</script>
