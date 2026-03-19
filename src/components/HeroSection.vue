<template>
  <v-container id="hero" class="hero-container" fluid>
    <v-row align="center" class="hero-row" no-gutters>
      <v-col cols="12" lg="6" class="pr-lg-12">
        <h1 class="hero-title">Connected care that puts patients first</h1>
        <p class="hero-sub">Deliver personalized, co-ordinated care with a modern platform built for providers and organizations.</p>
        <div class="hero-ctas">
          <v-btn color="primary" large class="mr-4">Request Demo</v-btn>
          <v-btn outlined large>Learn More</v-btn>
        </div>
      </v-col>

      <v-col cols="12" lg="6" class="d-flex justify-center">
        <v-img src="/images/hero-illustration.png" alt="hero" contain max-width="560" loading="lazy" />
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
</script>

<style scoped>
.hero-container{padding:96px 20px}
.hero-row{max-width:1200px;margin:0 auto}
.hero-title{font-size:48px;line-height:1.06;font-weight:700;margin:0 0 18px}
.hero-sub{font-size:18px;line-height:1.6;color:rgba(0,0,0,0.72);margin-bottom:28px;max-width:560px}
.hero-ctas{display:flex;align-items:center}

@media(min-width:768px) and (max-width:1199px){
  .hero-container{padding:80px 20px}
  .hero-title{font-size:40px}
}

@media(max-width:767px){
  .hero-container{padding:48px 16px}
  .hero-title{font-size:28px;text-align:center}
  .hero-sub{text-align:center;margin-left:auto;margin-right:auto}
  .hero-ctas{justify-content:center}
}
</style>
