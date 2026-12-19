<script setup lang="ts">
import Navbar from "./components/Navbar.vue";
import Hero from "./components/Hero.vue";

import JoinUs from "./components/JoinUs.vue";
import Features from "./components/Features.vue";
import Services from "./components/Services.vue";
import About from "./components/About.vue";

import Brands from "./components/Brands.vue";
import Testimonials from "./components/Testimonials.vue";
import Team from "./components/Team.vue";

import Contact from "./components/Contact.vue";
import FAQ from "./components/FAQ.vue";
import Footer from "./components/Footer.vue";
import { useI18n } from "vue-i18n";

const { locale } = useI18n();
</script>

<template>
    <div
        class="hero-section"
        :class="{ 'hero-ltr': locale === 'en' }"
        :dir="locale === 'fa' ? 'rtl' : 'ltr'"
    >
        <Navbar />
        <Hero />
    </div>
  <Brands />
  <JoinUs />
  <Features />
    <About />
  <Services />
  <Testimonials />
  <Team />


  <Contact />
  <FAQ />
  <Footer />
</template>
