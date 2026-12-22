<template>
  <section id="certificates" class="mt-20">
    <SectionHeading command="open ./certificates" title="Certificates" />
    <article class="grid overflow-hidden rounded-[10px] border border-term-line bg-term-surface md:grid-cols-2">
      <img
        :src="certificateImage"
        alt="ACLEDA University of Business internship certificate"
        class="h-full w-full object-cover"
      />
      <div class="self-center p-6">
        <h3 class="mb-3 text-base font-bold text-white">Internship Certificate, ACLEDA University of Business</h3>
        <p class="mb-4 text-[13px] text-term-soft">
          Successfully completed a 6–7 month internship, contributing to web development projects and gaining hands-on
          experience in frontend and backend development, teamwork, and professional workflows.
        </p>
        <a
          :href="certificateUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="text-[15px] text-term-green hover:underline"
        >
          ./view-certificate
        </a>
      </div>
    </article>
  </section>
</template>

<script setup>
import SectionHeading from "./SectionHeading.vue";
import certificateImage from "../assets/image/Acledacertificate.png";

const certificateUrl = `${import.meta.env.BASE_URL}AUB-Certificte_C0000092.pdf`;
</script>
