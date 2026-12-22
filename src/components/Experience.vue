<template>
  <section id="experiences" class="mt-20">
    <SectionHeading command="git log --career" title="Experience" />
    <ol class="space-y-7 text-[15px]">
      <li v-for="exp in experiences" :key="exp.title" class="flex gap-5">
        <span :class="exp.current ? 'text-term-green' : 'text-term-muted'" aria-hidden="true">●</span>
        <div>
          <h3 class="font-normal text-white">
            {{ exp.title }} <span class="text-term-muted">({{ exp.period }})</span>
          </h3>
          <p class="max-w-3xl text-term-soft">{{ exp.description }}</p>
          <a
            :href="exp.mapUrl"
            target="_blank"
            rel="noopener noreferrer"
            :aria-label="`View location of ${exp.title} on Google Maps`"
            class="mt-1 inline-block text-term-green hover:underline"
          >
            --view-location
          </a>
        </div>
      </li>
    </ol>
  </section>
</template>

<script setup>
import SectionHeading from "./SectionHeading.vue";

const experiences = [
  {
    title: "Staff of Middleware @ ACLEDA Bank Plc.",
    period: "Apr 2026 – HEAD",
    current: true,
    description:
      "Design and implement API bridges with high availability, and optimize data exchange between legacy core banking and modern service architectures.",
    mapUrl: "https://www.google.com/maps/place/%E1%9E%92%E1%9E%93%E1%9E%B6%E1%9E%82%E1%9E%B6%E1%9E%9A+%E1%9E%A2%E1%9F%81%E1%9E%9F%E1%9F%8A%E1%9E%B8%E1%9E%9B%E1%9E%B8%E1%9E%8A%E1%9E%B6+%E1%9E%97%E1%9E%B8%E1%9E%A2%E1%9E%B7%E1%9E%9B%E1%9E%9F%E1%9F%8A%E1%9E%B8+-+%E1%9E%80%E1%9E%B6%E1%9E%9A%E1%9E%B7%E1%9E%99%E1%9E%B6%E1%9E%9B%E1%9F%90%E1%9E%99%E2%80%8B%E1%9E%80%E1%9E%8E%E1%9F%92%E1%9E%8F%E1%9E%B6%E1%9E%9B/@11.5776912,104.9156208,390m/data=!3m1!1e3!4m14!1m7!3m6!1s0x3109527b5a6c6599:0x947e61c3ff00c21d!2sACLEDA+Institute+of+Business!8m2!3d11.6290212!4d104.8570103!16s%2Fg%2F11c5s72vjq!3m5!1s0x3109515d38d9e329:0xb7bf8da9bd51db79!8m2!3d11.5775692!4d104.9167245!16s%2Fg%2F1tdg0n_b?entry=ttu&g_ep=EgoyMDI2MDMyOS4wIKXMDSoASAFQAw%3D%3D",
  },
  {
    title: "Intern @ ACLEDA University of Business",
    period: "Dec 2024 – Aug 2025",
    current: false,
    description:
      "7-month intensive internship on full-stack web projects with ASP.NET, jQuery and SQL Server, focused on UI design, database optimization and team collaboration.",
    mapUrl: "https://www.google.com/maps/place/ACLEDA+Institute+of+Business/@11.6275392,104.8575978,929m/data=!3m1!1e3!4m6!3m5!1s0x3109527b5a6c6599:0x947e61c3ff00c21d!8m2!3d11.6290212!4d104.8570103!16s%2Fg%2F11c5s72vjq?entry=ttu&g_ep=EgoyMDI2MDMyOS4wIKXMDSoASAFQAw%3D%3D",
  },
];
</script>
