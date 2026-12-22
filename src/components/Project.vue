<template>
  <section id="projects" class="mt-20">
    <SectionHeading command="ls ./projects" title="Projects" />
    <div class="grid grid-cols-1 gap-5 md:grid-cols-2 lg:grid-cols-3">
      <article
        v-for="project in projects"
        :key="project.title"
        class="overflow-hidden rounded-[10px] border border-term-line bg-term-surface transition-colors hover:border-term-green"
      >
        <img
          :src="project.image"
          :alt="project.alt"
          class="h-44 w-full border-b border-term-line object-cover object-top"
        />
        <div class="p-5">
          <h3 class="mb-2 text-base font-bold text-white">{{ project.title }}/</h3>
          <p class="mb-4 text-[13px] text-term-soft">{{ project.description }}</p>
          <p class="text-xs text-term-green">{{ project.stack }}</p>
        </div>
      </article>
    </div>
    <a
      href="https://github.com/VathanaProgrammer?tab=repositories"
      target="_blank"
      rel="noopener noreferrer"
      class="mt-6 inline-block rounded-md border border-term-line-strong px-5 py-3 text-[15px] hover:border-term-green"
    >
      ./more-on-github
    </a>
  </section>
</template>

<script setup>
import SectionHeading from "./SectionHeading.vue";
import libraryImage from "../assets/image/Library_mgmt.png";
import posDjangoImage from "../assets/image/Pos_django.png";
import posImage from "../assets/image/Pos.png";

const projects = [
  {
    title: "pos-system",
    image: posImage,
    alt: "POS system website screenshot",
    stack: "ASP.NET · jQuery · SQL Server",
    description:
      "A point of sale web app built with my teammates during my internship, managing products, sales, customers and transactions.",
  },
  {
    title: "django-pos",
    image: posDjangoImage,
    alt: "Django point of sale application screenshot",
    stack: "Django · SQLite · jQuery",
    description:
      "A full-stack point of sale system, my final project for the Web Development course, with dynamic forms and real-time updates.",
  },
  {
    title: "library-mgmt",
    image: libraryImage,
    alt: "Library management desktop application screenshot",
    stack: "C# · .NET",
    description:
      "A desktop app for books, users and borrowing records, with search, reporting and stock tracking.",
  },
];
</script>
