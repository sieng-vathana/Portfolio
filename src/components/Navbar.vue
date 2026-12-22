<template>
  <header class="fixed inset-x-0 top-0 z-50 border-b border-term-line bg-term-bg/95 backdrop-blur">
    <div class="mx-auto flex w-full max-w-[68rem] items-center justify-between px-4 py-4 sm:px-6">
      <a href="#top" class="text-base font-bold text-white" aria-label="Sieng Vathana portfolio home" @click="closeMenu">
        vathana<span class="text-term-green">@portfolio</span>:~
      </a>

      <button
        type="button"
        class="min-h-11 rounded-md border border-term-line-strong px-4 text-sm lg:hidden"
        :aria-expanded="isOpen"
        aria-controls="portfolio-navigation"
        @click="isOpen = !isOpen"
      >
        {{ isOpen ? "close" : "menu" }}
      </button>

      <nav
        id="portfolio-navigation"
        aria-label="Portfolio sections"
        :class="[
          'absolute left-0 top-full w-full border-b border-term-line bg-term-bg px-4 py-3 lg:static lg:block lg:w-auto lg:border-0 lg:bg-transparent lg:p-0',
          isOpen ? 'block' : 'hidden',
        ]"
      >
        <ul class="text-sm lg:flex lg:gap-6">
          <li v-for="item in navItems" :key="item.href">
            <a :href="item.href" class="block py-2 text-term-soft hover:text-term-green" @click="closeMenu">
              {{ item.label }}
            </a>
          </li>
        </ul>
      </nav>
    </div>
  </header>
</template>

<script setup>
import { onBeforeUnmount, onMounted, ref } from "vue";

const isOpen = ref(false);
const navItems = [
  { label: "about", href: "#about" },
  { label: "skills", href: "#skills" },
  { label: "projects", href: "#projects" },
  { label: "experience", href: "#experiences" },
  { label: "certificates", href: "#certificates" },
  { label: "contact", href: "#contact" },
];

const closeMenu = () => {
  isOpen.value = false;
};
const handleKeydown = (event) => {
  if (event.key === "Escape") closeMenu();
};

onMounted(() => window.addEventListener("keydown", handleKeydown));
onBeforeUnmount(() => window.removeEventListener("keydown", handleKeydown));
</script>
