<template>
  <section aria-labelledby="home-title" class="overflow-hidden rounded-xl border border-term-line bg-term-surface">
    <div class="flex items-center gap-2 border-b border-term-line px-4 py-3 text-[13px] text-term-muted" aria-hidden="true">
      <span class="h-[11px] w-[11px] rounded-full bg-[#ff6b63]"></span>
      <span class="h-[11px] w-[11px] rounded-full bg-[#f5bf4f]"></span>
      <span class="h-[11px] w-[11px] rounded-full bg-[#61c554]"></span>
      <span class="ml-3">vathana@portfolio: ~</span>
    </div>

    <div class="flex flex-col-reverse items-start gap-8 p-6 sm:p-10 md:flex-row md:items-center md:gap-12 lg:px-14 lg:py-12">
      <div class="min-w-0 grow">
        <p class="text-[15px]"><span class="text-term-green" aria-hidden="true">$ </span>whoami</p>
        <h1 id="home-title" class="my-3 text-4xl font-bold leading-tight tracking-tight text-white sm:text-5xl lg:text-6xl">
          Sieng Vathana<span class="text-term-green" aria-hidden="true">_</span>
        </h1>
        <p class="max-w-xl text-[15px] text-term-soft">
          Staff of Middleware at ACLEDA Bank. I connect core banking to modern services, and build web and desktop apps.
        </p>
        <div class="mt-7 flex flex-wrap gap-3 text-[15px]">
          <a
            :href="cvUrl"
            download="SiengVathana_CV.pdf"
            class="rounded-md bg-term-green px-5 py-3 font-bold text-term-bg hover:brightness-110"
          >
            ./download-cv
          </a>
          <a href="#contact" class="rounded-md border border-term-line-strong px-5 py-3 hover:border-term-green">
            ./contact
          </a>
        </div>
      </div>

      <img
        :src="profileImage"
        alt="Illustrated portrait of Sieng Vathana"
        class="h-40 w-40 shrink-0 rounded-lg border border-term-line-strong object-cover md:h-60 md:w-60"
      />
    </div>
  </section>
</template>

<script setup>
import profileImage from "../assets/image/anime_profile_user.jpg";

const cvUrl = `${import.meta.env.BASE_URL}SiengVathana_CV.pdf`;
</script>
