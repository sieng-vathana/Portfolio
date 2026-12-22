<template>
  <section id="skills" class="mt-20">
    <SectionHeading command="cat stack.json" title="Skills" />
    <dl class="space-y-2 border-l-2 border-term-line pl-6 text-[15px]">
      <div v-for="group in stack" :key="group.key" class="sm:flex sm:gap-3">
        <dt class="shrink-0 sm:w-28">"{{ group.key }}":</dt>
        <dd class="text-term-green">[{{ group.items.map((item) => `"${item}"`).join(", ") }}]</dd>
      </div>
    </dl>
  </section>
</template>

<script setup>
import SectionHeading from "./SectionHeading.vue";

const stack = [
  { key: "backend", items: ["Spring Boot", "Laravel", "ASP.NET Core", "Django", "PHP", "C#", "Python", "REST API"] },
  { key: "frontend", items: ["Vue.js", "JavaScript (ES6)", "Tailwind CSS", "Bootstrap", "jQuery", "HTML5", "CSS3"] },
  { key: "database", items: ["Oracle", "SQL Server", "MySQL"] },
  { key: "devops", items: ["Docker", "GitHub Actions", "Ubuntu", "Git", "GitHub", "Postman"] },
  { key: "design", items: ["Figma"] },
];
</script>
