<template>
  <v-container id="about" class="about-container" fluid>
    <v-row class="about-row" align="center">
      <v-col cols="12" lg="6">
        <v-img src="/images/about-illustration.png" alt="about" contain loading="lazy" max-width="560" />
      </v-col>
      <v-col cols="12" lg="6">
        <div class="kicker">About Intricare</div>
        <h3 class="about-title">Built for teams delivering exceptional care</h3>
        <p class="about-desc">Intricare helps health systems and providers modernize care delivery with a single platform that connects workflows, people, and data.</p>
        <v-btn color="primary" class="mt-4">See How It Works</v-btn>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
</script>

<style scoped>
.about-container{padding:72px 20px}
.about-row{max-width:1200px;margin:0 auto}
.kicker{color:var(--v-theme-primary);font-weight:700;margin-bottom:8px}
.about-title{font-size:28px;margin-bottom:12px}
.about-desc{color:rgba(0,0,0,0.75);max-width:560px}
@media(max-width:767px){.about-title{text-align:center;font-size:22px}.about-container{padding:48px 16px}}
</style>
