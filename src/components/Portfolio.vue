<template>
  <div id="top" class="min-h-screen bg-term-bg text-term-text">
    <a class="skip-link" href="#main-content">Skip to content</a>
    <Navbar />
    <main id="main-content" class="mx-auto w-full max-w-[68rem] px-4 pb-14 pt-24 sm:px-6">
      <Home />
      <About />
      <Skill />
      <Project />
      <Experience />
      <Certificates />
      <ContactUs />
    </main>
  </div>
</template>

<script setup>
import Home from "./Home.vue";
import Navbar from "./Navbar.vue";
import About from "./About.vue";
import ContactUs from "./ContactUs.vue";
import Skill from "./Skill.vue";
import Project from "./Project.vue";
import Experience from "./Experience.vue";
import Certificates from "./Certificates.vue";
</script>
